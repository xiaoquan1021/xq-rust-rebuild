# 性能基准测试套件

## Criterion概述

**Criterion** 是Rust事实标准的基准测试框架：
- 统计分析（中位数、标准差、离群值检测）
- 自动迭代次数调整
- 与上次运行对比
- HTML报告生成
- 支持参数化测试

## 测试策略

### 1. 测试金字塔

```
               ┌─────────────┐
               │ E2E Pipeline │  少量（5个）
               │   基准测试    │  完整流程
               └─────────────┘
                      ▲
              ┌───────────────┐
              │  模块级基准测试  │  中量（20个）
              │  (算法性能)     │  核心算法
              └───────────────┘
                      ▲
          ┌───────────────────────┐
          │    微观基准测试         │  大量（50+）
          │  (单函数/操作)          │  热点路径
          └───────────────────────┘
```

### 2. 测试维度

| 维度 | 测试内容 |
|------|---------|
| **吞吐量** | 每秒处理多少体素/切片 |
| **延迟** | 单次操作耗时 |
| **内存** | 峰值内存占用 |
| **扩展性** | 数据规模增长时性能变化 |
| **并发** | 多线程加速比 |

## 项目结构

```
xq-benchmarks/
├── Cargo.toml
├── benches/
│   ├── dicom_loading.rs
│   ├── vessel_segmentation.rs
│   ├── centerline_extraction.rs
│   ├── mesh_generation.rs
│   ├── blood_flow_simulation.rs
│   ├── ai_inference.rs
│   └── end_to_end.rs
├── fixtures/
│   ├── sample_512x512x100.dcm.gz
│   └── sample_mask_256x256x256.bin
└── README.md
```

## Cargo配置

```toml
# xq-benchmarks/Cargo.toml

[package]
name = "xq-benchmarks"
version = "0.1.0"
edition = "2021"

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
xq-core = { path = "../xq-core" }
xq-memory = { path = "../xq-memory" }
xq-dicom = { path = "../xq-dicom" }
xq-algorithms = { path = "../xq-algorithms" }
xq-cfd = { path = "../xq-cfd" }
xq-ai = { path = "../xq-ai" }
ndarray = "0.15"
tokio = { version = "1.0", features = ["rt-multi-thread"] }

[[bench]]
name = "dicom_loading"
harness = false

[[bench]]
name = "vessel_segmentation"
harness = false

[[bench]]
name = "centerline_extraction"
harness = false

[[bench]]
name = "mesh_generation"
harness = false

[[bench]]
name = "blood_flow_simulation"
harness = false

[[bench]]
name = "ai_inference"
harness = false

[[bench]]
name = "end_to_end"
harness = false
```

## 基准测试实现

### 1. DICOM加载

```rust
// benches/dicom_loading.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};
use xq_dicom::{DicomReader, SeriesDiscovery, VolumeLoader};
use std::path::Path;

fn bench_single_slice(c: &mut Criterion) {
    let path = Path::new("fixtures/sample_512x512.dcm");
    
    c.bench_function("dicom_read_single_slice", |b| {
        b.iter(|| {
            let reader = DicomReader::new(path);
            let file = reader.read_file().unwrap();
            black_box(file);
        });
    });
}

fn bench_pixel_decode(c: &mut Criterion) {
    let path = Path::new("fixtures/sample_512x512.dcm");
    let reader = DicomReader::new(path);
    let file = reader.read_file().unwrap();
    
    c.bench_function("dicom_pixel_decode", |b| {
        b.iter(|| {
            let pixels = file.decode_pixel_data().unwrap();
            black_box(pixels);
        });
    });
}

fn bench_series_loading(c: &mut Criterion) {
    let mut group = c.benchmark_group("dicom_series_loading");
    
    for slice_count in [10, 50, 100, 200].iter() {
        group.bench_with_input(
            BenchmarkId::from_parameter(slice_count),
            slice_count,
            |b, &count| {
                let rt = tokio::runtime::Runtime::new().unwrap();
                
                b.to_async(&rt).iter(|| async {
                    let discovery = SeriesDiscovery::new("fixtures/series");
                    let series = discovery.discover_series().await.unwrap();
                    
                    // 模拟加载前N个切片
                    let (tx, _rx) = tokio::sync::mpsc::channel(32);
                    let loader = VolumeLoader::new(series[0].clone());
                    let volume = loader.load_volume(tx).await.unwrap();
                    
                    black_box(volume);
                });
            },
        );
    }
    
    group.finish();
}

criterion_group!(benches, bench_single_slice, bench_pixel_decode, bench_series_loading);
criterion_main!(benches);
```

### 2. 血管分割

