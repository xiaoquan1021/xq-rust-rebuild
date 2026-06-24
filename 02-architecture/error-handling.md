# 错误处理策略

## 设计原则

1. **类型安全**：所有错误都是强类型，编译时检查
2. **上下文丰富**：错误信息包含足够调试信息
3. **可恢复性**：区分可恢复错误和不可恢复错误
4. **用户友好**：向用户展示清晰的错误提示
5. **零panic**：除logic bug外，所有错误通过Result传播

## 错误类型层次

```
                        std::error::Error
                               ↑
                    ┌──────────┴──────────┐
                    |                     |
              XqCoreError           XqAlgorithmError
                    ↑                     ↑
        ┌───────────┼───────────┐        |
        |           |           |        |
  NodeIdError  ProjectError  SceneError  |
                                         |
                              ┌──────────┴──────────┐
                              |                     |
                         FrangiError          MeshError
```

## thiserror实现

### 1. 根错误类型（xq-core）

```rust
// xq-core/src/error.rs

use thiserror::Error;
use std::path::PathBuf;

/// XQ系统根错误
#[derive(Error, Debug)]
pub enum XqError {
    #[error("Core error: {0}")]
    Core(#[from] XqCoreError),
    
    #[error("DICOM error: {0}")]
    Dicom(#[from] XqDicomError),
    
    #[error("Algorithm error: {0}")]
    Algorithm(#[from] XqAlgorithmError),
    
    #[error("CFD error: {0}")]
    Cfd(#[from] XqCfdError),
    
    #[error("AI error: {0}")]
    Ai(#[from] XqAiError),
    
    #[error("GPU error: {0}")]
    Gpu(#[from] XqGpuError),
    
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Unknown error: {0}")]
    Unknown(String),
}

/// 核心系统错误
#[derive(Error, Debug)]
pub enum XqCoreError {
    #[error("Invalid node ID: {0}")]
    InvalidNodeId(u64),
    
    #[error("Node not found: {0}")]
    NodeNotFound(u64),
    
    #[error("Duplicate node ID: {0}")]
    DuplicateNodeId(u64),
    
    #[error("Invalid project file: {path}")]
    InvalidProjectFile { path: PathBuf },
    
    #[error("Project file not found: {path}")]
    ProjectFileNotFound { path: PathBuf },
    
    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
    
    #[error("Scene is empty")]
    EmptyScene,
    
    #[error("Data type mismatch: expected {expected}, got {actual}")]
    DataTypeMismatch { expected: String, actual: String },
}

/// Result类型别名
pub type Result<T> = std::result::Result<T, XqError>;
pub type CoreResult<T> = std::result::Result<T, XqCoreError>;
```

### 2. DICOM错误（xq-dicom）

```rust
// xq-dicom/src/error.rs

use thiserror::Error;
use std::path::PathBuf;

#[derive(Error, Debug)]
pub enum XqDicomError {
    #[error("Failed to read DICOM file: {path}")]
    ReadFailed {
        path: PathBuf,
        #[source]
        source: dicom::Error,
    },
    
    #[error("DICOM tag not found: {tag}")]
    TagNotFound { tag: String },
    
    #[error("Failed to parse DICOM tag '{tag}': {reason}")]
    TagParseFailed { tag: String, reason: String },
    
    #[error("Unsupported transfer syntax: {syntax}")]
    UnsupportedTransferSyntax { syntax: String },
    
    #[error("Invalid pixel data format: {reason}")]
    InvalidPixelData { reason: String },
    
    #[error("Series discovery failed in directory: {path}")]
    SeriesDiscoveryFailed {
        path: PathBuf,
        #[source]
        source: std::io::Error,
    },
    
    #[error("No series found in directory: {path}")]
    NoSeriesFound { path: PathBuf },
    
    #[error("Volume loading cancelled")]
    LoadingCancelled,
    
    #[error("Volume loading timeout after {timeout_sec}s")]
    LoadingTimeout { timeout_sec: u64 },
    
    #[error("Inconsistent slice dimensions: expected {expected:?}, got {actual:?}")]
    InconsistentDimensions {
        expected: (usize, usize),
        actual: (usize, usize),
    },
}

pub type Result<T> = std::result::Result<T, XqDicomError>;
```

### 3. 算法错误（xq-algorithms）

