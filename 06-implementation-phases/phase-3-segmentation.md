# Phase 3: 血管分割（2-3个月）

## 目标

实现Frangi vesselness滤波器（CPU + GPU版本），完成从DICOM到分割mask的完整pipeline。

## 依赖

- ✅ Phase 2完成（DICOM加载）
- ✅ 测试数据：CTA影像（主动脉弓）

## 核心任务

### Task 3.1: 高斯滤波（Week 13-14）

```rust
// xq-algorithms/src/gaussian.rs
pub struct GaussianFilter {
    sigma: f32,
}

impl GaussianFilter {
    pub fn apply(&self, volume: &ArrayView3<u16>) -> Result<Array3<f32>> {
        // 分离卷积：X → Y → Z
        // 使用rayon并行化
    }
}
```

**验收**：
- ✅ 512³体积，sigma=1.0 < 5秒
- ✅ 与scipy.ndimage.gaussian_filter对比误差 < 0.1%

### Task 3.2: Hessian矩阵（Week 15）

```rust
pub fn compute_hessian(volume: &Array3<f32>) -> Result<Vec<Array3<f32>>> {
    // 6个二阶导数：xx, yy, zz, xy, xz, yz
    // 中心差分或高斯导数
}
```

**验收**：
- ✅ 256³体积 < 3秒
- ✅ 数值精度验证

### Task 3.3: 特征值分解（Week 16）

```rust
pub fn compute_vesselness(
    hessian: &[Array3<f32>; 6],
    alpha: f32,
    beta: f32,
    c: f32,
) -> Array3<f32> {
    // nalgebra特征值求解
    // Frangi度量计算
}
```

**验收**：
- ✅ 与ITK Frangi输出Dice > 0.98
- ✅ 参数可调并实时预览

### Task 3.4: GPU加速（Week 17-20）

```rust
// xq-gpu/src/frangi.rs
pub struct FrangiGpu {
    context: Arc<GpuContext>,
    pipeline: ComputePipeline,
}

impl FrangiGpu {
    pub async fn compute(
        &self,
        volume: &Array3<f32>,
        params: FrangiParams,
    ) -> Result<Array3<f32>> {
        // wgpu compute shader执行
    }
}
```

**验收**：
- ✅ 512³体积 < 5秒（GTX 1080 Ti）
- ✅ CPU/GPU结果一致（误差 < 1%）
- ✅ 自动fallback到CPU（无GPU时）

## 交付物

- xq-algorithms crate（Frangi模块）
- xq-gpu crate（GPU加速框架）
- CPU版本性能达标
- GPU版本加速比 > 5×
- UI集成（参数调整+预览）

## 里程碑：M3 Segmentation Complete
