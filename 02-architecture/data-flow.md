# 数据流设计

## 主要数据流管线

### Pipeline 1: DICOM加载 → 显示

```
用户操作: 选择DICOM目录
    ↓
[UI Layer] xq-gui::FileDialog
    ↓ PathBuf
[IO Layer] xq-dicom::DicomReader::load_series()
    ↓ 异步任务
tokio::spawn(async {
    for file in files {
        读取DICOM文件
        解析pixel data
        发送进度更新 → UI
    }
    组装Array3<u16>
})
    ↓ VolumeData
[Memory Layer] Arc<VolumeData>
    ↓ 借用view()
[Rendering Layer] wgpu上传纹理
    ↓
GPU Buffer → 体渲染Shader → 屏幕
```

**数据形态变化**：
```
DICOM文件(.dcm) 
    → Vec<u8> 原始字节
    → DicomObject (dicom-rs)
    → Array2<u16> 单切片
    → Array3<u16> 完整volume (512×512×300)
    → Arc<Array3<u16>> 共享引用
    → ArrayView3<u16> 零拷贝视图
    → wgpu::Buffer GPU内存
    → 屏幕像素
```

### Pipeline 2: 血管分割完整流程

```
[输入] Arc<VolumeData> (原始CTA)
    ↓ view()
[Step 1] Frangi滤波
    xq-algorithms::FrangiFilter::apply()
    - 多尺度高斯滤波
    - Hessian矩阵计算
    - 特征值分解
    - Vesselness度量
    ↓ Array3<f32> (血管增强图)
    
[Step 2] 阈值分割
    threshold(frangi_result, 0.5)
    ↓ Array3<bool> (二值mask)
    
[Step 3] 连通域分析
    connected_components(mask)
    ↓ Vec<Component> (分离的血管段)
    
[Step 4] 中心线提取
    xq-algorithms::CenterlineExtractor::extract()
    - 距离变换
    - 骨架化
    - 分支检测
    ↓ Vec<Centerline> (中心线图)
    
[Step 5] 添加到Scene
    scene.add_node(node_id, centerlines)
    ↓ 存储在XQProject

[Step 6] 可视化
    VolumeRenderer::render_centerlines()
    ↓ GPU线段渲染 → 屏幕
```

**数据量变化**：
```
原始volume:     512×512×300×2B  = 157 MB
Frangi结果:     512×512×300×4B  = 314 MB
二值mask:       512×512×300×1B  = 78 MB
中心线:         ~1000点×3×4B    = 12 KB
总峰值内存:                       ~550 MB
```

### Pipeline 3: AI分割 + CFD模拟

```
[输入] Arc<VolumeData>
    ↓ view()
[AI预处理]
    - Resize到nnU-Net输入尺寸
    - 归一化到[-1, 1]
    - 转换为NCHW格式
    ↓ Array4<f32> (1×1×H×W×D)
    
[ONNX推理]
    xq-ai::NnUNetInference::segment()
    - 加载.onnx模型
    - ort::Session::run()
    ↓ Array4<f32> (1×C×H×W×D) logits
    
[AI后处理]
    - Softmax归一化
    - Argmax取最大概率类别
    - Resize回原始尺寸
    ↓ Array3<u8> (分割mask)
    
[中心线提取]
    CenterlineExtractor::extract(mask)
    ↓ Vec<Centerline>
    
[CFD网络构建]
    xq-cfd::ArterialNetwork::from_centerlines()
    - 节点编号
    - 半径估计
    - 长度计算
    ↓ ArterialNetwork结构
    
[1D血流求解]
    OneDSolver::solve(network, boundary_conditions)
    - 时间步进
    - MUSCL有限体积法
    - Windkessel边界
    ↓ FlowField (压力+流速时间序列)
    
[结果存储]
    scene.add_node(cfd_result_id, flow_field)
    
[可视化]
    - 中心线着色（按压力）
    - 动画播放时间序列
    ↓ 屏幕
```

## 数据传递模式

### 1. 所有权转移（Move）

**场景**：数据生产者创建后不再使用

```rust
// DicomReader生成VolumeData后转移给App
pub async fn load_series(self) -> Result<VolumeData> {
    let volume = /* ... */;
    Ok(volume)  // 所有权转移
}

// App接收
let volume = reader.load_series().await?;
self.volumes.insert(name, Arc::new(volume));
```

**优点**：
- 明确语义：调用者获得完全控制权
- 零拷贝
- 避免生命周期标注

