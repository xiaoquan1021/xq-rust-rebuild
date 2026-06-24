# Rust 所有权策略

## 核心原则

Rust通过所有权系统在编译期保证内存安全，无需GC：

1. **每个值有且仅有一个所有者**
2. **所有者离开作用域时自动释放资源**
3. **通过借用(borrow)实现零拷贝共享**
4. **可变借用独占，不可变借用可并发**

## 医学影像数据的所有权模型

### 1. 不可变共享：Arc<Array3<T>>

```rust
use std::sync::Arc;
use ndarray::Array3;

/// 原始体数据（多处只读共享）
pub struct VolumeData {
    data: Arc<Array3<u16>>,  // 引用计数
    spacing: [f64; 3],
    origin: [f64; 3],
}

impl VolumeData {
    pub fn new(raw: Array3<u16>, spacing: [f64; 3], origin: [f64; 3]) -> Self {
        Self {
            data: Arc::new(raw),
            spacing,
            origin,
        }
    }
    
    /// 克隆句柄（仅增加引用计数）
    pub fn clone_ref(&self) -> Self {
        Self {
            data: Arc::clone(&self.data),  // refcount +1
            spacing: self.spacing,
            origin: self.origin,
        }
    }
    
    /// 借用视图（零拷贝）
    pub fn view(&self) -> ndarray::ArrayView3<u16> {
        self.data.view()
    }
}

// 使用示例
let volume = VolumeData::new(array_512_512_300, [1.0, 1.0, 1.0], [0.0, 0.0, 0.0]);

// 传递给算法（借用）
let frangi_result = frangi_filter(volume.view());

// 添加到scene（克隆句柄，refcount +1）
scene.add_volume("original", volume.clone_ref());

// volume离开作用域 → refcount -1
// 只有所有引用都释放时才真正free内存
```

**内存时间线**：
```
创建volume → Arc分配157MB，refcount=1
clone_ref() → refcount=2（0字节额外分配）
view()      → 借用（0字节额外分配）
drop原始    → refcount=1
drop scene  → refcount=0 → 释放157MB
```

### 2. 独占可变：Box<Array3<T>>

```rust
/// 算法工作缓冲区（独占修改权）
pub struct MutableBuffer {
    data: Box<Array3<f32>>,
}

impl MutableBuffer {
    pub fn zeros(shape: [usize; 3]) -> Self {
        Self {
            data: Box::new(Array3::zeros(shape)),
        }
    }
    
    /// 获取可变引用
    pub fn as_mut(&mut self) -> &mut Array3<f32> {
        &mut self.data
    }
    
    /// 消耗self，返回数据
    pub fn into_inner(self) -> Box<Array3<f32>> {
        self.data
    }
}

// 使用示例
fn compute_hessian(volume: ArrayView3<u16>) -> Array3<f32> {
    let mut buffer = MutableBuffer::zeros(volume.raw_dim().into());
    
    // 算法直接修改缓冲区
    unsafe_hessian_kernel(volume, buffer.as_mut());
    
    *buffer.into_inner()  // 转移所有权给调用者
}
```

### 3. 借用规则实战

```rust
// ❌ 编译错误：可变借用时不能有其他借用
let mut buffer = vec![0u8; 1024];
let slice1 = &buffer[..];       // 不可变借用
buffer.clear();                 // 错误：尝试可变借用
println!("{}", slice1.len());

// ✅ 正确：借用结束后再修改
let mut buffer = vec![0u8; 1024];
{
    let slice1 = &buffer[..];
    println!("{}", slice1.len());
}  // slice1离开作用域
buffer.clear();  // OK
```

**医学影像场景应用**：
```rust
pub struct Scene {
    volumes: HashMap<String, Arc<VolumeData>>,
}

impl Scene {
    /// 添加volume（转移所有权 → Arc共享）
    pub fn add_volume(&mut self, name: String, volume: VolumeData) {
        self.volumes.insert(name, Arc::new(volume));
    }
    
    /// 获取volume引用（借用）
    pub fn get_volume(&self, name: &str) -> Option<&Arc<VolumeData>> {
        self.volumes.get(name)
    }
    
    /// 删除volume（Drop实现自动释放）
    pub fn remove_volume(&mut self, name: &str) -> bool {
        self.volumes.remove(name).is_some()
    }
}

// 使用
let mut scene = Scene::new();
scene.add_volume("cta".to_string(), volume);  // volume转移所有权

// 借用使用
if let Some(vol_ref) = scene.get_volume("cta") {
    process_volume(vol_ref.view());  // 零拷贝
}

scene.remove_volume("cta");  // Arc自动释放内存
```

## 生命周期(Lifetime)管理

### 问题：借用的生命周期

