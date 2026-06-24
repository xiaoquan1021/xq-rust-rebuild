# 技术栈决策：纯 Rust 重构

## ADR-0002: Rust 纯重构替代 C++ MITK 架构

### 状态
草稿（待批准）

### 上下文

**当前情况**：
- 已完成 C++ 原型：XQ-M1-CORE-001/002（~400行代码，2个Task Pack）
- 现有架构基于 MITK/BlueBerry/CTK，过于笨重
- 目标功能：路径-分割-建模-流体-AI分析（不需要完整MITK能力）

**用户核心诉求**：
1. **内存管理优化**：避免MITK的内存释放不及时问题
2. **轻量级架构**：只保留必需功能，去除无用依赖
3. **长期可维护**：现代技术栈，清晰的代码结构
4. **性能稳定统一**：大规模医学影像处理不卡顿

**技术调研结果**：
- 开源算法资源充足：VMTK（BSD）、nnU-Net（Apache 2.0）、openBF（Apache 2.0）
- 算法逻辑简单：纯数学计算，不深度依赖框架API
- Rust生态现状：核心库成熟（ndarray/nalgebra/rayon），医学库需自研

### 决策

**采用纯 Rust 实现，完全抛弃 C++ 依赖**

具体方案：
1. **核心架构**：纯 Rust（无 C++ FFI）
2. **数据结构**：从 C++ 原型翻译（NodeId/XQDataNode/XQScene/XQProject）
3. **算法实现**：参考开源项目（VMTK/ITK/VMTK）用 Rust 重写
4. **GUI框架**：egui（即时模式，纯Rust）
5. **3D渲染**：wgpu（Rust原生GPU抽象）
6. **AI推理**：ONNX Runtime Rust绑定

### 理由

**1. 内存管理优势**
```rust
// Rust所有权系统自动管理内存
pub struct VolumeData {
    data: Arc<Array3<u16>>,  // 引用计数，自动释放
    // 离开作用域时自动清理，无需手动delete
}

// vs C++ MITK
mitk::DataNode::Pointer node = mitk::DataNode::New();
// 需要手动管理生命周期，容易泄漏
```

**2. 轻量级部署**
- MITK完整依赖：VTK + ITK + Qt + GDCM + DCMTK + ... > 500 MB
- Rust纯实现：编译后单文件 < 50 MB（静态链接）

**3. 并发安全**
```rust
// Rust编译期检查数据竞争
let volume = Arc::new(VolumeData::new(...));
let handle1 = std::thread::spawn(move || {
    process_volume(&volume);  // 编译器保证线程安全
});
```

**4. 算法移植可行**
- Frangi vesselness：数学公式清晰，已有NumPy实现可参考
- 距离变换/骨架化：经典算法，文献丰富
- Marching Cubes：标准几何算法
- 1D血流：openBF的Julia代码易读易译

### 后果

**正面影响**：
- ✅ 内存安全：编译期保证无泄漏、无数据竞争
- ✅ 性能可控：零成本抽象，性能接近C++
- ✅ 长期可维护：现代语法，强类型系统
- ✅ 部署简单：单文件可执行，无复杂依赖

**负面影响**：
- ❌ 开发周期延长：6个月 → 8-12个月
- ❌ 需要自研算法：医学图像库需从零构建
- ❌ 学习曲线：Rust所有权/生命周期概念
- ❌ 生态不成熟：调试工具、IDE支持不如C++

**风险缓解**：
1. **算法移植**：参考多个开源实现，逐步验证
2. **性能验证**：每个算法都写benchmark，对比C++版本
3. **渐进开发**：Phase 1先实现核心框架，验证可行性再继续
4. **社区贡献**：开源医学算法crate，吸引社区帮助

### 替代方案（已拒绝）

**方案A：C++ 重构**
- 优点：算法生态成熟，开发速度快
- 缺点：仍然需要管理MITK/VTK依赖，内存问题未解决
- 拒绝原因：无法满足"轻量级"和"内存优化"核心诉求

**方案B：Rust + C++ FFI混合**
- 优点：快速复用现有C++算法
- 缺点：FFI复杂度高，内存管理仍需手动协调
- 拒绝原因：用户明确要求纯Rust，避免C++依赖

### 验收标准

8-12个月后，系统需满足：

**功能**：
- [x] DICOM CTA文件读取
- [x] 血管分割（Frangi + 阈值）
- [x] 中心线提取
- [x] 3D交互式可视化
- [x] 简单网格导出（STL）
- [x] 1D血流模拟
- [x] AI分割模型推理

**性能**（512³体数据）：
- [x] 加载时间 < 2秒
- [x] Frangi滤波 < 30秒
- [x] 中心线提取 < 10秒
- [x] 3D渲染 > 30 FPS

**质量**：
- [x] 零unsafe代码（除必要的FFI）
- [x] 80%+ 测试覆盖率
- [x] 完整API文档
- [x] 内存泄漏检测通过

### 下一步

1. 创建ADR-0002.md到plan仓库docs/adr/
2. 归档C++代码到XQrebuild/legacy/cpp-prototype/
3. 初始化Rust工作空间：cargo new --workspace xq-vascular
4. 制定Rust Task Pack体系（替代原C++ Task Pack）