```rust
// benches/vessel_segmentation.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};
use xq_algorithms::{FrangiFilter, VesselSegmentation};
use xq_memory::VolumeData;
use ndarray::Array3;

fn create_test_volume(size: usize) -> VolumeData {
    let data = Array3::from_elem((size, size, size), 1000u16);
    VolumeData::new(data, [1.0, 1.0, 1.0], [0.0, 0.0, 0.0])
}

fn bench_frangi_filter(c: &mut Criterion) {
    let mut group = c.benchmark_group("frangi_filter");
    
    for size in [64, 128, 256, 512].iter() {
        let volume = create_test_volume(*size);
        
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            size,
            |b, _| {
                let frangi = FrangiFilter::new(
                    vec![1.0, 2.0],  // sigmas
                    0.5,  // alpha
                    0.5,  // beta
                    500.0,  // c
                );
                
                b.iter(|| {
                    let result = frangi.compute(&volume).unwrap();
                    black_box(result);
                });
            },
        );
    }
    
    group.finish();
}

fn bench_gaussian_filtering(c: &mut Criterion) {
    let volume = create_test_volume(256);
    
    c.bench_function("gaussian_3d_sigma1", |b| {
        let filter = xq_algorithms::GaussianFilter::new(1.0);
        
        b.iter(|| {
            let result = filter.apply(&volume.view()).unwrap();
            black_box(result);
        });
    });
}

fn bench_hessian_computation(c: &mut Criterion) {
    let volume = create_test_volume(128);
    
    c.bench_function("hessian_matrix_128", |b| {
        b.iter(|| {
            let hessian = xq_algorithms::compute_hessian(&volume.view()).unwrap();
            black_box(hessian);
        });
    });
}

fn bench_threshold_segmentation(c: &mut Criterion) {
    let volume = create_test_volume(512);
    let vesselness = Array3::from_elem((512, 512, 512), 0.5f32);
    
    c.bench_function("threshold_512", |b| {
        b.iter(|| {
            let mask = vesselness.mapv(|v| v > 0.3);
            black_box(mask);
        });
    });
}

criterion_group!(
    benches,
    bench_frangi_filter,
    bench_gaussian_filtering,
    bench_hessian_computation,
    bench_threshold_segmentation
);
criterion_main!(benches);
```

### 3. 中心线提取

```rust
// benches/centerline_extraction.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion};
use xq_algorithms::{DistanceTransform, Skeletonizer, CenterlineExtractor};
use ndarray::Array3;

fn create_test_mask(size: usize) -> Array3<bool> {
    let mut mask = Array3::from_elem((size, size, size), false);
    
    // 创建简单管状结构
    for z in 10..size-10 {
        for y in size/2-5..size/2+5 {
            for x in size/2-5..size/2+5 {
                mask[[x, y, z]] = true;
            }
        }
    }
    
    mask
}

fn bench_distance_transform(c: &mut Criterion) {
    let mut group = c.benchmark_group("distance_transform");
    
    for size in [64, 128, 256].iter() {
        let mask = create_test_mask(*size);
        
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            size,
            |b, _| {
                b.iter(|| {
                    let dist = DistanceTransform::compute(&mask);
                    black_box(dist);
                });
            },
        );
    }
    
    group.finish();
}

fn bench_skeletonization(c: &mut Criterion) {
    let mask = create_test_mask(128);
    
    c.bench_function("skeletonize_128", |b| {
        b.iter(|| {
            let skeleton = Skeletonizer::skeletonize(&mask);
            black_box(skeleton);
        });
    });
}

fn bench_graph_construction(c: &mut Criterion) {
    let mask = create_test_mask(128);
    let skeleton = Skeletonizer::skeletonize(&mask);
    
    c.bench_function("graph_build_128", |b| {
        b.iter(|| {
            let graph = xq_algorithms::GraphBuilder::build_from_skeleton(&skeleton);
            black_box(graph);
        });
    });
}

fn bench_centerline_extraction(c: &mut Criterion) {
    let mask = create_test_mask(256);
    
    c.bench_function("centerline_extract_256", |b| {
        let extractor = CenterlineExtractor::new([1.0, 1.0, 1.0]);
        
        b.iter(|| {
            let centerlines = extractor.extract(&mask).unwrap();
            black_box(centerlines);
        });
    });
}

criterion_group!(
    benches,
    bench_distance_transform,
    bench_skeletonization,
    bench_graph_construction,
    bench_centerline_extraction
);
criterion_main!(benches);
```

### 4. 网格生成

