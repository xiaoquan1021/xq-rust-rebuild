# Rust Crate 架构设计

## 项目结构

### Workspace布局

```
xq-rebuild/
├── Cargo.toml                 # workspace根配置
├── crates/
│   ├── xq-core/              # 核心数据结构
│   ├── xq-dicom/             # DICOM读写
│   ├── xq-algorithms/        # 医学图像算法
│   ├── xq-memory/            # 内存管理
│   ├── xq-cfd/               # 血流模拟
│   ├── xq-ai/                # AI推理
│   ├── xq-gui/               # egui桌面应用
│   └── xq-cli/               # 命令行工具（可选）
├── tests/                    # 集成测试
├── benches/                  # 性能基准测试
└── examples/                 # 示例代码
```

### Workspace Cargo.toml

```toml
[workspace]
members = [
    "crates/xq-core",
    "crates/xq-dicom",
    "crates/xq-algorithms",
    "crates/xq-memory",
    "crates/xq-cfd",
    "crates/xq-ai",
    "crates/xq-gui",
]

resolver = "2"

[workspace.package]
version = "0.1.0"
edition = "2021"
license = "MIT"
authors = ["XQ Team"]

[workspace.dependencies]
# 共享依赖版本
ndarray = "0.15"
serde = { version = "1.0", features = ["derive"] }
thiserror = "1.0"
tokio = { version = "1.35", features = ["full"] }
rayon = "1.8"

# 内部crate
xq-core = { path = "crates/xq-core" }
xq-dicom = { path = "crates/xq-dicom" }
xq-algorithms = { path = "crates/xq-algorithms" }
xq-memory = { path = "crates/xq-memory" }
```

## 核心Crate设计

### 1. xq-core：核心数据结构

```
xq-core/
├── Cargo.toml
├── src/
│   ├── lib.rs              # 公共API入口
│   ├── node.rs             # NodeId, XQDataNode
│   ├── scene.rs            # XQScene
│   ├── project.rs          # XQProject
│   ├── types.rs            # 公共类型定义
│   └── error.rs            # 统一错误类型
└── tests/
    ├── node_tests.rs
    └── scene_tests.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-core"
version.workspace = true
edition.workspace = true

[dependencies]
serde = { workspace = true }
thiserror = { workspace = true }
uuid = "1.6"

[dev-dependencies]
criterion = "0.5"
```

**src/lib.rs**：
```rust
//! XQ核心数据结构
//! 
//! 提供NodeId、XQDataNode、XQScene、XQProject等基础类型

pub mod node;
pub mod scene;
pub mod project;
pub mod types;
pub mod error;

// 导出公共API
pub use node::{NodeId, XQDataNode};
pub use scene::XQScene;
pub use project::XQProject;
pub use error::{Error, Result};
```

**src/error.rs**：
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum Error {
    #[error("Node ID already exists: {0:?}")]
    DuplicateNodeId(NodeId),
    
    #[error("Node not found: {0:?}")]
    NodeNotFound(NodeId),
    
    #[error("Invalid node: {0}")]
    InvalidNode(String),
}

pub type Result<T> = std::result::Result<T, Error>;
```

### 2. xq-dicom：DICOM处理

```
xq-dicom/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── reader.rs           # DICOM文件读取
│   ├── writer.rs           # DICOM写入
│   ├── series.rs           # Series组织
│   ├── metadata.rs         # 元数据提取
│   └── pixel_data.rs       # 像素解码
└── tests/
    └── integration_tests.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-dicom"
version.workspace = true
edition.workspace = true

[dependencies]
xq-core = { workspace = true }
xq-memory = { workspace = true }

dicom = "0.7"
dicom-object = "0.7"
dicom-pixeldata = "0.3"
ndarray = { workspace = true }
tokio = { workspace = true }
```

**src/lib.rs**：
```rust
//! DICOM文件读写

pub mod reader;
pub mod writer;
pub mod series;
pub mod metadata;
pub mod pixel_data;

pub use reader::DicomReader;
pub use series::DicomSeries;
pub use metadata::DicomMetadata;

use xq_core::Result;
```

### 3. xq-algorithms：医学图像算法

```
xq-algorithms/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── frangi.rs           # Frangi vesselness
│   ├── centerline.rs       # 中心线提取
│   ├── segmentation.rs     # 分割算法
│   ├── mesh.rs             # 网格生成
│   └── filters/            # 滤波器
│       ├── mod.rs
│       ├── gaussian.rs
│       └── hessian.rs
└── benches/
    └── frangi_benchmark.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-algorithms"
version.workspace = true
edition.workspace = true

[dependencies]
xq-core = { workspace = true }
xq-memory = { workspace = true }

ndarray = { workspace = true }
ndarray-stats = "0.5"
nalgebra = "0.32"
rayon = { workspace = true }

[dev-dependencies]
criterion = "0.5"
```

**src/lib.rs**：
```rust
//! 医学图像处理算法

pub mod frangi;
pub mod centerline;
pub mod segmentation;
pub mod mesh;
pub mod filters;

pub use frangi::FrangiFilter;
pub use centerline::CenterlineExtractor;
pub use segmentation::{VesselSegmentation, SegmentationParams};
```

### 4. xq-memory：内存管理

```
xq-memory/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── volume_data.rs      # VolumeData包装
│   ├── buffer_pool.rs      # 缓冲区池
│   ├── monitor.rs          # 内存监控
│   └── streaming.rs        # 流式加载
└── tests/
    └── pool_tests.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-memory"
