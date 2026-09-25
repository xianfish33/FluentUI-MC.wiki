# FluentUI 架构与内部原理

> [← 返回首页](../Index.md)

> **视角**：本文是贡献者分区的目录，站在「我要改框架或排查内部行为」的视角按依赖顺序排列——先看概述与元素系统，再进入布局与交互，最后对照设计决策与实现模式；每行描述对应目标文档的实际内容，不在此解释机制。

## 文档导航

| 文档 | 内容 | 适合 |
|------|------|------|
| [项目概述](contributor.Overview.md) | 项目定位、核心特性、源码结构 | 所有读者 |
| [元素系统](contributor.ElementSystem.md) | Element 基类、自界定泛型、pressFlags | 所有读者 |
| [布局系统](contributor.LayoutSystem.md) | 惰性布局、坐标系统、OverflowMode、容器 | 所有读者 |
| [交互引擎](contributor.InteractionManager.md) | InteractionManager、H0/H1/L1/H3/L3/H5 碰撞检测、分发优先级 | 深入理解输入 |
| [覆盖层系统](contributor.OverlaySystem.md) | OverlayTree 多根森林、OverlayManager、模态语义 | 深入理解浮动元素 |
| [根树与层级系统](contributor.RootTreeAndLayers.md) | 所有权模型、渲染/输入流水线 | 理解整体架构 |
| [动画系统](contributor.Animation.md) | Animator、缓动函数 | 添加动画效果 |
| [工具类](contributor.Utilities.md) | Colors、UIRenderUtil | 颜色操作 |
| [关键设计决策](contributor.DesignDecisions.md) | 7 项核心设计决策及其理由 | 架构评审 |
| [如何使用](../Developer/developer.UsageGuide.md) | 快速上手、组件示例、布局示例 | 快速入门 |
| [常见实现模式](contributor.CommonPatterns.md) | 添加组件、自定义布局、扩展碰撞检测 | 扩展框架 |
| [常见问题](contributor.FAQ.md) | 内部实现原理、设计选择 | 疑难解答 |

---

## 核心架构概览

```
Screen（单一所有者）
├── root: LayoutElement        # 元素树
├── overlays: OverlayManager   # 覆盖层系统
└── interactionManager: InteractionManager  # 交互管理器
```

**数据流**:
```
用户输入 → Screen 转发 → InteractionManager 路由
                             ↓
                    覆盖层树 DFS → 根元素树

渲染: Tooltip.cursor → root.extractRenderState → overlays.renderOverlay
```

**核心包**（均位于 `xianfish.fluentui.client.ui` 下）:

| 包 | 用途 |
|---|---|
| `element` | 基类: `Element`, `LayoutElement`, `TooltippingElement`, `FocusableElement`, `OverlayElement` |
| `element/layout` | 布局容器: `StackPanel`, `Canvas`, `EntryRow` + 枚举 |
| `interaction` | `InteractionManager`, `HitTest` |
| `overlay` | `OverlayManager`, `OverlayTree` |
| `component` | 15 个 UI 组件 |
| `animation` | `Animator`, `Easing` |
| `util` | `Colors`, `UIRenderUtil` |