```rust
// benches/mesh_generation.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion, Throughput};
use xq_algorithms::{MarchingCubes, MeshSimplifier, LaplacianSmoother};
use ndarray::Array3;

fn create_test_volume(size: usize) -> Array3<f32> {
    let mut volume = Array3::zeros((size, size, size));
    
    // 创建球体
    let center = size as f32 / 2.0;
    let radius = size as f32 / 4.0;
    
    for z in 0..size {
        for y in 0..size {
            for x in 0..size {
                let dx = x as f32 - center;
                let dy = y as f32 - center;
                let dz = z as f32 - center;
                let dist = (dx*dx + dy*dy + dz*dz).sqrt();
                
                volume[[x, y, z]] = radius - dist;
            }
        }
    }
    
    volume
}

fn bench_marching_cubes(c: &mut Criterion) {
    let mut group = c.benchmark_group("marching_cubes");
    
    for size in [64, 128, 256].iter() {
        let volume = create_test_volume(*size);
        
        group.throughput(Throughput::Elements((size * size * size) as u64));
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            size,
            |b, _| {
                let mc = MarchingCubes::new(0.0, [1.0, 1.0, 1.0]);
                
                b.iter(|| {
                    let mesh = mc.generate_mesh(&volume);
                    black_box(mesh);
                });
            },
        );
    }
    
    group.finish();
}

fn bench_marching_cubes_parallel(c: &mut Criterion) {
    let volume = create_test_volume(256);
    let mc = MarchingCubes::new(0.0, [1.0, 1.0, 1.0]);
    
    c.bench_function("marching_cubes_parallel_256", |b| {
        b.iter(|| {
            let mesh = mc.generate_mesh_parallel(&volume);
            black_box(mesh);
        });
    });
}

fn bench_mesh_simplification(c: &mut Criterion) {
    let volume = create_test_volume(128);
    let mc = MarchingCubes::new(0.0, [1.0, 1.0, 1.0]);
    let mesh = mc.generate_mesh(&volume);
    
    c.bench_function("mesh_simplify_50percent", |b| {
        let simplifier = MeshSimplifier::new(0.5);
        
        b.iter(|| {
            let simplified = simplifier.simplify(&mesh);
            black_box(simplified);
        });
    });
}

fn bench_laplacian_smoothing(c: &mut Criterion) {
    let volume = create_test_volume(128);
    let mc = MarchingCubes::new(0.0, [1.0, 1.0, 1.0]);
    let mesh = mc.generate_mesh(&volume);
    
    c.bench_function("laplacian_smooth_5iter", |b| {
        let smoother = LaplacianSmoother::new(5, 0.5);
        
        b.iter(|| {
            let smoothed = smoother.smooth(&mesh);
            black_box(smoothed);
        });
    });
}

criterion_group!(
    benches,
    bench_marching_cubes,
    bench_marching_cubes_parallel,
    bench_mesh_simplification,
    bench_laplacian_smoothing
);
criterion_main!(benches);
```

### 5. 血流模拟

```rust
// benches/blood_flow_simulation.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion};
use xq_cfd::{OneDSolver, ArterialNetwork};
use xq_algorithms::Centerline;

fn create_test_network() -> ArterialNetwork {
    // 创建简单3血管网络
    let centerlines = vec![
        Centerline {
            points: vec![[0.0, 0.0, 0.0]; 100],
            radii: vec![5.0; 100],
            length: 100.0,
        },
        Centerline {
            points: vec![[0.0, 0.0, 0.0]; 50],
            radii: vec![3.0; 50],
            length: 50.0,
        },
        Centerline {
            points: vec![[0.0, 0.0, 0.0]; 50],
            radii: vec![3.0; 50],
            length: 50.0,
        },
    ];
    
    ArterialNetwork::from_centerlines(centerlines).unwrap()
}

fn bench_1d_solver(c: &mut Criterion) {
    let network = create_test_network();
    
    c.bench_function("1d_solver_3vessels_1s", |b| {
        b.iter(|| {
            let mut solver = OneDSolver::new(network.clone());
            let result = solver.solve(1.0).unwrap();
            black_box(result);
        });
    });
}

fn bench_1d_solver_cardiac_cycle(c: &mut Criterion) {
    let network = create_test_network();
    
    c.bench_function("1d_solver_cardiac_cycle_3s", |b| {
        b.iter(|| {
            let mut solver = OneDSolver::new(network.clone());
            let result = solver.solve(3.0).unwrap();
            black_box(result);
        });
    });
}

criterion_group!(benches, bench_1d_solver, bench_1d_solver_cardiac_cycle);
criterion_main!(benches);
```

### 6. AI推理

