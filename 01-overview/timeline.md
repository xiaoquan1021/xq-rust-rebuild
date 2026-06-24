# 实施时间线（8-12个月）

## 总体时间规划

```
Month 1    Month 2    Month 3    Month 4    Month 5    Month 6    Month 7    Month 8    Month 9    Month 10   Month 11   Month 12
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
[M1: Core]
           [M2: DICOM + Viz]
                      [M3: Segmentation]
                                          [M4: Geometry Analysis]
                                                                  [M5: CFD Simulation]
                                                                                      [M6: AI (Optional)]
                                                                                                          [M7: Polish]
```

## 详细时间线

### Month 1: 核心框架搭建

**目标**：建立Rust项目基础，迁移C++原型设计

**主要工作**：
- Week 1: 
  - ✅ Cargo workspace初始化
  - ✅ 7个crate目录结构
  - ✅ CI/CD配置（GitHub Actions）
  
- Week 2:
  - ✅ NodeId/XQDataNode迁移
  - ✅ XQScene/XQProject实现
  - ✅ 单元测试迁移（从C++）
  
- Week 3:
  - ✅ 错误处理体系（thiserror）
  - ✅ 序列化/反序列化（serde）
  - ✅ 项目文件格式设计
  
- Week 4:
  - ✅ 内存管理策略实现
  - ✅ Arc/Box模式验证
  - ✅ 基准测试框架（Criterion）

**交付物**：
- xq-core crate完整实现
- 测试覆盖率 > 80%
- 文档完整

**里程碑**：M1 - Core Framework Complete

---

### Month 2: DICOM读取

**目标**：实现DICOM文件解析和像素数据提取

**主要工作**：
- Week 5-6:
  - ✅ dicom-rs库集成
  - ✅ 单文件读取（元信息+像素数据）
  - ✅ 传输语法支持（Explicit/Implicit VR）
  
- Week 7:
  - ✅ Series自动发现
  - ✅ 文件排序（InstanceNumber）
  - ✅ 异步加载框架（tokio）
  
- Week 8:
  - ✅ 体数据组装
  - ✅ 进度反馈机制
  - ✅ 内存监控

**交付物**：
- xq-dicom crate
- 加载512×512×100切片 < 3s
- 测试用例（真实DICOM数据）

---

### Month 2.5-3: 基础3D可视化

**目标**：egui + wgpu体渲染原型

**主要工作**：
- Week 9-10:
  - ✅ egui应用框架
  - ✅ wgpu初始化
  - ✅ 3D纹理上传
  
- Week 11:
  - ✅ Ray casting shader
  - ✅ 传输函数编辑
  - ✅ 交互控制（Arcball）
  
- Week 12:
  - ✅ 切片浏览
  - ✅ 窗宽窗位调整
  - ✅ 性能优化（> 30 FPS）

**交付物**：
- xq-gui crate基础版
- 流畅3D交互
- 截图导出功能

**里程碑**：M2 - DICOM + Visualization Complete

---

### Month 4-5: 血管分割算法

**目标**：Frangi滤波器完整实现（CPU + GPU）

**主要工作**：
- Week 13-14:
  - ✅ 3D高斯滤波（ndarray）
  - ✅ 分离卷积优化
  - ✅ 多尺度处理
  
- Week 15-16:
  - ✅ Hessian矩阵计算
  - ✅ 特征值分解（nalgebra）
  - ✅ Vesselness度量
  
- Week 17-18:
  - ✅ Rayon并行化
  - ✅ 性能基准测试
  - ✅ 与ITK对比验证
  
- Week 19-20:
  - ✅ GPU版本（wgpu compute shader）
  - ✅ CPU/GPU切换
  - ✅ 实时参数调整UI

**交付物**：
- xq-algorithms crate（Frangi模块）
- CPU版本 < 30s (512³)
- GPU版本 < 5s (512³)
- Dice系数 > 0.98（vs ITK）

**里程碑**：M3 - Vessel Segmentation Complete

---

### Month 6-7: 中心线与网格生成

**目标**：几何分析完整pipeline

**主要工作**：
- Week 21-23:
  - ✅ 欧几里得距离变换（EDT）
  - ✅ 3D骨架化（Lee算法）
  - ✅ 图构建（petgraph）
  - ✅ 路径提取
  
