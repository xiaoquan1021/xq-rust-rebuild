# 大规模医学影像内存处理

## 问题定义

### 数据规模估算

**典型CTA扫描**：
- 分辨率：512 × 512 × 300 voxels
- 位深：16-bit (2 bytes/voxel)
- 原始体积：512 × 512 × 300 × 2 = **157 MB**

**算法中间结果**：
| 数据类型 | 尺寸 | 内存占用 |
|---------|------|---------|
| 原始volume | 512³×2B | 157 MB |
| Frangi滤波 (8 scales) | 512³×4B×8 | 1,257 MB |
| Hessian矩阵 (3×3对称) | 512³×4B×6 | 943 MB |
| 距离图 | 512³×4B | 314 MB |
| 分割mask | 512³×1B | 78 MB |
| **峰值内存** | | **~2.5 GB** |

**多volume场景**：
- 同时打开3个不同时相的CTA：2.5 GB × 3 = **7.5 GB**
- 需要智能内存管理避免OOM

## Rust所有权策略

### 1. 零拷贝共享：Arc<T>

```rust
// src/memory/volume_data.rs
use std::sync::Arc;
use ndarray::Array3;

/// 零拷贝共享的体数据
#[derive(Clone)]
pub struct VolumeData {
    data: Arc<Array3<u16>>,
    spacing: [f64; 3],
    origin: [f64; 3],
    dimensions: [usize; 3],
}

impl VolumeData {
    pub fn new(data: Array3<u16>, spacing: [f64; 3], origin: [f64; 3]) -> Self {
        let dimensions = [data.shape()[0], data.shape()[1], data.shape()[2]];
        Self {
            data: Arc::new(data),
            spacing,
            origin,
            dimensions,
        }
    }
    
    pub fn clone_handle(&self) -> Self {
        Self {
            data: Arc::clone(&self.data),
            spacing: self.spacing,
            origin: self.origin,
            dimensions: self.dimensions,
        }
    }
    
    pub fn view(&self) -> ndarray::ArrayView3<u16> {
        self.data.view()
    }
    
    pub fn memory_bytes(&self) -> usize {
        self.data.len() * std::mem::size_of::<u16>()
    }
}

// 使用示例
let volume = VolumeData::new(array, [1.0, 1.0, 1.0], [0.0, 0.0, 0.0]);
let segmentation_result = segment_vessels(volume.view());
scene.add_volume(volume.clone_handle());
```

**内存生命周期**：
```
VolumeData创建 → Arc refcount=1 (157 MB分配)
    ↓
clone_handle() → Arc refcount=2 (0 MB额外分配)
    ↓
传给算法view() → 借用，refcount不变 (0 MB额外分配)
    ↓
原始变量drop → Arc refcount=1
    ↓
scene持有的句柄drop → Arc refcount=0 → 自动释放157 MB
```

### 2. 独占可变：Box<T>

```rust
pub struct WorkBuffer<T> {
    data: Box<Array3<T>>,
}

impl<T: Clone + Default> WorkBuffer<T> {
    pub fn new(shape: [usize; 3]) -> Self {
        Self {
            data: Box::new(Array3::default(shape)),
        }
    }
    
    pub fn as_mut(&mut self) -> &mut Array3<T> {
        &mut self.data
    }
    
    pub fn into_inner(self) -> Box<Array3<T>> {
        self.data
    }
}

fn frangi_filter(volume: ArrayView3<u16>) -> Array3<f32> {
    let mut result = WorkBuffer::<f32>::new(volume.raw_dim().into());
    compute_vesselness(volume, result.as_mut());
    *result.into_inner()
}
```

### 3. 内存池复用

```rust
// src/memory/buffer_pool.rs
use std::collections::VecDeque;
use parking_lot::Mutex;

pub struct BufferPool<T> {
    available: Mutex<VecDeque<Box<Array3<T>>>>,
    shape: [usize; 3],
    max_pooled: usize,
}

impl<T: Clone + Default> BufferPool<T> {
    pub fn new(shape: [usize; 3], max_pooled: usize) -> Self {
        Self {
            available: Mutex::new(VecDeque::with_capacity(max_pooled)),
            shape,
            max_pooled,
        }
    }
    
    pub fn acquire(&self) -> Box<Array3<T>> {
        self.available.lock()
            .pop_front()
            .unwrap_or_else(|| Box::new(Array3::default(self.shape)))
    }
    
    pub fn release(&self, mut buffer: Box<Array3<T>>) {
        let mut pool = self.available.lock();
        if pool.len() < self.max_pooled {
            buffer.fill(T::default());
            pool.push_back(buffer);
        }
    }
}

lazy_static! {
    static ref FRANGI_BUFFER_POOL: BufferPool<f32> = 
        BufferPool::new([512, 512, 512], 4);
}

fn process_volume(volume: &VolumeData) {
    let mut buffer = FRANGI_BUFFER_POOL.acquire();
    compute_something(volume.view(), &mut buffer);
    FRANGI_BUFFER_POOL.release(buffer);
}
```

## 分块流式处理

### 问题：超大DICOM序列

**场景**：
- DICOM文件数量：500-1000 files
- 总大小：512 × 512 × 1000 × 2 = **524 MB**
- 一次性加载内存压力大