### 2. 共享引用（Arc<T>）

**场景**：多处需要只读访问

```rust
pub struct XQApp {
    volumes: HashMap<String, Arc<VolumeData>>,
}

impl XQApp {
    fn segment_vessels(&self, volume_name: &str) {
        let volume = self.volumes.get(volume_name).unwrap();
        
        // 传递Arc clone（只增加refcount）
        let vol_clone = Arc::clone(volume);
        
        tokio::spawn(async move {
            let result = frangi_filter(vol_clone.view()).await;
            // vol_clone在这里drop，refcount-1
        });
        
        // volume在App中保持有效
    }
}
```

**优点**：
- 线程安全
- 多任务并发处理同一数据
- 自动内存管理

### 3. 借用视图（ArrayView）

**场景**：算法函数临时访问

```rust
pub fn frangi_filter(volume: ArrayView3<u16>) -> Array3<f32> {
    // 只读访问，不持有所有权
    let (h, w, d) = volume.dim();
    let mut result = Array3::zeros((h, w, d));
    
    for scale in scales {
        compute_at_scale(volume, scale, &mut result);
    }
    
    result  // 返回新数据
}

// 调用
let volume: Arc<VolumeData> = /* ... */;
let frangi_result = frangi_filter(volume.view());  // 借用
```

**优点**：
- 零拷贝
- 编译期生命周期检查
- 函数签名清晰（只读）

### 4. 通道传递（mpsc/oneshot）

**场景**：异步任务进度反馈

```rust
pub async fn load_with_progress(
    files: Vec<PathBuf>,
    progress_tx: mpsc::Sender<LoadProgress>,
) -> Result<VolumeData> {
    for (i, file) in files.iter().enumerate() {
        let slice = load_slice(file).await?;
        
        // 发送进度
        progress_tx.send(LoadProgress::Progress {
            current: i + 1,
            total: files.len(),
        }).await?;
    }
    
    let volume = assemble(slices);
    
    // 发送完成
    progress_tx.send(LoadProgress::Completed {
        volume: volume.clone(),
    }).await?;
    
    Ok(volume)
}

// 接收端
let (tx, mut rx) = mpsc::channel(32);

tokio::spawn(load_with_progress(files, tx));

while let Some(progress) = rx.recv().await {
    match progress {
        LoadProgress::Progress { current, total } => {
            update_ui(current, total);
        }
        LoadProgress::Completed { volume } => {
            self.current_volume = Some(Arc::new(volume));
        }
    }
}
```

**优点**：
- 解耦生产者/消费者
- 背压控制（channel容量）
- 取消机制（drop sender）

## 内存热点分析

### 热点1：Frangi滤波临时缓冲区

**问题**：8个尺度需要8个临时缓冲区

```rust
// ❌ 朴素实现：每次分配
for scale in scales {
    let mut hessian = Array3::zeros((h, w, d));  // 314 MB分配
    compute_hessian(volume, scale, &mut hessian);
    // hessian drop → 314 MB释放
}
// 总分配：314 MB × 8 = 2.5 GB
```

**优化**：缓冲区池复用

```rust
// ✅ 优化：复用缓冲区
let mut buffer = BUFFER_POOL.acquire();  // 一次314 MB分配

for scale in scales {
    compute_hessian(volume, scale, buffer.as_mut());
    combine_into_result(&buffer, &mut result);
    buffer.fill(0.0);  // 清零复用
}

BUFFER_POOL.release(buffer);
// 总分配：314 MB × 1 = 314 MB
```

### 热点2：DICOM加载中间切片

**问题**：1000个切片存在Vec中等待组装

```rust
// ❌ 内存峰值高
let mut slices = Vec::new();
for file in files {
    let slice = load_slice(file).await?;
    slices.push(slice);  // 累积内存
}
// 峰值：512×512×1000×2B = 524 MB
let volume = assemble_slices(slices);
```

**优化**：直接写入目标volume

```rust
// ✅ 降低峰值
let mut volume = Array3::zeros((512, 512, files.len()));

for (z, file) in files.iter().enumerate() {
    let slice = load_slice(file).await?;
    volume.slice_mut(s![.., .., z]).assign(&slice);
    // slice立即drop
}
// 峰值：512×512×1000×2B = 524 MB（无额外开销）
```

### 热点3：GPU上传

**问题**：CPU→GPU需要staging buffer