```rust
// xq-algorithms/src/error.rs

use thiserror::Error;
use ndarray::ShapeError;

#[derive(Error, Debug)]
pub enum XqAlgorithmError {
    #[error("Invalid volume dimensions: {0:?}")]
    InvalidDimensions((usize, usize, usize)),
    
    #[error("Volume too small: minimum size is {min:?}, got {actual:?}")]
    VolumeTooSmall {
        min: (usize, usize, usize),
        actual: (usize, usize, usize),
    },
    
    #[error("Array shape mismatch: {0}")]
    ShapeMismatch(#[from] ShapeError),
    
    #[error("Invalid parameter: {name} = {value}, valid range: [{min}, {max}]")]
    InvalidParameter {
        name: String,
        value: f64,
        min: f64,
        max: f64,
    },
    
    #[error("Frangi filter failed: {reason}")]
    FrangiFailed { reason: String },
    
    #[error("Distance transform failed: {reason}")]
    DistanceTransformFailed { reason: String },
    
    #[error("Skeletonization did not converge after {iterations} iterations")]
    SkeletonizationNotConverged { iterations: usize },
    
    #[error("Graph construction failed: {reason}")]
    GraphConstructionFailed { reason: String },
    
    #[error("No centerlines found in mask")]
    NoCenterlinesFound,
    
    #[error("Marching Cubes failed: {reason}")]
    MarchingCubesFailed { reason: String },
    
    #[error("Empty mesh generated")]
    EmptyMesh,
    
    #[error("Mesh simplification failed: {reason}")]
    SimplificationFailed { reason: String },
}

pub type Result<T> = std::result::Result<T, XqAlgorithmError>;
```

### 4. CFD错误（xq-cfd）

```rust
// xq-cfd/src/error.rs

use thiserror::Error;

#[derive(Error, Debug)]
pub enum XqCfdError {
    #[error("Invalid arterial network: {reason}")]
    InvalidNetwork { reason: String },
    
    #[error("No vessels in network")]
    EmptyNetwork,
    
    #[error("Numerical instability detected at time {time}s: {reason}")]
    NumericalInstability { time: f32, reason: String },
    
    #[error("CFL condition violated: CFL = {cfl}, max allowed = {max_cfl}")]
    CflViolation { cfl: f32, max_cfl: f32 },
    
    #[error("Solver diverged after {iterations} iterations")]
    SolverDiverged { iterations: usize },
    
    #[error("Invalid boundary condition: {reason}")]
    InvalidBoundaryCondition { reason: String },
    
    #[error("Missing inlet flow waveform")]
    MissingInletWaveform,
    
    #[error("Time step too small: {dt}s (minimum {min_dt}s)")]
    TimeStepTooSmall { dt: f32, min_dt: f32 },
}

pub type Result<T> = std::result::Result<T, XqCfdError>;
```

### 5. AI错误（xq-ai）

```rust
// xq-ai/src/error.rs

use thiserror::Error;
use std::path::PathBuf;

#[derive(Error, Debug)]
pub enum XqAiError {
    #[error("Model file not found: {path}")]
    ModelNotFound { path: PathBuf },
    
    #[error("Failed to load ONNX model: {path}")]
    ModelLoadFailed {
        path: PathBuf,
        #[source]
        source: ort::Error,
    },
    
    #[error("Model not loaded: {name}")]
    ModelNotLoaded { name: String },
    
    #[error("Invalid input shape: expected {expected:?}, got {actual:?}")]
    InvalidInputShape {
        expected: Vec<usize>,
        actual: Vec<usize>,
    },
    
    #[error("Inference failed: {reason}")]
    InferenceFailed { reason: String },
    
    #[error("Preprocessing failed: {reason}")]
    PreprocessingFailed { reason: String },
    
    #[error("Postprocessing failed: {reason}")]
    PostprocessingFailed { reason: String },
    
    #[error("Inference timeout after {timeout_sec}s")]
    InferenceTimeout { timeout_sec: u64 },
}

pub type Result<T> = std::result::Result<T, XqAiError>;
```

### 6. GPU错误（xq-gpu）

