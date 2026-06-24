# Phase 1: Rust核心框架（1个月）

## 目标

建立Rust项目基础架构，迁移C++原型设计（NodeId/XQDataNode/XQScene/XQProject），验证内存管理策略。

## 前置条件

- ✅ Rust工具链安装（rustc 1.75+, cargo）
- ✅ 开发环境配置（IDE + rust-analyzer）
- ✅ Git仓库初始化
- ✅ 阅读完成ADR-0002和架构文档

## 工作分解（WBS）

### Week 1: 项目初始化

**Task 1.1: Cargo workspace设置**
- 创建workspace根目录
- 配置Cargo.toml（workspace成员）
- 设置共享依赖版本
- 配置编译优化profile

```toml
# Cargo.toml
[workspace]
members = [
    "xq-core",
    "xq-memory",
    "xq-dicom",
    "xq-algorithms",
    "xq-cfd",
    "xq-ai",
    "xq-gpu",
    "xq-gui",
]
resolver = "2"

[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
thiserror = "1.0"
anyhow = "1.0"
ndarray = "0.15"
tokio = { version = "1.0", features = ["full"] }

[profile.release]
opt-level = 3
lto = true
codegen-units = 1
```

**Task 1.2: CI/CD配置**
- GitHub Actions workflow
- Cargo fmt检查
- Clippy lint检查
- 单元测试运行
- 文档生成

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
      - run: cargo test --workspace
      - run: cargo clippy --workspace -- -D warnings
      - run: cargo fmt --check
```

**Task 1.3: 开发工具配置**
- rustfmt.toml
- clippy.toml
- .editorconfig
- VSCode settings.json

**交付物**：
- ✅ Workspace编译通过
- ✅ CI pipeline运行成功
- ✅ 开发工具正常工作

---

### Week 2: 核心数据结构迁移

**Task 2.1: NodeId实现**

从C++迁移到Rust：

```rust
// xq-core/src/node_id.rs

use std::sync::atomic::{AtomicU64, Ordering};
use serde::{Serialize, Deserialize};

/// 全局唯一节点ID
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct NodeId(u64);

impl NodeId {
    /// 创建指定值的NodeId（用于反序列化）
    pub fn new(value: u64) -> Self {
        Self(value)
    }
    
    /// 生成新的唯一ID
    pub fn generate() -> Self {
        static NEXT_ID: AtomicU64 = AtomicU64::new(1);
        Self(NEXT_ID.fetch_add(1, Ordering::Relaxed))
    }
    
    /// 获取原始值
    pub fn value(&self) -> u64 {
        self.0
    }
    
    /// 无效ID常量
    pub const INVALID: Self = Self(0);
    
    /// 检查是否有效
    pub fn is_valid(&self) -> bool {
        self.0 != 0
    }
}

impl Default for NodeId {
    fn default() -> Self {
        Self::INVALID
    }
}

impl std::fmt::Display for NodeId {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "NodeId({})", self.0)
    }
}
```

**Task 2.2: XQDataNode实现**

```rust
// xq-core/src/data_node.rs

use crate::{NodeId, DomainType};
use serde::{Serialize, Deserialize};

/// 数据节点：身份+领域类型+显示名
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct XQDataNode {
    id: NodeId,
    domain_type: DomainType,
    display_name: String,
}

impl XQDataNode {
    pub fn new(domain_type: DomainType, display_name: String) -> Self {
        Self {
            id: NodeId::generate(),
            domain_type,
            display_name,
        }
    }
    
    pub fn with_id(id: NodeId, domain_type: DomainType, display_name: String) -> Self {
        Self {
            id,
            domain_type,
            display_name,
        }
    }
    
    pub fn id(&self) -> NodeId {
        self.id
    }
    
    pub fn domain_type(&self) -> DomainType {
        self.domain_type
    }
    
    pub fn display_name(&self) -> &str {
        &self.display_name
    }
    
    pub fn set_display_name(&mut self, name: String) {
        self.display_name = name;
    }
}

/// 领域类型枚举
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum DomainType {
    DicomVolume,
    SegmentationMask,
    Centerline,
    TriangleMesh,
    FlowField,
}
```

**Task 2.3: 单元测试迁移**

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn node_id_generate_unique() {
        let id1 = NodeId::generate();
        let id2 = NodeId::generate();
        assert_ne!(id1, id2);
    }
    
    #[test]
    fn node_id_invalid() {
        let invalid = NodeId::INVALID;
        assert!(!invalid.is_valid());
    }
    
    #[test]
    fn data_node_creation() {
        let node = XQDataNode::new(
            DomainType::DicomVolume,
            "Test Volume".to_string(),
        );
        
        assert!(node.id().is_valid());
        assert_eq!(node.domain_type(), DomainType::DicomVolume);
        assert_eq!(node.display_name(), "Test Volume");
    }
}
```

