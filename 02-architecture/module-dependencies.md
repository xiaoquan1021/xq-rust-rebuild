# 模块依赖与调用关系

## 依赖层次

### L0: 基础层 (xq-core)

**职责**：定义核心数据结构，不依赖其他内部模块

```rust
// xq-core/src/lib.rs

pub struct NodeId(u64);

pub struct XQDataNode {
    id: NodeId,
    domain_type: String,
    display_name: String,
}

pub struct XQScene {
    nodes: HashMap<NodeId, Arc<XQDataNode>>,
}

pub struct XQProject {
    scene: XQScene,
}
```

**导出API**：
- `NodeId` - 唯一标识符
- `XQDataNode` - 数据节点
- `XQScene` - 节点容器
- `XQProject` - 项目根对象
- `Error`, `Result` - 统一错误类型

**调用者**：所有上层模块

---

### L1: 工具层 (xq-memory)

**职责**：内存管理工具，只依赖xq-core

```rust
// xq-memory/src/lib.rs

use xq_core::{NodeId, Result};

pub struct VolumeData {
    data: Arc<Array3<u16>>,
    node_id: NodeId,  // 关联core层NodeId
}

pub struct BufferPool<T> {
    buffers: Mutex<VecDeque<Box<Array3<T>>>>,
}

pub static MEMORY_MONITOR: MemoryMonitor = ...;
```

**导出API**：
- `VolumeData` - 体数据包装
- `BufferPool` - 缓冲区池
- `MemoryMonitor` - 内存监控
- `AsyncDicomLoader` - 异步加载器

**调用关系**：
```
xq-memory
    ↓ 使用
xq-core (NodeId, Result)
```

---

### L2: 算法层 (xq-algorithms)

**职责**：医学图像算法，依赖core + memory

```rust
// xq-algorithms/src/lib.rs

use xq_core::{NodeId, Result};
use xq_memory::{VolumeData, BufferPool};

pub struct FrangiFilter {
    scales: Vec<f64>,
    buffer_pool: Arc<BufferPool<f32>>,
}

impl FrangiFilter {
    pub fn apply(&self, volume: &VolumeData) -> Result<Array3<f32>> {
        let mut buffer = self.buffer_pool.acquire();
        // 使用VolumeData.view()获取数据
        compute_vesselness(volume.view(), buffer.as_mut());
        Ok(*buffer.into_inner())
    }
}

pub struct CenterlineExtractor {
    // ...
}
```

**导出API**：
- `FrangiFilter` - Frangi血管滤波
- `CenterlineExtractor` - 中心线提取
- `VesselSegmentation` - 血管分割
- `MarchingCubes` - 表面重建

**调用关系**：
```
xq-algorithms
    ↓ 使用
xq-memory (VolumeData, BufferPool)
    ↓ 使用
xq-core (NodeId, Result)
```

---

### L3: 领域层 (xq-dicom, xq-cfd, xq-ai)

#### xq-dicom: DICOM处理

```rust
// xq-dicom/src/reader.rs

use xq_core::{NodeId, XQDataNode, Result};
use xq_memory::VolumeData;

pub struct DicomReader {
    series_uid: String,
}

impl DicomReader {
    pub async fn load_series(&self) -> Result<VolumeData> {
        // 1. 读取DICOM文件
        let slices = self.read_all_slices().await?;
        
        // 2. 组装volume
        let array = assemble_volume(slices)?;
        
        // 3. 包装为VolumeData
        let node_id = NodeId::generate();
        Ok(VolumeData::new(array, node_id))
    }
}
```

**调用关系**：
```
xq-dicom
    ↓ 创建
xq-memory::VolumeData
    ↓ 使用
xq-core::NodeId
```

#### xq-cfd: 血流模拟

```rust
// xq-cfd/src/solver_1d.rs

use xq_core::{Result, NodeId};
use xq_algorithms::CenterlineExtractor;

pub struct OneDSolver {
    network: ArterialNetwork,
}

impl OneDSolver {
    pub fn from_centerline(
        extractor: &CenterlineExtractor,
        volume: &VolumeData,
    ) -> Result<Self> {
        // 1. 提取中心线
        let centerlines = extractor.extract(volume)?;
        
        // 2. 构建动脉网络
        let network = ArterialNetwork::from_centerlines(centerlines)?;
        
        Ok(Self { network })
    }
    
    pub fn solve(&self, params: SolverParams) -> Result<FlowField> {
        // 求解1D方程
        todo!()
    }
}
```

**调用关系**：
```
xq-cfd
    ↓ 使用
xq-algorithms::CenterlineExtractor
    ↓ 使用
xq-memory::VolumeData
```