version.workspace = true
edition.workspace = true

[dependencies]
ndarray = { workspace = true }
parking_lot = "0.12"
tokio = { workspace = true }
lazy_static = "1.4"
```

**src/lib.rs**：
```rust
//! 内存管理工具

pub mod volume_data;
pub mod buffer_pool;
pub mod monitor;
pub mod streaming;

pub use volume_data::VolumeData;
pub use buffer_pool::{BufferPool, PooledBuffer};
pub use monitor::{MemoryMonitor, MEMORY_MONITOR};
```

### 5. xq-cfd：血流模拟

```
xq-cfd/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── solver_1d.rs        # 1D血流求解器
│   ├── network.rs          # 动脉网络
│   ├── boundary.rs         # 边界条件
│   └── windkessel.rs       # Windkessel模型
└── tests/
    └── solver_tests.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-cfd"
version.workspace = true
edition.workspace = true

[dependencies]
xq-core = { workspace = true }
ndarray = { workspace = true }
nalgebra = "0.32"
```

### 6. xq-ai：AI推理

```
xq-ai/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── onnx_runtime.rs     # ONNX推理
│   ├── preprocessing.rs    # 数据预处理
│   ├── postprocessing.rs   # 结果后处理
│   └── models/             # 模型配置
│       └── nnu_net.rs
└── tests/
    └── inference_tests.rs
```

**Cargo.toml**：
```toml
[package]
name = "xq-ai"
version.workspace = true
edition.workspace = true

[dependencies]
xq-core = { workspace = true }
xq-memory = { workspace = true }
ndarray = { workspace = true }
ort = "2.0"  # ONNX Runtime
```

### 7. xq-gui：桌面应用

```
xq-gui/
├── Cargo.toml
├── src/
│   ├── main.rs             # 应用入口
│   ├── app.rs              # egui应用
│   ├── state.rs            # 应用状态
│   ├── widgets/            # 自定义控件
│   │   ├── mod.rs
│   │   ├── volume_viewer.rs
│   │   └── progress_dialog.rs
│   └── rendering/          # 3D渲染
│       ├── mod.rs
│       ├── volume_renderer.rs
│       └── shaders/
│           └── volume.wgsl
└── assets/
    ├── fonts/
    └── icons/
```

**Cargo.toml**：
```toml
[package]
name = "xq-gui"
version.workspace = true
edition.workspace = true

[[bin]]
name = "xq-gui"
path = "src/main.rs"

[dependencies]
xq-core = { workspace = true }
xq-dicom = { workspace = true }
xq-algorithms = { workspace = true }
xq-memory = { workspace = true }

egui = "0.27"
eframe = "0.27"
wgpu = "0.19"
tokio = { workspace = true }
```

**src/main.rs**：
```rust
use xq_gui::XQApp;

fn main() -> eframe::Result<()> {
    let native_options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default()
            .with_inner_size([1280.0, 720.0])
            .with_title("XQ Medical Imaging"),
        ..Default::default()
    };
    
    eframe::run_native(
        "XQ",
        native_options,
        Box::new(|cc| Ok(Box::new(XQApp::new(cc)))),
    )
}
```

## 依赖关系图

```
        xq-gui (应用层)
           │
    ┌──────┼──────┐
    │      │      │
xq-dicom xq-ai xq-cfd
    │      │      │
    └──────┼──────┘
           │
    xq-algorithms
           │
      xq-memory
           │
        xq-core (基础层)
```

**依赖规则**：
- **xq-core**：无内部依赖，只依赖外部基础库
- **xq-memory**：只依赖xq-core
- **xq-algorithms**：依赖xq-core + xq-memory
- **xq-dicom/ai/cfd**：依赖xq-core + xq-memory + xq-algorithms
- **xq-gui**：依赖所有内部crate

## 版本发布策略

### 语义化版本

```toml
# 初始开发阶段
xq-core = "0.1.0"

# 稳定API后
xq-core = "1.0.0"
xq-algorithms = "1.0.0"
```

### 发布流程

```bash
# 1. 更新所有crate版本
cargo workspaces version --all 0.2.0

# 2. 生成变更日志
git cliff > CHANGELOG.md

# 3. 发布到crates.io（按依赖顺序）
cargo publish -p xq-core
cargo publish -p xq-memory
cargo publish -p xq-algorithms
# ...
```

## 构建配置

### 根Cargo.toml优化

```toml
[profile.dev]
opt-level = 1  # 开发时轻量优化

[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = true

[profile.bench]
inherits = "release"

# 加速依赖编译
[profile.dev.package."*"]
opt-level = 2
```

## 测试策略

### 单元测试（各crate内）

```bash
cargo test -p xq-core
cargo test -p xq-algorithms
```

### 集成测试（根tests/）

```rust
// tests/end_to_end.rs
use xq_dicom::DicomReader;
use xq_algorithms::FrangiFilter;

#[tokio::test]
async fn test_full_pipeline() {
    let reader = DicomReader::new("tests/data/");
    let volume = reader.load_series().await.unwrap();
    
    let frangi = FrangiFilter::new();
    let result = frangi.apply(volume.view()).unwrap();
    
    assert!(result.len() > 0);
}
```

## 文档生成

```bash
# 生成所有crate文档
cargo doc --workspace --no-deps --open

# 生成单个crate文档
cargo doc -p xq-algorithms --open
```

**文档覆盖要求**：
- 所有pub类型必须有文档注释
- 示例代码必须可编译
- 关键算法需要数学公式说明
