# 项目概述与源码结构

> [← 返回索引](contributor.index.md)
>
> **视角**：本文写给第一次接触 FluentUI 源码、需要定位「该改哪个目录、类怎么继承」的贡献者与维护者。本文回答了这个框架由哪几大子系统组成、15 个组件挂在哪个基类下、改一处会波及哪里。

前置：无。

## 项目定位

FluentUI 是一个**客户端 Fabric Minecraft 模组**，提供了一套完整的 UI 框架，用于构建丰富的 Minecraft GUI 界面。它**不是**一个独立的库，而是扩展了 Minecraft 的 `Screen` 类并依赖 Fabric API，因此所有公开入口都挂在模组初始化与具体 Screen 子类上。

框架有五个贯穿全书的核心特性：

- **自渲染**：所有 UI 元素通过 `GuiGraphicsExtractor` 自行绘制，绕过了 Minecraft 原生的 widget 系统，所以每个 `Element` 都负责自己的像素。
- **单一事件入口**：所有鼠标、键盘、焦点与覆盖层路由都经过 [InteractionManager](contributor.InteractionManager.md)，Screen 只做转发。
- **惰性布局**：元素仅在 `dirty` 标志被置位时才重新测量与排列，机制详见 [布局系统](contributor.LayoutSystem.md)。
- **覆盖层树**：工具提示、上下文菜单、对话框等浮动元素挂在一棵多根森林上，推送与渲染语义见 [覆盖层系统](contributor.OverlaySystem.md)。
- **链式 API**：每个 setter 通过自界定泛型返回具体的子类型，支持流畅的构建器写法；泛型取舍的背景记录在 [设计决策](contributor.DesignDecisions.md)。

## 源码结构

下面的目录树标注了每个子系统的位置与关键文件的行数（行数取自当前源码，改动后请同步更新）：

```
FluentUI/
├── build.gradle              # Fabric Loom，使用分离的源集
├── gradle.properties         # MC 26.2, Java 25, mod_version 26.7.0
├── src/
│   ├── main/java/xianfish/fluentui/
│   │   └── FluentUI.java                 # 公共入口 (ModInitializer)
│   └── client/java/xianfish/fluentui/client/
│       ├── FluentScreen.java             # 抽象基类 Screen
│       ├── FluentUIClient.java           # 客户端入口 (ClientModInitializer)
│       └── ui/
│           ├── element/
│           │   ├── Element.java          # 根基类 (181 行)
│           │   ├── LayoutElement.java    # 容器基类 (98 行)
│           │   ├── TooltippingElement.java
│           │   ├── FocusableElement.java
│           │   ├── OverlayElement.java
│           │   ├── Margin.java
│           │   └── layout/
│           │       ├── StackPanel.java   # 线性堆叠 (221 行)
│           │       ├── Canvas.java       # 自由定位 (68 行)
│           │       ├── EntryRow.java     # 标签+控件行 (41 行)
│           │       ├── Orientation.java
│           │       ├── StackDirection.java
│           │       ├── OverflowMode.java
│           │       └── Anchor.java
│           ├── interaction/
│           │   ├── InteractionManager.java  # 中央事件路由器 (525 行)
│           │   └── HitTest.java             # 静态碰撞检测 (75 行)
│           ├── overlay/
│           │   ├── OverlayManager.java      # 覆盖层树的持有方 (58 行)
│           │   └── OverlayTree.java         # 多根森林 (299 行)
│           ├── component/                   # 15 个具体组件（清单见下）
│           ├── animation/
│           │   ├── Animator.java
│           │   └── Easing.java
│           └── util/
│               ├── Colors.java
│               └── UIRenderUtil.java
```

`ui/component/` 下共有 15 个组件类，它们是贡献者最常改动的叶子：Button、Toggle、SelectBox、Slider、Stepper、TextBox、AutoCompleteBox、SelectDropdown、ListView、ItemList、ItemView、Tooltip、ContextMenu、MessageFlyout、ProgressBar。

## 类层次结构

元素体系由 `Element` 分出四条支线：布局容器、可悬浮元素、可聚焦元素、可作覆盖层的元素。下图是全模块唯一的继承权威；[元素系统](contributor.ElementSystem.md) 会展开元素侧的细节，但不与这张图冲突：