#### xq-ai: AI推理

```rust
// xq-ai/src/onnx_runtime.rs

use xq_core::Result;
use xq_memory::VolumeData;

pub struct NnUNetInference {
    session: ort::Session,
}

impl NnUNetInference {
    pub fn segment(&self, volume: &VolumeData) -> Result<Array3<u8>> {
        // 1. 预处理
        let input = preprocess(volume.view())?;
        
        // 2. ONNX推理
        let output = self.session.run(vec![input])?;
        
        // 3. 后处理
        let mask = postprocess(output)?;
        
        Ok(mask)
    }
}
```

**调用关系**：
```
xq-ai
    ↓ 使用
xq-memory::VolumeData
    ↓ 使用
xq-core::Result
```

---

### L4: 应用层 (xq-gui)

**职责**：整合所有模块，提供用户界面

```rust
// xq-gui/src/app.rs

use xq_core::{XQProject, XQScene, NodeId};
use xq_dicom::DicomReader;
use xq_algorithms::{FrangiFilter, CenterlineExtractor};
use xq_cfd::OneDSolver;
use xq_ai::NnUNetInference;
use xq_memory::VolumeData;

pub struct XQApp {
    project: XQProject,
    current_volume: Option<Arc<VolumeData>>,
    
    // 算法实例
    frangi_filter: FrangiFilter,
    centerline_extractor: CenterlineExtractor,
    cfd_solver: Option<OneDSolver>,
    ai_inference: Option<NnUNetInference>,
}

impl XQApp {
    // 加载DICOM
    async fn load_dicom(&mut self, path: PathBuf) {
        let reader = DicomReader::new(path);
        let volume = reader.load_series().await.unwrap();
        self.current_volume = Some(Arc::new(volume));
    }
    
    // 血管分割
    fn segment_vessels(&mut self) {
        let volume = self.current_volume.as_ref().unwrap();
        
        // 1. Frangi滤波
        let frangi_result = self.frangi_filter.apply(volume).unwrap();
        
        // 2. 阈值分割
        let mask = threshold(&frangi_result, 0.5);
        
        // 3. 添加到scene
        let node_id = NodeId::generate();
        self.project.scene().add_node(node_id, "Segmentation");
    }
    
    // 中心线提取 + CFD
    fn run_cfd_simulation(&mut self) {
        let volume = self.current_volume.as_ref().unwrap();
        
        // 1. 提取中心线
        let centerlines = self.centerline_extractor.extract(volume).unwrap();
        
        // 2. 构建CFD求解器
        let solver = OneDSolver::from_centerline(&self.centerline_extractor, volume).unwrap();
        
        // 3. 求解
        let flow_field = solver.solve(default_params()).unwrap();
        
        self.cfd_solver = Some(solver);
    }
}
```

**调用关系**：
```
xq-gui
    ↓ 编排
xq-dicom, xq-algorithms, xq-cfd, xq-ai
    ↓ 使用
xq-memory
    ↓ 使用
xq-core
```

## 完整调用链示例

### 场景1：加载DICOM → Frangi滤波 → 显示

```rust
// 1. 用户点击"Load DICOM"
xq-gui::XQApp::load_dicom()
    ↓
xq-dicom::DicomReader::load_series()
    ↓ 创建
xq-memory::VolumeData::new(array, node_id)
    ↓ 生成
xq-core::NodeId::generate()

// 2. 用户点击"Segment Vessels"
xq-gui::XQApp::segment_vessels()
    ↓
xq-algorithms::FrangiFilter::apply(volume)
    ↓ 获取数据
xq-memory::VolumeData::view()
    ↓ 申请缓冲区
xq-memory::BufferPool::acquire()
    ↓ 并行计算
rayon::par_iter() + compute_hessian()
    ↓ 返回结果
Array3<f32>

// 3. 显示结果
xq-gui::VolumeRenderer::render(frangi_result)
    ↓ GPU上传
wgpu::Queue::write_buffer()
```

### 场景2：AI分割 → 中心线 → CFD模拟

```rust
// 1. AI分割
xq-gui::XQApp::ai_segment()
    ↓
xq-ai::NnUNetInference::segment(volume)
    ↓ 预处理
xq-ai::preprocess(volume.view())
    ↓ ONNX推理
ort::Session::run()
    ↓ 返回
Array3<u8> (mask)

// 2. 中心线提取
xq-gui::XQApp::extract_centerline()
    ↓
xq-algorithms::CenterlineExtractor::extract(mask)
    ↓ 距离变换
xq-algorithms::distance_transform()
    ↓ 骨架化
xq-algorithms::skeletonize_3d()
    ↓ 返回
Vec<Centerline>

// 3. CFD模拟
xq-gui::XQApp::run_cfd()
    ↓
xq-cfd::OneDSolver::from_centerline(centerlines)
    ↓ 构建网络
xq-cfd::ArterialNetwork::from_centerlines()
    ↓ 求解
xq-cfd::OneDSolver::solve(params)
    ↓ 返回
FlowField
```

