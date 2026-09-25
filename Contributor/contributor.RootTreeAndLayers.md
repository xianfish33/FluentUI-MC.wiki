# 根树与层级系统

> [← 返回索引](contributor.index.md)

---

> **视角**：本文写给需要在 Screen 层面接线（创建两棵树、接输入转发、写渲染顺序）或准备改动所有权语义的贡献者与维护者。本文回答了 root/overlays/interactionManager 归谁所有、渲染与输入的流水线各走哪几步、为什么两者方向相反、动所有权约定会波及什么。

前置：[项目概述](contributor.Overview.md)。

## 所有权模型：一个约定，不是基类字段

**`FluentScreen` 基类并不持有 `root`、`overlays`、`interactionManager` 这三个字段**。`FluentScreen.java`（41 行）只有三样东西——`isTextInputFocused()`（转查 `InteractionManager.active.hasFocusedTextInput()`）、`mouseMoved(...)` 覆写（转调 `InteractionManager.updateHover`，作为悬停的一级驱动）、`extractBackground(...)`（全景 + 模糊背景逻辑）。它没有 7 个输入转发方法，也没有任何树引用。

「Screen 持有三件套」出自**具体 Screen 子类的约定写法**，两处源码注释也写明：`InteractionManager` 的字段注释写着「浮层管理器（Screen 持有，本类只借用引用做路由遍历，不拥有、不管理生命周期）」，`OverlayManager` 的类注释同样声明所有权在 Screen、InteractionManager 只收引用做路由。也就是说：**持有是子类的约定，借用是 InteractionManager 的假设**——约定与假设必须成对理解。当前主仓**没有**具体的 Screen 子类示例，新页面照 [Developer: 快速开始](../Developer/developer.QuickStart.md) 的最小屏幕示例接线即可；那篇给出转发方法的写法，本篇说明所有权与借用关系。

约定下的所有权关系如下图所示——`interactionManager` 一侧的两个箭头是引用借用，不是所有权：

```
Screen（具体子类——单一所有者）
├── root: LayoutElement        # 元素树。渲染入口由页面选择。
├── overlays: OverlayManager   # 覆盖层系统: 多根森林 + 推送/移除 + 渲染
└── interactionManager: InteractionManager  # 借用 root + overlays 引用。不拥有。
```

创建与接线的顺序体现了这份约定：先造两棵树，再把两个引用交给 `interactionManager`——其构造签名是 `InteractionManager(LayoutElement<?> root, OverlayManager overlays)`，此后推送覆盖层经 `overlays()` 访问器取得的 `OverlayManager` 完成，而不是往这个路由器里塞所有权：

```java
OverlayManager overlays = new OverlayManager();                    // Screen 拥有覆盖层系统
InteractionManager interactionManager = new InteractionManager(root, overlays); // 借用两个引用
overlays.push(dialog, null, true, false);                          // 通过 overlays 推送，而非让 interactionManager 拥有
```

`overlays.push(...)` 的四个重载分别对应「穿透＋外关（不挡鼠标、点外部关闭）」「仅锚点」「带 blocksMouse」「全参」；`blocksMouse` 与 `dismissOnOutsideClick` 两标志的四象限组合表归 [Developer: 覆盖层](../Developer/developer.Overlays.md)，本文不复制。如果你将来要改「谁创建、谁销毁、谁借用」，动的正是这一段约定：`InteractionManager` 的构造与 `overlays()` 访问器全都建立在「引用借自 Screen」的假设上——`overlays()` 的 javadoc 明言「返回 Screen 持有的浮层管理器（借用引用）。浮层的推入／移除经此访问，本类不代持。」改动前先通读这些注释，确认借用方没有隐藏的生命周期依赖。

## 渲染流水线

Screen 的 `extractRenderState` 是两棵树的**唯一汇聚点**——根树与覆盖层树在这里各画各的，顺序决定了谁在最上层。下面四步按实际调用顺序列出，注意第 ② 步的块查询只影响传给根树的坐标：

```java
@Override public void extractRenderState(GuiGraphicsExtractor e, int mx, int my, float d) {
    Tooltip.cursor(mx, my, width, height);             // ① 更新工具提示光标/视口
    boolean blocked = interactionManager.isMouseBlocked(mx, my);   // ② 块查询（被挡住时给根树 -999 哨兵坐标）
    int fmx = blocked ? -999 : mx;
    int fmy = blocked ? -999 : my;
    root.extractRenderState(e, fmx, fmy, d);           // ③ 渲染根树（被挡住则收到哨兵、自然不命中）
    overlays.renderOverlay(e, mx, my, d);              // ④ 渲染覆盖层树（按添加顺序，父优先）
}
```

非显然点有两处。其一，`-999` 哨兵的意义是：鼠标被幕布挡住时，根树元素拿到一个永远落在画布外的坐标，于是 `isHit` 全为假、悬停态熄火，而覆盖层仍用真实坐标绘制与命中——阻断渲染不等于阻断覆盖层。其二，两棵树内部的顺序刻意不同：根树子元素按 `zIndex` 排序绘制，覆盖层树按根的添加顺序、每棵内部父先子后地 DFS（`OverlayManager.renderOverlay`），所以后推入的浮层盖在先推入的之上。覆盖层的完整渲染语义另见 [覆盖层系统](contributor.OverlaySystem.md)。

## 输入流水线