```rust
// xq-gpu/src/error.rs

use thiserror::Error;

#[derive(Error, Debug)]
pub enum XqGpuError {
    #[error("No GPU adapter found")]
    NoAdapter,
    
    #[error("Failed to request device: {0}")]
    DeviceRequestFailed(String),
    
    #[error("Shader compilation failed: {0}")]
    ShaderCompilationFailed(String),
    
    #[error("Buffer creation failed: {0}")]
    BufferCreationFailed(String),
    
    #[error("Texture creation failed: {0}")]
    TextureCreationFailed(String),
    
    #[error("Buffer map failed: {0}")]
    BufferMapFailed(String),
    
    #[error("Compute dispatch failed: {0}")]
    ComputeDispatchFailed(String),
    
    #[error("GPU out of memory: requested {requested_mb}MB, available {available_mb}MB")]
    OutOfMemory {
        requested_mb: usize,
        available_mb: usize,
    },
}

pub type Result<T> = std::result::Result<T, XqGpuError>;
```

## 错误传播模式

### 1. 基础传播（?操作符）

```rust
pub fn load_and_segment(path: &Path) -> Result<Array3<bool>> {
    // DICOM加载错误自动转换为XqError
    let volume = load_dicom(path)?;
    
    // 算法错误自动转换为XqError
    let mask = segment_vessels(&volume)?;
    
    Ok(mask)
}
```

### 2. 上下文增强

```rust
use anyhow::Context;

pub fn load_project(path: &Path) -> Result<XQProject> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("Failed to read project file: {}", path.display()))?;
    
    let project: XQProject = serde_json::from_str(&content)
        .with_context(|| format!("Failed to parse project JSON"))?;
    
    Ok(project)
}
```

### 3. 错误映射

```rust
pub fn compute_frangi(volume: &VolumeData, sigma: f32) -> Result<Array3<f32>> {
    // 参数验证
    if sigma <= 0.0 || sigma > 10.0 {
        return Err(XqAlgorithmError::InvalidParameter {
            name: "sigma".to_string(),
            value: sigma as f64,
            min: 0.0,
            max: 10.0,
        }.into());
    }
    
    // 调用底层实现
    let result = frangi_impl(volume, sigma)
        .map_err(|e| XqAlgorithmError::FrangiFailed {
            reason: e.to_string(),
        })?;
    
    Ok(result)
}
```

## 用户界面错误显示

### 1. egui错误对话框

```rust
// xq-gui/src/error_dialog.rs

use egui::{Context, Window, Color32};

pub struct ErrorDialog {
    error: Option<XqError>,
    show: bool,
}

impl ErrorDialog {
    pub fn show_error(&mut self, error: XqError) {
        self.error = Some(error);
        self.show = true;
    }
    
    pub fn ui(&mut self, ctx: &Context) {
        if !self.show {
            return;
        }
        
        Window::new("Error")
            .collapsible(false)
            .resizable(false)
            .show(ctx, |ui| {
                if let Some(ref error) = self.error {
                    // 用户友好的错误消息
                    ui.colored_label(Color32::RED, self.format_user_message(error));
                    
                    ui.separator();
                    
                    // 技术细节（可折叠）
                    ui.collapsing("Technical Details", |ui| {
                        ui.monospace(format!("{:?}", error));
                        
                        // 错误链
                        if let Some(source) = error.source() {
                            ui.separator();
                            ui.label("Caused by:");
                            ui.monospace(format!("{}", source));
                        }
                    });
                    
                    ui.separator();
                    
                    if ui.button("OK").clicked() {
                        self.show = false;
                        self.error = None;
                    }
                }
            });
    }
    
    fn format_user_message(&self, error: &XqError) -> String {
        match error {
            XqError::Dicom(XqDicomError::ReadFailed { path, .. }) => {
                format!("无法读取DICOM文件：{}\n请检查文件是否损坏或格式不支持。", path.display())
            }
            XqError::Algorithm(XqAlgorithmError::InvalidParameter { name, value, min, max }) => {
                format!("参数 {} 的值 {:.2} 不在有效范围 [{:.2}, {:.2}] 内。", name, value, min, max)
            }
            XqError::Cfd(XqCfdError::NumericalInstability { time, reason }) => {
                format!("血流模拟在 {:.2}s 时数值不稳定：{}\n建议减小时间步长或检查边界条件。", time, reason)
            }
            XqError::Gpu(XqGpuError::NoAdapter) => {
                "未检测到GPU。\n某些功能将使用CPU运行，速度可能较慢。".to_string()
            }
            _ => error.to_string(),
        }
    }
}
```