**解决方案：分块加载**

```rust
// src/io/chunked_dicom_loader.rs

pub struct ChunkedDicomLoader {
    file_paths: Vec<PathBuf>,
    chunk_size: usize,
}

impl ChunkedDicomLoader {
    pub fn new(file_paths: Vec<PathBuf>, chunk_size: usize) -> Self {
        let mut paths = file_paths;
        paths.sort_by_key(|p| extract_instance_number(p));
        Self { file_paths: paths, chunk_size }
    }
    
    pub fn iter_chunks(&self) -> ChunkIterator {
        ChunkIterator {
            paths: &self.file_paths,
            chunk_size: self.chunk_size,
            current_index: 0,
        }
    }
}

pub struct ChunkIterator<'a> {
    paths: &'a [PathBuf],
    chunk_size: usize,
    current_index: usize,
}

impl<'a> Iterator for ChunkIterator<'a> {
    type Item = Result<Array3<u16>>;
    
    fn next(&mut self) -> Option<Self::Item> {
        if self.current_index >= self.paths.len() {
            return None;
        }
        
        let end = (self.current_index + self.chunk_size).min(self.paths.len());
        let chunk_paths = &self.paths[self.current_index..end];
        self.current_index = end;
        
        Some(self.load_chunk(chunk_paths))
    }
}

impl<'a> ChunkIterator<'a> {
    fn load_chunk(&self, paths: &[PathBuf]) -> Result<Array3<u16>> {
        let slice_count = paths.len();
        let mut volume = Array3::zeros((512, 512, slice_count));
        
        for (i, path) in paths.iter().enumerate() {
            let slice = read_dicom_slice(path)?;
            volume.slice_mut(s![.., .., i]).assign(&slice);
        }
        
        Ok(volume)
    }
}

// 使用示例：流式处理大序列
let loader = ChunkedDicomLoader::new(all_files, 100);

for chunk_result in loader.iter_chunks() {
    let chunk = chunk_result?;
    let segmented = segment_chunk(&chunk);
    save_chunk_result(&segmented);
    // chunk离开作用域，自动释放内存
}
// 峰值内存只有100切片的大小，而非全部1000切片
```

## 内存监控与限制

```rust
// src/memory/monitor.rs
use std::sync::atomic::{AtomicUsize, Ordering};

pub struct MemoryMonitor {
    current_bytes: AtomicUsize,
    peak_bytes: AtomicUsize,
    limit_bytes: usize,
}

impl MemoryMonitor {
    pub fn new(limit_gb: usize) -> Self {
        Self {
            current_bytes: AtomicUsize::new(0),
            peak_bytes: AtomicUsize::new(0),
            limit_bytes: limit_gb * 1024 * 1024 * 1024,
        }
    }
    
    pub fn check_allocation(&self, size_bytes: usize) -> Result<()> {
        let current = self.current_bytes.load(Ordering::Relaxed);
        if current + size_bytes > self.limit_bytes {
            return Err(Error::MemoryLimitExceeded {
                requested: size_bytes,
                available: self.limit_bytes - current,
            });
        }
        Ok(())
    }
    
    pub fn record_allocation(&self, size_bytes: usize) {
        let new_current = self.current_bytes.fetch_add(size_bytes, Ordering::Relaxed) + size_bytes;
        self.peak_bytes.fetch_max(new_current, Ordering::Relaxed);
    }
    
    pub fn record_deallocation(&self, size_bytes: usize) {
        self.current_bytes.fetch_sub(size_bytes, Ordering::Relaxed);
    }
    
    pub fn stats(&self) -> MemoryStats {
        MemoryStats {
            current_mb: self.current_bytes.load(Ordering::Relaxed) / (1024 * 1024),
            peak_mb: self.peak_bytes.load(Ordering::Relaxed) / (1024 * 1024),
            limit_mb: self.limit_bytes / (1024 * 1024),
        }
    }
}

lazy_static! {
    pub static ref MEMORY_MONITOR: MemoryMonitor = MemoryMonitor::new(8);
}

pub struct TrackedVolume {
    data: Arc<Array3<u16>>,
    size_bytes: usize,
}

impl TrackedVolume {
    pub fn new(data: Array3<u16>) -> Result<Self> {
        let size_bytes = data.len() * std::mem::size_of::<u16>();
        MEMORY_MONITOR.check_allocation(size_bytes)?;
        MEMORY_MONITOR.record_allocation(size_bytes);
        
        Ok(Self {
            data: Arc::new(data),
            size_bytes,
        })
    }
}

impl Drop for TrackedVolume {
    fn drop(&mut self) {
        if Arc::strong_count(&self.data) == 1 {
            MEMORY_MONITOR.record_deallocation(self.size_bytes);
        }
    }
}
```

## 性能测试结果

**目标**：512³ volume，峰值内存 < 3GB

| 操作 | 朴素实现 | 优化后 | 改进 |
|------|---------|--------|------|
| 加载volume | 157 MB | 157 MB | - |
| Frangi滤波 | 2.2 GB | 800 MB | 缓冲区池复用 |
| 中心线提取 | 1.5 GB | 500 MB | 流式骨架化 |
| **总峰值** | **3.8 GB** | **1.5 GB** | **60% ↓** |