输入方向与渲染相反：Screen 把七个输入方法原样转发给 `interactionManager`，由 InteractionManager 决定先给覆盖层还是根树。转发清单是 `mouseClicked`、`mouseReleased`、`mouseDragged`、`mouseScrolled`、`keyPressed`、`charTyped`、`preeditUpdated` 七个；每个方法的完整签名、键鼠分支写法与 Screen 集成检查清单归 [Developer: 快速开始](../Developer/developer.QuickStart.md)，此处只看数据怎么流。每帧推进放在 `tick()` 里，InteractionManager 会同时喂两棵树（所有节点，不看可见性）：

```java
@Override public void tick() {
    if (interactionManager != null) interactionManager.tick();  // 内部: root.tick() + overlays.tree().tickAll()
}

// 七个输入方法的统一形态——这里以 mouseClicked 为例
@Override public boolean mouseClicked(double mx, double my, int btn) {
    return interactionManager != null && interactionManager.mouseClicked(mx, my, btn);
}
// mouseReleased / mouseDragged / mouseScrolled / keyPressed / charTyped / preeditUpdated 同构转发
```

进入 InteractionManager 之后，点击、松开、拖拽、滚轮都会先执行一次「浮层外关闭」清扫（`dismissOverlaysOutside`，在分发**前**判定浮层是否关闭，悬停有意不走这条路径），再按覆盖层 → 根的顺序分发；焦点与键盘路由、命中链 H0/H1/L1/H3/L3/H5 的层级，全部归 [交互引擎](contributor.InteractionManager.md) 权威，本文不展开。

## 渲染与输入互为镜像

两条流水线的遍历方向相反，这不是巧合，而是刻意的配对：

- **渲染**：根 → 覆盖层（自底向上视觉堆叠，覆盖层永远画在最上）。
- **输入**：覆盖层 → 根（自顶向下命中优先级，最上层最先拿到输入）。

方向相反带来的效果是：视觉上最突出的元素（正在画的最上层）总是最先获得输入机会，用户看到什么就点到什么。这条镜像关系是全仓级的设计决策，论证与备选方案记录在 [设计决策](contributor.DesignDecisions.md)（见其中「渲染和输入互为镜像」一节）；本文保留完整叙述，是因为接线时两棵树的顺序必须在这里一次讲清，读设计决策是补「为什么」。

## 不变量

- **所有权是约定，不是基类字段**：`FluentScreen` 只有 `isTextInputFocused`、`mouseMoved`→`updateHover`、`extractBackground` 三样；root/overlays/interactionManager 出现在具体子类里，「Screen 持有、InteractionManager 借用」的依据是该类字段注释与 `OverlayManager` 类注释的 javadoc 约定——改所有权语义前先读该类对「只借用引用做路由遍历」的假设。
- **渲染必须根在前、覆盖层在后；输入必须覆盖层先于根**：顺序反转会让浮层被根树盖住或被输入抢先，直接破坏镜像不变量。
- **被 `isMouseBlocked` 挡住时，根树收 `-999` 哨兵而覆盖层收真实坐标**：统一改成同一套坐标，幕布后面的根树元素会被悬停命中。
- **`tick` 必须覆盖两棵树且忽略可见性**：`InteractionManager.tick()` 是 `root.tick()` 加 `overlays.tree().tickAll()`；漏掉浮层树会让覆盖层内的动画与滚动停摆。
- **InteractionManager 不拥有浮层生命周期**：推送/移除经 `overlays()` 访问的 OverlayManager，InteractionManager 不代持——`overlays()` 的 javadoc 明言「浮层的推入／移除经此访问，本类不代持」；把所有权挪进 InteractionManager 等于推翻整套借用约定。

## 改动波及

- 改 `FluentScreen` 的职责范围（例如把树字段上移进基类），会波及所有按约定自行持树的子类写法、InteractionManager 的借用注释，以及 [Developer: 快速开始](../Developer/developer.QuickStart.md) 的最小屏幕示例。
- 调整渲染四步的顺序（如先根后浮层被误改为先浮层后根），会波及覆盖层可见性与镜像关系，[设计决策](contributor.DesignDecisions.md) 的对应论证随之过期。
- 改 `isMouseBlocked` 的判定（幕布、捕获、悬停屏蔽位），会波及根树悬停态与 `pressFlags` 的 BLOCK_HOVER 消费点，后者见 [元素系统](contributor.ElementSystem.md)。
- 改 `tick` 的覆盖范围（去掉 `tickAll` 或按可见性过滤），会波及依赖每帧推进的滚动插值——机制描述在 [布局系统](contributor.LayoutSystem.md)。
- 改 7 个转发方法中的任何一个签名，会波及 [Developer: 快速开始](../Developer/developer.QuickStart.md) 的示例代码与所有既有 Screen 子类的覆写。

## 相关文档

- [交互引擎](contributor.InteractionManager.md) — 输入进入 InteractionManager 之后的命中链、分发、焦点与捕获细节。
- [覆盖层系统](contributor.OverlaySystem.md) — 覆盖层树的推送、渲染顺序与 blocksMouse 语义。
- [项目概述](contributor.Overview.md) — 两棵树各自建立在哪些基类之上。
- [设计决策](contributor.DesignDecisions.md) — 镜像关系、惰性布局、多根森林等取舍的完整论证。
- [Developer: 快速开始](../Developer/developer.QuickStart.md) — 最小屏幕示例：7 个转发方法与渲染/接线清单。
- [Developer: 覆盖层与浮动元素](../Developer/developer.Overlays.md) — 只想知道覆盖层的推送参数怎么选时的使用侧口径