## 循环依赖防御

### 禁止的依赖

❌ **xq-core 依赖任何上层模块**
```rust
// xq-core/Cargo.toml
[dependencies]
# ❌ 不允许
xq-memory = { path = "../xq-memory" }
```

❌ **xq-memory 依赖 xq-algorithms**
```rust
// xq-memory/Cargo.toml
[dependencies]
# ❌ 不允许
xq-algorithms = { path = "../xq-algorithms" }
```

### 解耦策略

**问题**：xq-algorithms想使用xq-dicom加载数据

❌ **错误方案**：直接依赖
```rust
// xq-algorithms/Cargo.toml
[dependencies]
xq-dicom = { path = "../xq-dicom" }  // ❌ 循环依赖
```

✅ **正确方案1**：通过trait抽象
```rust
// xq-algorithms/src/loader_trait.rs
pub trait VolumeLoader {
    async fn load(&self, path: &Path) -> Result<VolumeData>;
}

// xq-dicom/src/reader.rs
impl VolumeLoader for DicomReader {
    async fn load(&self, path: &Path) -> Result<VolumeData> {
        self.load_series().await
    }
}

// xq-gui调用时组装
let loader: Box<dyn VolumeLoader> = Box::new(DicomReader::new());
let volume = loader.load(&path).await?;
```

✅ **正确方案2**：在应用层组合
```rust
// xq-gui/src/app.rs
async fn load_and_process(&mut self, path: PathBuf) {
    // 分离加载和处理
    let volume = DicomReader::new(path).load_series().await?;
    let result = self.frangi_filter.apply(&volume)?;
}
```

## 跨模块数据传递

### 1. 所有权转移

```rust
// xq-dicom加载 → xq-gui持有
let volume: VolumeData = reader.load_series().await?;
self.current_volume = Some(Arc::new(volume));  // 转移所有权
```

### 2. 共享引用

```rust
// xq-gui → xq-algorithms
let volume_ref = self.current_volume.as_ref().unwrap();
let result = self.frangi_filter.apply(volume_ref)?;  // 借用
```

### 3. 通过NodeId关联

```rust
// xq-core管理节点
let volume_node_id = NodeId::generate();
scene.add_node(volume_node_id, volume);

// xq-gui通过ID获取
let volume = scene.get_node(volume_node_id).unwrap();
```

## 错误传播链

```rust
// 底层错误定义
// xq-core/src/error.rs
#[derive(Error, Debug)]
pub enum CoreError {
    #[error("Node not found: {0:?}")]
    NodeNotFound(NodeId),
}

// 中层包装
// xq-algorithms/src/error.rs
#[derive(Error, Debug)]
pub enum AlgorithmError {
    #[error("Core error: {0}")]
    Core(#[from] xq_core::Error),
    
    #[error("Invalid parameters: {0}")]
    InvalidParams(String),
}

// 顶层统一处理
// xq-gui/src/error.rs
#[derive(Error, Debug)]
pub enum AppError {
    #[error("Algorithm error: {0}")]
    Algorithm(#[from] xq_algorithms::Error),
    
    #[error("DICOM error: {0}")]
    Dicom(#[from] xq_dicom::Error),
}

// 用户界面展示
impl XQApp {
    fn show_error(&self, err: AppError) {
        match err {
            AppError::Algorithm(e) => show_dialog("Algorithm failed", e),
            AppError::Dicom(e) => show_dialog("DICOM load failed", e),
        }
    }
}
```

## 构建顺序

```bash
# Cargo workspace自动处理拓扑排序
cargo build --workspace

# 等价于按依赖顺序：
cargo build -p xq-core
cargo build -p xq-memory
cargo build -p xq-algorithms
cargo build -p xq-dicom
cargo build -p xq-cfd
cargo build -p xq-ai
cargo build -p xq-gui
```

## 依赖版本锁定

```toml
# Cargo.lock (git跟踪)
# 确保所有开发者使用相同版本

[[package]]
name = "xq-core"
version = "0.1.0"
dependencies = [
    "serde 1.0.195",
    "thiserror 1.0.56",
]

[[package]]
name = "xq-algorithms"
version = "0.1.0"
dependencies = [
    "xq-core 0.1.0",
    "xq-memory 0.1.0",
    "ndarray 0.15.6",
]
```