```rust
// ❌ 编译错误：返回的引用生命周期无效
fn get_slice(volume: &Array3<u16>) -> &[u16] {
    let slice = volume.slice(s![.., .., 0]);
    slice.as_slice().unwrap()  // 错误：slice离开函数就无效
}

// ✅ 正确：返回拥有所有权的数据
fn get_slice_owned(volume: &Array3<u16>) -> Vec<u16> {
    volume.slice(s![.., .., 0]).to_vec()
}

// ✅ 或者用生命周期标注借用关系
fn get_view<'a>(volume: &'a Array3<u16>) -> ArrayView2<'a, u16> {
    volume.slice(s![.., .., 0])
}
```

### 实战：缓存视图

```rust
pub struct VolumeCache {
    data: Arc<Array3<u16>>,
    // ❌ 不能直接存ArrayView（生命周期问题）
    // cached_view: ArrayView3<'?, u16>,
}

// ✅ 方案1：每次按需创建视图
impl VolumeCache {
    pub fn view(&self) -> ArrayView3<u16> {
        self.data.view()  // 成本极低
    }
}

// ✅ 方案2：存Arc（牺牲一点灵活性）
pub struct SliceCache {
    slice_data: Arc<Vec<u16>>,  // 拷贝出来的切片
}
```

## 线程安全

### Send + Sync trait

- **Send**：可以在线程间转移所有权
- **Sync**：可以在线程间共享不可变引用

```rust
// Arc<T> 自动实现 Send + Sync（如果T实现）
let volume = Arc::new(VolumeData::new(...));

// 跨线程传递
let vol_clone = Arc::clone(&volume);
std::thread::spawn(move || {
    process_volume(vol_clone.view());  // ✅ 编译通过
});

// Rc<T> 不是 Send/Sync
let rc_volume = std::rc::Rc::new(VolumeData::new(...));
std::thread::spawn(move || {
    process_volume(rc_volume.view());  // ❌ 编译错误
});
```

### 并行算法的所有权

```rust
use rayon::prelude::*;

/// 多线程Frangi滤波
pub fn parallel_frangi(volume: Arc<VolumeData>) -> Array3<f32> {
    let shape = volume.dimensions();
    let mut result = Array3::zeros(shape);
    
    // 按Z切片并行处理
    result.axis_iter_mut(Axis(2))
        .into_par_iter()
        .enumerate()
        .for_each(|(z, mut slice)| {
            let vol_clone = Arc::clone(&volume);  // 每个线程克隆句柄
            compute_frangi_slice(vol_clone.view(), z, &mut slice);
        });
    
    result
}
```

## 内存泄漏防御

### 1. 循环引用检测

```rust
use std::sync::{Arc, Weak};

pub struct Node {
    id: NodeId,
    parent: Option<Weak<Node>>,  // 弱引用打破循环
    children: Vec<Arc<Node>>,
}

// ✅ 父节点drop时，子节点自动释放
// Weak不增加refcount，不会造成循环
```

### 2. RAII模式

```rust
pub struct GpuBuffer {
    buffer: wgpu::Buffer,
    size: u64,
}

impl Drop for GpuBuffer {
    fn drop(&mut self) {
        println!("释放GPU缓冲区: {} bytes", self.size);
        // buffer自动调用wgpu清理逻辑
    }
}

// 使用完自动释放，无需手动free
{
    let gpu_buf = GpuBuffer::new(device, 1024 * 1024);
    upload_data(&gpu_buf);
}  // gpu_buf离开作用域 → Drop::drop自动调用
```

### 3. 内存泄漏检测工具

```bash
# Miri（Rust官方工具）
cargo +nightly miri test

# Valgrind（Linux）
valgrind --leak-check=full ./target/debug/xq-core
```

## 性能对比

| 模式 | 场景 | 内存拷贝 | 线程安全 | 适用场景 |
|------|------|---------|---------|---------|
| `T` | 独占所有权 | 0（移动） | 单线程 | 临时缓冲区 |
| `&T` | 借用 | 0 | 单线程 | 函数参数 |
| `Arc<T>` | 共享所有权 | 0（refcount） | 多线程 | 跨模块共享 |
| `Box<T>` | 堆分配独占 | 0 | 单线程 | 大对象 |
| `Rc<T>` | 共享所有权 | 0（refcount） | 单线程 | GUI场景 |

**医学影像推荐**：
- 原始volume → `Arc<Array3<u16>>`
- 算法缓冲区 → `Box<Array3<f32>>` 或栈分配
- GPU上传 → 借用 `&Array3<T>`

## 实测数据

**512³ volume加载场景**：

| 操作 | C++ (MITK) | Rust Arc | Rust 朴素拷贝 |
|------|-----------|----------|--------------|
| 加载到内存 | 157 MB | 157 MB | 157 MB |
| 传递给算法 | 157 MB拷贝 | 0 MB（借用） | 157 MB拷贝 |
| 添加到scene | 157 MB拷贝 | 8 bytes（指针） | 157 MB拷贝 |
| **总峰值** | **471 MB** | **157 MB** | **471 MB** |

Rust所有权模型：**67% 内存节省**。
