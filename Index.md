# FluentUI 文档中心

> **视角**：本文是文档库的唯一入口，站在「我第一次打开这个仓库」的视角分流读者——按角色选分区，按需求选导航，不在此解释任何机制。

**FluentUI** 是一个基于 Fabric 的 Minecraft UI 框架（MC 26.2 / Java 25），提供自界定泛型链式 API、惰性布局、H0/H1/L1/H3/L3/H5 分层碰撞检测、多根覆盖层森林等能力。

---

## 选择文档分类

| 分区 | 面向读者 | 内容 |
|------|----------|------|
| [开发者指南](Developer/index.md) | 使用 FluentUI 构建界面的开发者 | 快速开始、核心概念、布局、组件、动画、覆盖层、交互、常见模式、常见问题 |
| [架构与内部原理](Contributor/index.md) | 贡献者 / 需要深入框架内部的开发者 | 元素系统、布局系统、交互引擎、覆盖层系统、设计决策、实现模式 |

---

## 按需求导航

### 快速上手

→ [快速开始](Developer/QuickStart.md) → [核心概念](Developer/CoreConcepts.md) → [布局容器](Developer/Layout.md)

### 查找组件 API

→ [UI 组件](Developer/Components.md) — 15 个内置组件的完整 API 与颜色

### 实现常见界面

→ [常见使用模式](Developer/QuickStart.md#常见使用模式) — 设置页面、表单验证、模态对话框、动态列表、可拖拽面板

### 理解框架内部

→ [项目概述](Contributor/Overview.md) → [元素系统](Contributor/ElementSystem.md) → [交互引擎](Contributor/InteractionManager.md)

### FAQ

→ [开发者常见问题](Developer/FAQ.md) · [贡献者常见问题](Contributor/FAQ.md)

### 扩展框架

→ [如何使用](Developer/UsageGuide.md) · [常见实现模式](Contributor/CommonPatterns.md) · [关键设计决策](Contributor/DesignDecisions.md)

---

## 全部文档目录

### [开发者指南](Developer/index.md)

| 文档 | 内容 |
|------|------|
| [快速开始](Developer/QuickStart.md) | 依赖添加、最小屏幕示例 |
| [核心概念](Developer/CoreConcepts.md) | 链式 API、元素层次、字体、可见性 |
| [布局容器](Developer/Layout.md) | StackPanel、Canvas、EntryRow |
| [UI 组件](Developer/Components.md) | 15 个组件的 API 和颜色 |
| [动画](Developer/Animation.md) | Animator、缓动函数 |
| [覆盖层与浮动元素](Developer/Overlays.md) | OverlayElement、模态与被动 |
| [交互与事件](Developer/Interaction.md) | 输入转发、悬停、焦点 |
| [颜色与工具](Developer/Utilities.md) | Colors、UIRenderUtil |
| [常见使用模式](Developer/QuickStart.md#常见使用模式) | 设置页面、表单验证、动态列表、可拖拽面板 |
| [架构原理](Developer/ArchitectureInternals.md) | Element 生命周期、惰性布局、碰撞检测、渲染管线 |
| [常见问题](Developer/FAQ.md) | 使用中的常见问题、调试技巧 |

### [架构与内部原理](Contributor/index.md)

| 文档 | 内容 |
|------|------|
| [项目概述](Contributor/Overview.md) | 项目定位、核心特性、源码结构 |
| [元素系统](Contributor/ElementSystem.md) | Element 基类、自界定泛型、pressFlags |
| [布局系统](Contributor/LayoutSystem.md) | 惰性布局、坐标系统、OverflowMode |
| [交互引擎](Contributor/InteractionManager.md) | InteractionManager、H0/H1/L1/H3/L3/H5 碰撞检测 |
| [覆盖层系统](Contributor/OverlaySystem.md) | OverlayTree 多根森林、模态语义 |
| [根树与层级系统](Contributor/RootTreeAndLayers.md) | 所有权模型、渲染/输入流水线 |
| [动画系统](Contributor/Animation.md) | Animator、缓动函数 |
| [工具类](Contributor/Utilities.md) | Colors、UIRenderUtil |
| [关键设计决策](Contributor/DesignDecisions.md) | 7 项核心设计决策及其理由 |
| [如何使用](Developer/UsageGuide.md) | 快速上手、组件示例、布局示例 |
| [常见实现模式](Contributor/CommonPatterns.md) | 添加组件、自定义布局、扩展碰撞检测 |
| [常见问题](Contributor/FAQ.md) | 内部实现原理、设计选择 |