**交付物**：
- ✅ NodeId所有测试通过
- ✅ XQDataNode所有测试通过
- ✅ 序列化/反序列化验证

---

### Week 3: Scene与Project实现

**Task 3.1: XQScene实现**

```rust
// xq-core/src/scene.rs

use crate::{NodeId, XQDataNode, CoreResult, XqCoreError};
use std::collections::HashMap;
use serde::{Serialize, Deserialize};

/// 场景：管理所有数据节点
#[derive(Debug, Serialize, Deserialize)]
pub struct XQScene {
    nodes: HashMap<NodeId, XQDataNode>,
}

impl XQScene {
    pub fn new() -> Self {
        Self {
            nodes: HashMap::new(),
        }
    }
    
    pub fn add_node(&mut self, node: XQDataNode) -> NodeId {
        let id = node.id();
        self.nodes.insert(id, node);
        id
    }
    
    pub fn remove_node(&mut self, id: NodeId) -> CoreResult<XQDataNode> {
        self.nodes.remove(&id)
            .ok_or(XqCoreError::NodeNotFound(id.value()))
    }
    
    pub fn get_node(&self, id: NodeId) -> CoreResult<&XQDataNode> {
        self.nodes.get(&id)
            .ok_or(XqCoreError::NodeNotFound(id.value()))
    }
    
    pub fn get_node_mut(&mut self, id: NodeId) -> CoreResult<&mut XQDataNode> {
        self.nodes.get_mut(&id)
            .ok_or(XqCoreError::NodeNotFound(id.value()))
    }
    
    pub fn nodes(&self) -> impl Iterator<Item = &XQDataNode> {
        self.nodes.values()
    }
    
    pub fn node_count(&self) -> usize {
        self.nodes.len()
    }
    
    pub fn clear(&mut self) {
        self.nodes.clear();
    }
}
```

**Task 3.2: XQProject实现**

```rust
// xq-core/src/project.rs

use crate::{XQScene, CoreResult, XqCoreError};
use std::path::{Path, PathBuf};
use serde::{Serialize, Deserialize};

/// 项目：包含一个场景和元信息
#[derive(Debug, Serialize, Deserialize)]
pub struct XQProject {
    scene: XQScene,
    metadata: ProjectMetadata,
    
    #[serde(skip)]
    file_path: Option<PathBuf>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ProjectMetadata {
    pub name: String,
    pub created_at: String,
    pub modified_at: String,
    pub version: String,
}

impl XQProject {
    pub fn new(name: String) -> Self {
        let now = chrono::Utc::now().to_rfc3339();
        
        Self {
            scene: XQScene::new(),
            metadata: ProjectMetadata {
                name,
                created_at: now.clone(),
                modified_at: now,
                version: env!("CARGO_PKG_VERSION").to_string(),
            },
            file_path: None,
        }
    }
    
    pub fn scene(&self) -> &XQScene {
        &self.scene
    }
    
    pub fn scene_mut(&mut self) -> &mut XQScene {
        &mut self.scene
    }
    
    pub fn metadata(&self) -> &ProjectMetadata {
        &self.metadata
    }
    
    pub fn save(&mut self, path: &Path) -> CoreResult<()> {
        // 更新修改时间
        self.metadata.modified_at = chrono::Utc::now().to_rfc3339();
        
        // 序列化
        let json = serde_json::to_string_pretty(self)?;
        
        // 写入文件
        std::fs::write(path, json)?;
        
        self.file_path = Some(path.to_path_buf());
        
        Ok(())
    }
    
    pub fn load(path: &Path) -> CoreResult<Self> {
        if !path.exists() {
            return Err(XqCoreError::ProjectFileNotFound {
                path: path.to_path_buf(),
            });
        }
        
        let json = std::fs::read_to_string(path)?;
        let mut project: XQProject = serde_json::from_str(&json)?;
        
        project.file_path = Some(path.to_path_buf());
        
        Ok(project)
    }
}
```

**交付物**：
- ✅ Scene增删改查测试通过
- ✅ Project保存/加载测试通过
- ✅ JSON格式人类可读

---

### Week 4: 内存管理与性能基准

**Task 4.1: 内存管理策略验证**