- Week 24-26:
  - ✅ Marching Cubes实现
  - ✅ 查找表生成
  - ✅ 并行化
  
- Week 27-28:
  - ✅ 网格简化（QEM）
  - ✅ Laplacian平滑
  - ✅ STL/OBJ导出

**交付物**：
- 中心线提取模块
- 网格生成模块
- 距离变换 < 2s (512³)
- Marching Cubes < 5s (512³)

**里程碑**：M4 - Geometry Analysis Complete

---

### Month 8: 1D血流模拟

**目标**：CFD求解器实现

**主要工作**：
- Week 29-30:
  - ✅ 动脉网络拓扑构建
  - ✅ 血管属性分配
  - ✅ 数据结构设计
  
- Week 31-32:
  - ✅ MUSCL-Hancock时间推进
  - ✅ HLL Riemann求解器
  - ✅ CFL条件自适应
  
- Week 33-34:
  - ✅ Windkessel边界条件
  - ✅ 心动周期波形
  - ✅ 结果可视化（压力/流量分布）
  
- Week 35-36:
  - ✅ 数值稳定性验证
  - ✅ 临床数据对比
  - ✅ CSV结果导出

**交付物**：
- xq-cfd crate
- 3血管3秒模拟 < 20s
- 压力范围合理（80-120 mmHg）
- 流量波形正确

**里程碑**：M5 - CFD Simulation Complete

---

### Month 9 (Optional): AI集成

**目标**：ONNX Runtime集成，nnU-Net推理

**主要工作**：
- Week 37-38:
  - ✅ ONNX Runtime Rust绑定
  - ✅ 模型加载
  - ✅ 预处理pipeline
  
- Week 39-40:
  - ✅ 推理执行
  - ✅ 后处理（argmax, resize）
  - ✅ CPU/GPU切换
  
- Week 41-42:
  - ✅ UI集成（模型选择）
  - ✅ 进度显示
  - ✅ 结果编辑功能

**交付物**：
- xq-ai crate
- 推理 < 10s (512³, GPU)
- Dice > 0.90（预训练模型）

**里程碑**：M6 - AI Integration Complete (Optional)

---

### Month 10-12: 打磨与发布

**目标**：用户体验优化，文档完善，打包发布

**主要工作**：
- Week 43-46:
  - ✅ 性能优化（LOD策略）
  - ✅ 内存优化（buffer pooling）
  - ✅ 错误处理完善
  - ✅ 所有NFR达标
  
- Week 47-50:
  - ✅ 用户手册编写
  - ✅ API文档完善
  - ✅ 示例项目（tutorial）
  - ✅ 视频演示
  
- Week 51-52:
  - ✅ Windows安装包（MSI）
  - ✅ Linux打包（AppImage/deb）
  - ✅ 发布说明（Release Notes）
  - ✅ GitHub Release

**交付物**：
- 完整用户文档
- 安装包（Windows + Linux）
- 公开发布（GitHub Release）

**里程碑**：M7 - Release v1.0

---

## 关键路径分析

```
Critical Path:
M1 (Core) → M2 (DICOM) → M3 (Segmentation) → M4 (Geometry) → M5 (CFD) → M7 (Release)
   1 mo      1.5 mo         2 mo                2 mo             1 mo        2 mo
                                                                              
Optional Branch:
M5 → M6 (AI) → M7
      1 mo      2 mo
```

**关键路径总时长**：9.5个月（不含AI）

**完整路径总时长**：11.5个月（含AI）

---

## 风险与缓冲

| 风险 | 概率 | 影响 | 缓冲时间 | 缓解措施 |
|------|------|------|---------|---------|
| dicom-rs不支持某些传输语法 | 中 | 高 | +2周 | 贡献代码到社区，或FFI调用GDCM |
| Frangi算法移植困难 | 低 | 中 | +1周 | 参考多个开源实现，逐步验证 |
| GPU加速性能不达标 | 低 | 中 | +2周 | 优化shader，或降级为可选特性 |
| CFD求解器数值不稳定 | 中 | 高 | +3周 | 参考openBF实现，调整CFL参数 |
| egui性能不足 | 低 | 低 | +1周 | 优化渲染管线，或切换到Tauri |

