# Phase 2: DICOM读取（1.5个月）

## 目标

实现DICOM文件解析、Series组织、体数据异步加载，为后续算法提供数据源。

## 依赖

- ✅ Phase 1完成（xq-core + xq-memory基础）
- ✅ 测试DICOM数据准备好（TCIA或合成数据）

## 核心任务

### Task 2.1: dicom-rs集成（Week 5）

```rust
// xq-dicom/src/reader.rs
use dicom::object::open_file;

pub struct DicomReader {
    file_path: PathBuf,
}

impl DicomReader {
    pub fn read_file(&self) -> Result<DicomFile> {
        let obj = open_file(&self.file_path)?;
        Ok(DicomFile { object: obj })
    }
}
```

**验收**：
- ✅ 读取单个DICOM文件元信息
- ✅ 解码像素数据（8/16-bit）
- ✅ 支持Explicit/Implicit VR

### Task 2.2: Series发现（Week 6）

```rust
// xq-dicom/src/series.rs
pub struct SeriesDiscovery {
    root_dir: PathBuf,
}

impl SeriesDiscovery {
    pub async fn discover_series(&self) -> Result<Vec<DicomSeries>> {
        // 递归扫描.dcm文件
        // 按SeriesInstanceUID分组
        // 按InstanceNumber排序
    }
}
```

**验收**：
- ✅ 扫描目录识别所有Series
- ✅ 正确排序切片
- ✅ 异步执行不阻塞主线程

### Task 2.3: 异步体数据加载（Week 7-8）

```rust
// xq-dicom/src/loader.rs
pub struct VolumeLoader {
    series: DicomSeries,
}

pub enum LoadProgress {
    Started { total_slices: usize },
    SliceLoaded { current: usize, total: usize },
    Completed { volume: VolumeData },
    Error { message: String },
}

impl VolumeLoader {
    pub async fn load_volume(
        self,
        progress_tx: mpsc::Sender<LoadProgress>,
    ) -> Result<VolumeData> {
        // 并行加载4个切片
        // 组装为Array3<u16>
        // 提取spacing/origin
        // 创建VolumeData
    }
}
```

**验收**：
- ✅ 512×512×100切片 < 3秒加载
- ✅ 进度实时更新（每10切片报告）
- ✅ 可取消操作
- ✅ 内存峰值 < 数据×1.2

## 交付物

- xq-dicom crate完整实现
- 单元测试覆盖率 > 75%
- 集成测试（真实DICOM数据）
- 性能基准测试

## 里程碑：M2 DICOM Complete