```rust
// benches/ai_inference.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion};
use xq_ai::NnUNetInference;
use xq_memory::VolumeData;
use ndarray::Array3;
use std::path::Path;

fn create_test_volume() -> VolumeData {
    let data = Array3::from_elem((256, 256, 256), 1000u16);
    VolumeData::new(data, [1.0, 1.0, 1.0], [0.0, 0.0, 0.0])
}

fn bench_nnunet_inference(c: &mut Criterion) {
    let model_path = Path::new("fixtures/nnunet_model.onnx");
    let model = NnUNetInference::new(model_path).unwrap();
    let volume = create_test_volume();
    
    c.bench_function("nnunet_inference_256", |b| {
        b.iter(|| {
            let rt = tokio::runtime::Runtime::new().unwrap();
            rt.block_on(async {
                let mask = model.segment(&volume).await.unwrap();
                black_box(mask);
            });
        });
    });
}

fn bench_preprocessing(c: &mut Criterion) {
    let model_path = Path::new("fixtures/nnunet_model.onnx");
    let model = NnUNetInference::new(model_path).unwrap();
    let volume = create_test_volume();
    
    c.bench_function("nnunet_preprocess", |b| {
        b.iter(|| {
            let preprocessed = model.preprocess(&volume).unwrap();
            black_box(preprocessed);
        });
    });
}

criterion_group!(benches, bench_nnunet_inference, bench_preprocessing);
criterion_main!(benches);
```

### 7. 端到端Pipeline

```rust
// benches/end_to_end.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion};
use xq_dicom::SeriesDiscovery;
use xq_algorithms::{VesselSegmentation, CenterlineExtractor, MarchingCubes};
use xq_cfd::OneDSolver;

fn bench_full_pipeline(c: &mut Criterion) {
    c.bench_function("full_pipeline_dicom_to_cfd", |b| {
        b.iter(|| {
            let rt = tokio::runtime::Runtime::new().unwrap();
            
            rt.block_on(async {
                // 1. DICOM加载
                let discovery = SeriesDiscovery::new("fixtures/series");
                let series = discovery.discover_series().await.unwrap();
                let (tx, _rx) = tokio::sync::mpsc::channel(32);
                let loader = xq_dicom::VolumeLoader::new(series[0].clone());
                let volume = loader.load_volume(tx).await.unwrap();
                
                // 2. 血管分割
                let segmentation = VesselSegmentation::new();
                let mask = segmentation.segment(&volume).unwrap();
                
                // 3. 中心线提取
                let extractor = CenterlineExtractor::new([1.0, 1.0, 1.0]);
                let centerlines = extractor.extract(&mask).unwrap();
                
                // 4. 网络构建 + CFD
                let network = xq_cfd::ArterialNetwork::from_centerlines(centerlines).unwrap();
                let mut solver = OneDSolver::new(network);
                let flow_field = solver.solve(1.0).unwrap();
                
                black_box(flow_field);
            });
        });
    });
}

criterion_group! {
    name = benches;
    config = Criterion::default().sample_size(10);  // E2E很慢，减少样本
    targets = bench_full_pipeline
}
criterion_main!(benches);
```

## 运行基准测试

```bash
# 运行所有基准测试
cargo bench

# 运行特定测试
cargo bench --bench vessel_segmentation

# 保存基线
cargo bench -- --save-baseline master

# 对比基线
cargo bench -- --baseline master

# 生成HTML报告
cargo bench
# 报告位置：target/criterion/report/index.html
```

## CI集成

```yaml
# .github/workflows/benchmark.yml

name: Benchmark

on:
  push:
    branches: [main]
  pull_request:

jobs:
  benchmark:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Rust
        uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
      
      - name: Run benchmarks
        run: cargo bench --workspace
      
      - name: Upload results
        uses: actions/upload-artifact@v3
        with:
          name: benchmark-results
          path: target/criterion/
      
      - name: Compare with baseline
        if: github.event_name == 'pull_request'
        run: |
          git fetch origin main
          git checkout main
          cargo bench -- --save-baseline main
          git checkout -
          cargo bench -- --baseline main
```

## 性能回归检测

```rust
// tests/performance_regression.rs

#[test]
fn test_no_regression() {
    // 读取最新基准测试结果
    let current = read_benchmark_results("target/criterion/frangi_filter_256/base/estimates.json");
    let baseline = read_benchmark_results("target/criterion/frangi_filter_256/main/estimates.json");
    
    // 允许5%的性能退化
    assert!(
        current.mean < baseline.mean * 1.05,
        "Performance regression detected: {:.2}s > {:.2}s",
        current.mean,
        baseline.mean * 1.05
    );
}
```

## 最佳实践

1. **隔离环境**：关闭其他程序，固定CPU频率
2. **多次运行**：Criterion自动处理，默认100次
3. **热身**：Criterion自动热身
4. **固定数据**：使用相同测试数据，避免随机性
5. **保存基线**：每次发布前保存master基线
6. **持续监控**：CI中定期运行，检测退化
