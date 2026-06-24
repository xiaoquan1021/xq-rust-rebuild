# Phase 6: 网格生成（2个月）

## 目标

实现Marching Cubes表面重建，网格简化和平滑，支持STL/OBJ导出。

## 核心任务

### Task 6.1: Marching Cubes（Week 37-39）
- 256种配置查找表
- 并行化实现（rayon）
- 法线计算

**验收**：512³体积 < 5秒，生成~500k三角形

### Task 6.2: 网格后处理（Week 40-42）
- Quadric Error Metrics简化
- Laplacian平滑（5次迭代）
- 拓扑修复

**验收**：50%简化率 < 3秒

### Task 6.3: 格式导出（Week 43-44）
- STL binary/ASCII
- OBJ with MTL
- VTK polydata

**验收**：
- ✅ 导出文件可被MeshLab/Blender打开
- ✅ 网格无自相交，manifold结构

## 交付物
- 网格生成完整模块
- 导出功能集成到UI
- 质量验证报告

## 里程碑：M6 Mesh Complete
