# Phase 4: 中心线提取（2-3个月）

## 目标

从血管mask提取中心线骨架，构建图结构，为CFD模拟提供几何基础。

## 核心任务

### Task 4.1: 欧几里得距离变换（Week 21-22）
- Saito算法实现（3D可分离EDT）
- 提供血管半径信息

**验收**：512³ mask < 2秒

### Task 4.2: 3D骨架化（Week 23-24）
- Lee算法（拓扑保持细化）
- 端点和分叉点检测

**验收**：256³ mask < 10秒

### Task 4.3: 图构建与路径提取（Week 25-28）
- petgraph图结构
- Dijkstra最短路径
- 中心线点列表生成

**验收**：
- ✅ 中心线误差 < 1 voxel（vs VMTK）
- ✅ 正确识别主动脉弓3分支
- ✅ 导出VTK polydata格式

## 交付物
- 中心线提取完整模块
- 与VMTK对比验证报告
- VTK格式导出功能

## 里程碑：M4 Centerline Complete