### 2. 非阻塞通知

```rust
// xq-gui/src/notification.rs

pub struct NotificationSystem {
    notifications: Vec<Notification>,
}

pub struct Notification {
    level: NotificationLevel,
    message: String,
    timestamp: std::time::Instant,
}

pub enum NotificationLevel {
    Info,
    Warning,
    Error,
}

impl NotificationSystem {
    pub fn push_error(&mut self, error: &XqError) {
        self.notifications.push(Notification {
            level: NotificationLevel::Error,
            message: error.to_string(),
            timestamp: std::time::Instant::now(),
        });
    }
    
    pub fn ui(&mut self, ctx: &egui::Context) {
        let window_height = ctx.screen_rect().height();
        
        egui::Area::new("notifications")
            .anchor(egui::Align2::RIGHT_BOTTOM, egui::vec2(-10.0, -10.0))
            .show(ctx, |ui| {
                self.notifications.retain_mut(|notif| {
                    let age = notif.timestamp.elapsed().as_secs_f32();
                    
                    // 5秒后自动消失
                    if age > 5.0 {
                        return false;
                    }
                    
                    let color = match notif.level {
                        NotificationLevel::Info => Color32::from_rgb(100, 150, 255),
                        NotificationLevel::Warning => Color32::from_rgb(255, 180, 50),
                        NotificationLevel::Error => Color32::from_rgb(255, 80, 80),
                    };
                    
                    egui::Frame::popup(ui.style())
                        .fill(color.linear_multiply(0.2))
                        .show(ui, |ui| {
                            ui.set_max_width(300.0);
                            ui.colored_label(color, &notif.message);
                        });
                    
                    true
                });
            });
    }
}
```

## 日志集成

```rust
// xq-core/src/logging.rs

use tracing::{error, warn, info, debug};

pub fn init_logging() {
    tracing_subscriber::fmt()
        .with_max_level(tracing::Level::DEBUG)
        .with_target(false)
        .with_thread_ids(true)
        .with_file(true)
        .with_line_number(true)
        .init();
}

// 使用示例
pub fn load_dicom(path: &Path) -> Result<VolumeData> {
    info!("Loading DICOM from: {}", path.display());
    
    match DicomReader::new(path).read_file() {
        Ok(file) => {
            debug!("Successfully read DICOM file");
            Ok(file)
        }
        Err(e) => {
            error!("Failed to read DICOM: {}", e);
            Err(e)
        }
    }
}
```

## 测试策略

### 1. 错误场景测试

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_invalid_node_id() {
        let scene = XQScene::new();
        let result = scene.get_node(NodeId::new(999));
        
        assert!(matches!(
            result,
            Err(XqCoreError::NodeNotFound(999))
        ));
    }
    
    #[test]
    fn test_invalid_parameter() {
        let result = compute_frangi(&volume, -1.0);
        
        assert!(matches!(
            result,
            Err(XqError::Algorithm(XqAlgorithmError::InvalidParameter { .. }))
        ));
    }
    
    #[test]
    fn test_error_message_format() {
        let error = XqCoreError::NodeNotFound(42);
        assert_eq!(error.to_string(), "Node not found: 42");
    }
}
```

### 2. 错误传播测试

```rust
#[test]
fn test_error_chain() {
    let result = load_and_segment(Path::new("nonexistent.dcm"));
    
    // 验证错误类型
    assert!(result.is_err());
    
    // 验证错误源
    let error = result.unwrap_err();
    assert!(matches!(error, XqError::Dicom(_)));
    
    // 验证错误链
    assert!(error.source().is_some());
}
```

## 最佳实践

1. **早期验证**：在函数入口验证参数，避免深层错误
2. **语义化错误**：错误信息清晰描述问题和上下文
3. **避免字符串错误**：使用枚举类型，方便模式匹配
4. **保留错误源**：使用#[source]或#[from]保留错误链
5. **用户友好**：向用户展示可操作的建议，不是技术栈追踪
6. **日志记录**：所有错误都记录到日志，包含时间戳和上下文
7. **可恢复性**：区分Fatal错误（panic）和可恢复错误（Result）
8. **测试覆盖**：所有错误路径都有单元测试