```rust
// CPU memory (157 MB)
let volume: Array3<u16> = /* ... */;

// Staging buffer (157 MB)
let staging = device.create_buffer_init(&BufferInitDescriptor {
    contents: volume.as_slice().unwrap(),
    usage: BufferUsages::COPY_SRC,
});

// GPU buffer (157 MB)
let gpu_buffer = device.create_buffer(&BufferDescriptor {
    size: 157 * 1024 * 1024,
    usage: BufferUsages::STORAGE | BufferUsages::COPY_DST,
});

encoder.copy_buffer_to_buffer(&staging, 0, &gpu_buffer, 0, size);

// 峰值：157 MB × 3 = 471 MB
```

**优化**：流式上传

```rust
// ✅ 分块上传
const CHUNK_SIZE: usize = 50;  // 50个切片一批

for chunk_start in (0..depth).step_by(CHUNK_SIZE) {
    let chunk_end = (chunk_start + CHUNK_SIZE).min(depth);
    let chunk = volume.slice(s![.., .., chunk_start..chunk_end]);
    
    // 只分配chunk大小的staging buffer
    let staging = device.create_buffer_init(/* chunk */);
    encoder.copy_buffer_to_buffer(/* chunk */);
    
    queue.submit([encoder.finish()]);
    // staging drop
}

// 峰值：157 MB (CPU) + 50切片×2 = 207 MB
```

## 数据版本化

### 问题：撤销/重做支持

**场景**：用户调整Frangi参数，需要回退

```rust
pub struct VersionedData<T> {
    current: Arc<T>,
    history: VecDeque<Arc<T>>,
    max_history: usize,
}

impl<T> VersionedData<T> {
    pub fn push(&mut self, data: T) {
        if self.history.len() >= self.max_history {
            self.history.pop_front();
        }
        
        let old_current = std::mem::replace(&mut self.current, Arc::new(data));
        self.history.push_back(old_current);
    }
    
    pub fn undo(&mut self) -> Option<Arc<T>> {
        self.history.pop_back().map(|prev| {
            let old_current = std::mem::replace(&mut self.current, prev);
            Some(old_current)
        })
    }
}

// 使用
pub struct XQApp {
    volume_history: VersionedData<VolumeData>,
}

impl XQApp {
    fn apply_filter(&mut self) {
        let filtered = frangi_filter(self.volume_history.current());
        self.volume_history.push(filtered);  // Arc只增加refcount
    }
    
    fn undo(&mut self) {
        self.volume_history.undo();
    }
}
```

**内存开销**：
- 10个历史版本
- 每个版本Arc<VolumeData> = 8 bytes指针
- 实际数据Arc共享，只占157 MB × 版本数（如果完全不同）
- 如果使用Copy-on-Write，可以进一步优化

## 数据持久化

```rust
// 保存项目
pub fn save_project(project: &XQProject, path: &Path) -> Result<()> {
    // 序列化为JSON
    let json = serde_json::to_string(&project)?;
    std::fs::write(path, json)?;
    
    // 大数据单独保存为二进制
    for (id, volume) in project.volumes() {
        let bin_path = path.with_extension(format!("volume_{}.bin", id));
        save_volume_binary(volume, &bin_path)?;
    }
    
    Ok(())
}

fn save_volume_binary(volume: &VolumeData, path: &Path) -> Result<()> {
    use std::io::Write;
    
    let mut file = std::fs::File::create(path)?;
    
    // 写入元数据
    file.write_all(&volume.dimensions[0].to_le_bytes())?;
    file.write_all(&volume.dimensions[1].to_le_bytes())?;
    file.write_all(&volume.dimensions[2].to_le_bytes())?;
    
    // 写入像素数据
    let data_slice = volume.view().as_slice().unwrap();
    file.write_all(bytemuck::cast_slice(data_slice))?;
    
    Ok(())
}
```

## 性能监控埋点

```rust
pub struct DataFlowMetrics {
    load_time_ms: AtomicU64,
    process_time_ms: AtomicU64,
    peak_memory_mb: AtomicUsize,
}

impl DataFlowMetrics {
    pub fn record_load<F, T>(&self, f: F) -> T
    where
        F: FnOnce() -> T,
    {
        let start = Instant::now();
        let result = f();
        let elapsed = start.elapsed().as_millis() as u64;
        
        self.load_time_ms.fetch_add(elapsed, Ordering::Relaxed);
        result
    }
}

// 使用
let volume = METRICS.record_load(|| {
    reader.load_series_blocking()
});
```