```
Element<T>                              # 根基类
├── LayoutElement<T>                    # 添加子元素 + 滚动
│   ├── StackPanel                      # 线性布局 (H/V)
│   ├── Canvas                          # 自由定位 + 锚点
│   └── EntryRow                        # 左标签 + 右控件
├── TooltippingElement<T>               # 添加工具提示支持
│   ├── FocusableElement<T>             # 添加焦点 + 键盘输入（其本身也是组件基类）
│   │   ├── TextBox                     # 文本输入
│   │   ├── AutoCompleteBox             # 自动完成输入
│   │   └── Stepper                     # 数字步进器
│   ├── Toggle                          # 开关
│   ├── Slider                          # 滑条
│   ├── SelectBox                       # 选择框
│   ├── ListView                        # 列表视图
│   │   └── ItemList                    # 可编辑列表（继承自 ListView）
│   ├── ItemView                        # 项视图
│   └── SelectDropdown                  # 下拉选择（内部 DropPanel 才是覆盖层）
├── OverlayElement<T>                   # 添加覆盖层生命周期
│   ├── ContextMenu                     # 右键菜单
│   └── MessageFlyout                   # Toast 通知
└── 直接继承 Element 的组件
    ├── Button                          # 按钮
    ├── Tooltip                         # 悬停工具提示
    └── ProgressBar                     # 进度条
```

**SelectDropdown 与 Tooltip 不在 OverlayElement 之下**：SelectDropdown 只是 TooltippingElement，真正带覆盖层语义的是它内部的 `DropPanel` 私有类；Tooltip 直接继承 Element，靠 `TooltippingElement` 的悬浮逻辑被别的元素挂出。同理 AutoCompleteBox 内部的 `DropdownOverlay` 也是私有的 OverlayElement 子类，而不是顶层组件——内部面板类不进组件清单，也不进上图的分支。

## 不变量

- **继承层次是对外契约**：上图中每个类的父类位置决定了它能用的能力（悬浮、焦点、覆盖层生命周期、子元素布局），改动任何 `extends` 都等于改动能力集合，必须同步本文、ElementSystem 的复述以及涉及组件的文档。
- **组件清单恒为 15 个**：新增或删除 `ui/component/` 下的顶层组件类时，源码结构一节的清单必须同步；内部私有面板类（如 DropPanel、DropdownOverlay）永远不计入。
- **行数表以源码为准**：InteractionManager 525、HitTest 75、OverlayManager 58、OverlayTree 299、Element 181、LayoutElement 98、StackPanel 221、Canvas 68、EntryRow 41；改动这些文件后应回填本文，避免文档先腐。
- **版本号以 `gradle.properties` 为准**：当前 `mod_version=26.7.0`。

### 连带影响

- 调整某个组件的父类（例如让 Tooltip 改挂 OverlayElement），会同时改变它的悬浮能力、覆盖层推送方式与命中分发路径，波及 [元素系统](contributor.ElementSystem.md) 的字段说明和该组件的开发文档。
- 往 `ui/element/layout/` 新增一种容器，需要在本文源码结构、类层次图、[布局系统](contributor.LayoutSystem.md) 的容器小节三处同步，否则读者会以为布局只有三种容器。
- 修改 `Element` 的核心字段或 `layout()` 语义，会波及全部 15 个组件与三棵渲染/输入流水线，见 [元素系统](contributor.ElementSystem.md) 与 [根树与层级系统](contributor.RootTreeAndLayers.md)。
- 修改 `InteractionManager` 的路由规则（525 行是全仓最大的单文件），波及 [交互引擎](contributor.InteractionManager.md) 与 [覆盖层系统](contributor.OverlaySystem.md) 的行为描述。

## 相关文档

- 深入了解 [元素系统](contributor.ElementSystem.md) — 所有 UI 对象的基础与 pressFlags 说明。
- 了解 [布局系统](contributor.LayoutSystem.md) — 脏标记、坐标系与三种容器的组织方式。
- 理解 [交互引擎](contributor.InteractionManager.md) — 输入事件如何路由（含命中链与焦点）。
- 了解 [根树与层级系统](contributor.RootTreeAndLayers.md) — 两棵树如何在 Screen 汇合。
- [Developer: 快速开始](../Developer/developer.QuickStart.md) — 只想在界面里摆放控件时的使用侧入口