```rust
// xq-memory/src/lib.rs

use std::sync::Arc;
use ndarray::Array3;

/// 体数据包装：支持Arc零拷贝共享
pub struct VolumeData {
    data: Arc<Array3<u16>>,
    spacing: [f64; 3],
    origin: [f64; 3],
}

impl VolumeData {
    pub fn new(data: Array3<u16>, spacing: [f64; 3], origin: [f64; 3]) -> Self {
        Self {
            data: Arc::new(data),
            spacing,
            origin,
        }
    }
    
    pub fn view(&self) -> &Array3<u16> {
        &self.data
    }
    
    pub fn dimensions(&self) -> (usize, usize, usize) {
        (self.data.shape()[0], self.data.shape()[1], self.data.shape()[2])
    }
    
    pub fn spacing(&self) -> [f64; 3] {
        self.spacing
    }
    
    pub fn origin(&self) -> [f64; 3] {
        self.origin
    }
}

impl Clone for VolumeData {
    fn clone(&self) -> Self {
        Self {
            data: Arc::clone(&self.data),
            spacing: self.spacing,
            origin: self.origin,
        }
    }
}
```

**Task 4.2: Criterion基准测试框架**

```rust
// benches/core_benchmarks.rs

use criterion::{black_box, criterion_group, criterion_main, Criterion};
use xq_core::{NodeId, XQDataNode, XQScene, DomainType};

fn bench_node_id_generation(c: &mut Criterion) {
    c.bench_function("node_id_generate", |b| {
        b.iter(|| {
            let id = NodeId::generate();
            black_box(id);
        });
    });
}

fn bench_scene_add_remove(c: &mut Criterion) {
    c.bench_function("scene_add_1000_nodes", |b| {
        b.iter(|| {
            let mut scene = XQScene::new();
            for i in 0..1000 {
                let node = XQDataNode::new(
                    DomainType::DicomVolume,
                    format!("Node {}", i),
                );
                scene.add_node(node);
            }
            black_box(scene);
        });
    });
}

criterion_group!(benches, bench_node_id_generation, bench_scene_add_remove);
criterion_main!(benches);
```

**Task 4.3: 文档生成**

```bash
# 生成API文档
cargo doc --workspace --no-deps --open

# 检查文档完整性
cargo doc --workspace --no-deps 2>&1 | grep -i warning
```

**交付物**：
- ✅ VolumeData Arc共享验证
- ✅ Criterion基准运行
- ✅ API文档100%覆盖

---

## 验收标准

### 功能验收

- [x] **F1**: 所有单元测试通过（`cargo test --workspace`）
- [x] **F2**: Clippy无警告（`cargo clippy --workspace -- -D warnings`）
- [x] **F3**: 格式化检查通过（`cargo fmt --check`）
- [x] **F4**: 项目保存/加载往返测试成功
- [x] **F5**: NodeId生成1000个无重复
- [x] **F6**: Scene管理1000个节点无性能问题

### 性能验收

- [x] **P1**: NodeId生成 < 100ns/op
- [x] **P2**: Scene add/remove < 1μs/op
- [x] **P3**: Project保存（100节点）< 10ms
- [x] **P4**: Project加载（100节点）< 10ms

### 质量验收

- [x] **Q1**: 测试覆盖率 > 80%（`cargo tarpaulin`）
- [x] **Q2**: 公共API全部文档化
- [x] **Q3**: 无unsafe代码（除必需）
- [x] **Q4**: CI pipeline绿灯

---

## 依赖关系

```
Task 1.1 (Workspace)
    ↓
Task 1.2 (CI/CD) + Task 1.3 (Dev Tools)
    ↓
Task 2.1 (NodeId) → Task 2.2 (DataNode) → Task 2.3 (Tests)
    ↓
Task 3.1 (Scene) → Task 3.2 (Project)
    ↓
Task 4.1 (Memory) + Task 4.2 (Benchmarks) + Task 4.3 (Docs)
```

---

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| Rust学习曲线陡峭 | 高 | 中 | 提前1周预习Rust Book，重点学习所有权 |
| 序列化格式不稳定 | 低 | 低 | 使用serde稳定版本，增加版本号验证 |
| CI配置复杂 | 中 | 低 | 参考成熟Rust项目配置（tokio, reqwest） |
| 测试覆盖率不足 | 中 | 中 | 每个PR要求测试覆盖率不下降 |

---

## 交付检查清单

在Phase 1结束时，确保以下所有项完成：

- [ ] Cargo workspace编译通过
- [ ] 所有crate目录创建（即使空实现）
- [ ] CI pipeline配置完成并绿灯
- [ ] NodeId + XQDataNode + XQScene + XQProject实现
- [ ] 单元测试覆盖率 > 80%
- [ ] Criterion基准测试运行
- [ ] API文档生成并检查
- [ ] 内存管理策略验证（Arc零拷贝）
- [ ] Git仓库干净（无uncommitted changes）
- [ ] README.md更新（项目说明+构建指南）

---

## 下一阶段准备

Phase 1完成后，为Phase 2准备：
- 安装DICOM测试数据（TCIA数据集）
- 调研dicom-rs库API
- 设计异步加载架构（tokio runtime）