**总缓冲**：9周 ≈ 2.25个月

**保守估计**：9.5 + 2.25 = **11.75个月（约12个月）**

---

## 资源分配

### 开发资源

| 阶段 | 主要技能要求 | 预估工时 |
|------|------------|---------|
| M1: Core | Rust基础，系统设计 | 160h |
| M2: DICOM + Viz | 异步编程，GPU编程 | 240h |
| M3: Segmentation | 图像处理，数值计算 | 320h |
| M4: Geometry | 计算几何，图算法 | 320h |
| M5: CFD | 数值分析，偏微分方程 | 240h |
| M6: AI (Optional) | 深度学习，ONNX | 160h |
| M7: Polish | UI/UX，文档 | 320h |
| **总计** | | **1760h (不含AI) / 1920h (含AI)** |

**单人全职开发**：
- 每周40小时
- 1760h ÷ 40h/周 = 44周 ≈ **11个月**
- 1920h ÷ 40h/周 = 48周 ≈ **12个月**

### 测试数据需求

| 数据类型 | 来源 | 用途 | 获取时间 |
|---------|------|------|---------|
| CTA DICOM序列 | TCIA公开数据 | 功能测试 | M2开始前 |
| 专家标注mask | 自行标注或公开数据 | 分割验证 | M3开始前 |
| 预训练模型 | Medical Decathlon | AI推理 | M6开始前（可选） |
| 合成测试数据 | 自动生成 | 单元测试 | 随时 |

---

## 检查点（Checkpoints）

### CP1 - Month 1 End
- [ ] xq-core所有单元测试通过
- [ ] 内存管理策略文档完成
- [ ] Criterion基准测试框架运行

### CP2 - Month 3 End
- [ ] 加载真实DICOM数据成功
- [ ] 3D可视化流畅交互（> 30 FPS）
- [ ] 项目保存/加载功能完整

### CP3 - Month 5 End
- [ ] Frangi CPU版本通过ITK对比测试
- [ ] GPU版本加速比 > 5×
- [ ] 分割结果可视化

### CP4 - Month 7 End
- [ ] 中心线提取误差 < 1 voxel
- [ ] 网格导出STL可被第三方打开
- [ ] 几何属性测量准确

### CP5 - Month 8 End
- [ ] CFD求解器数值稳定
- [ ] 压力/流量范围符合临床
- [ ] 结果动画播放流畅

### CP6 - Month 12 End
- [ ] 所有功能需求达标
- [ ] 安装包可在干净系统安装
- [ ] 用户文档完整

---

## 调整策略

### 快速路径（如果进展顺利）
- 提前完成M1-M5 → 增加M6（AI）
- M6完成快 → 增加高级特性（如2D/3D配准）

### 保守路径（如果遇到延误）
- 砍掉M6（AI集成）
- 砍掉网格简化/平滑（只保留Marching Cubes）
- 降低性能目标（CPU版本足够，GPU可选）

### 最小可行产品（MVP）
如果时间紧张，确保以下核心功能：
1. ✅ DICOM加载（FR-001）
2. ✅ 基础分割（FR-002，仅CPU）
3. ✅ 3D可视化（FR-004，基础版）
4. ✅ 项目管理（FR-008）

**MVP时间线**：6个月

---

## 甘特图

```
2026年
  7月      8月      9月      10月     11月     12月     2027年1月  2月      3月      4月      5月      6月
|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
████████ M1: Core
         ████████████ M2: DICOM + Viz
                     ████████████████ M3: Segmentation
                                     ████████████████ M4: Geometry
                                                     ████████ M5: CFD
                                                             ████████ M6: AI (Opt)
                                                                     ████████████████ M7: Polish
                                                                                     
关键检查点:
  CP1↑    CP2↑              CP3↑              CP4↑    CP5↑                          CP6↑

发布节点:
  Alpha                     Beta                      RC                            Release
  (内部)                   (测试)                    (候选)                          (正式)
```

---

## 变更日志

| 版本 | 日期 | 变更内容 | 原因 |
|------|------|---------|------|
| 0.1 | 2026-06-24 | 初稿 | 基于需求文档制定 |
