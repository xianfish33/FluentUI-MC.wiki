# 常见问题（开发者）

> [← 返回索引](developer.index.md)

> **视角**：本文站在排查问题的使用者一侧（源码基线 26.7.0），按读者真实的提问顺序组织——先把界面搭对，再让交互响应，然后选对覆盖层，最后处理自定义与混用的取舍。每组问题之后有一句过渡，指向下一组；答案只给结论与最小示例。

---

## 布局：尺寸与排列没按预期

新手最先撞上的都是这一类：容器给了空间却没用上、两个容器不知道选哪个、改了值界面不动。

**Q: 为什么剩余空间没被利用？**

StackPanel 不会自动拉伸子元素去填满剩余空间，你需要给容器或子元素开自动尺寸：

```java
StackPanel panel = new StackPanel(Orientation.HORIZONTAL)
    .autoWidth(true)    // 水平容器自动扩展到父级宽度
    .autoHeight(true);  // 垂直容器按内容计算高度
```

**Q: 什么时候该用 StackPanel，什么时候该用 Canvas？**

StackPanel 按方向线性排列子元素并自动计算尺寸；Canvas 让你绝对定位或用锚点摆放子元素。规则很简单：能用一行或一列排下的界面用 StackPanel——它对动态内容和滚动的适应最好；只有仪表盘、自由拖拽面板这类没有线性关系的布局才用 Canvas。完整的锚点与定位 API 见[布局容器](developer.Layout.md)。

**Q: 为什么我改了值，界面没有更新？**

布局是惰性的：只有 dirty 标志置位后，容器才会在下一次绘制前重跑测量与排列。链式 setter（`.width(...)`、`.text(...)`、`list.items(...)`）都会自动调用 `markDirty()`；**这是一条不变量——组件不得直接给字段赋值绕过标脏**。违反它的波及是整条父链都停在旧几何上（自己、父容器、祖先全部不重排）。什么时候需要手动补、dirty 如何沿父链传播，见[布局系统](../Contributor/contributor.LayoutSystem.md)。运行时增删子元素的完整写法见[常见使用模式的「动态列表」](developer.QuickStart.md#动态列表)。

**Q: 如何调试布局？**

先打印每个元素的绝对包围盒与命中结果，确认几何是否符合预期：

```java
System.out.println(el.getClass().getSimpleName()
    + " @ " + el.getAbsoluteX() + "," + el.getAbsoluteY()
    + " size=" + el.getWidth() + "x" + el.getHeight()
    + " hit=" + Element.isHit(el, mouseX, mouseY));
```

若几何正确却仍不响应，问题就在事件层——往下看。

> 布局对了但点不到、看不见、键不灵，是下一组问题。

---

## 交互：点不动、看不见、键不灵

**Q: 为什么组件没有响应点击？**

按这四条依次排查，覆盖了绝大多数情况：

1. **几何**：点击是否落在组件的绝对包围盒内（用上面的调试打印核对）。
2. **可见性**：`visible` 为 `false` 的组件既不绘制也拒绝命中——这是双向的，`InteractionManager.hovering` 对不可见元素直接返回 `false`。
3. **父级消费**：父容器可能先一步消费了该事件。事件遵循「命中且消费才排他」，给父级的 `mouseClicked` 加打印即可确认是谁返回了 `true`。
4. **覆盖层拦截**：`blocksMouse = true` 的浮层会吸收其范围内的全部点击。四类覆盖层的阻断行为对照表的权威在[覆盖层](developer.Overlays.md)。

自定义形状的组件还要多查一项：**命中覆写的不变量是只覆盖 `shapeHit`、绝不覆盖 `isHit`**——覆写 `isHit` 会丢掉裁剪边界检查，波及分发、外部关闭与块查询。命中分层（H0/H1/L1/H3/L3/H5）的定义与分发优先级的权威在[交互引擎](../Contributor/contributor.InteractionManager.md)；按下期间的捕获与拦截标志（`pressFlags`）见[元素系统](../Contributor/contributor.ElementSystem.md)。

**Q: 如何显示/隐藏一个组件？**

调用 `element.visible(false)` 即可——它同时隐藏该元素与整棵子树：不参与绘制，也不参与命中。恢复用 `visible(true)`。可见性与 z-index 的语义见[核心概念](developer.CoreConcepts.md)；各组件守卫与命中检查的具体位置见[UI 组件](developer.Components.md)的「特殊行为」一节。

**Q: 如何处理键盘输入？**

让组件获得焦点即可。继承 `FocusableElement` 的组件（TextBox、AutoCompleteBox、Stepper）自带焦点与键盘处理，你用 `.focus()` 主动聚焦，或让用户点击进入；焦点家族（focus family）决定外部点击的判定范围与失焦时的收起对象，配对规则见[交互与事件](developer.Interaction.md)。你的 `FluentScreen` 必须把键盘事件转发给 `interactionManager`——`mouseClicked`、`mouseReleased`、`mouseDragged`、`mouseScrolled`、`keyPressed`、`charTyped`、`preeditUpdated` 共 7 个方法，可直接复制的完整转发代码在[快速开始](developer.QuickStart.md)。

> 交互通了之后，下一个决定是：临时弹出的内容用哪种覆盖层？

---

## 覆盖层怎么选

**Q: 模态对话框和普通覆盖层怎么选？**

按两个开关决策：`blocksMouse`（是否挡住底下的输入）和 `dismissOnOutsideClick`（点外部是否自动关闭）。推入走 `InteractionManager.active.overlays().push(...)`：单参 `push(el)` 把两个开关定为 `blocksMouse=false`、`dismissOnOutsideClick=true`（第二参锚点默认 `null`，推为新根）；要显式给定开关就用全参 `push(el, anchor, blocksMouse, dismissOnOutsideClick)`——无锚点时 `anchor` 传 `null`。于是：独占输入、只随按钮关闭的确认框推 `(null, true, false)`；只是旁浮、点一下就走的通知用单参即可（不挡底下、外部点击自动关闭）。四象限式的完整对照表（含 Tooltip、MessageFlyout、ContextMenu、自定义 Dialog 各自的取值）见[覆盖层](developer.Overlays.md)——需要时读那一页，不要在别处抄表。

对话框、Toast 的可照抄写法见[常见使用模式的「模态对话框」](developer.QuickStart.md#模态对话框)；`FluentScreen` 本身不持有根树与覆盖层字段，字段归谁创建、谁销毁属于所有权模型，见[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。

> 覆盖层解决「弹出」，最后一组问题是「画得不一样」。

---

## 自定义与混用的取舍

**Q: 如何自定义组件的外观？**

两条路，按改动深度选：

- **换颜色 record**：Button、Toggle、Slider 等都接受构造参数里的颜色 record（并带 `blue()` 默认值），整体替换 record 即可换肤，零继承。
- **继承 Element 写新组件**：覆写 `extractRenderState` 自己画，覆写 `mouseClicked` 自己响应。一个悬停高亮的色块组件完整示例见[常见使用模式的「自定义组件」](developer.QuickStart.md#自定义组件)；要实现新的排列算法则看同页的[「自定义布局容器」](developer.QuickStart.md#自定义布局容器)。

**Q: 可以把 FluentUI 组件和原版/其他模组的 widget 混用吗？**

不建议。分层模型、事件坐标系、生命周期都不同：原版 widget 不认识 `markDirty` 惰性布局，点击也可能被对方的事件循环抢先消费，两套坐标系叠放还会出现难以复现的偏移。真要桥接，请把原版内容渲染进自定义组件的 `extractRenderState`，而不是让两棵树平铺互操作。

---

## 相关文档

- [核心概念](developer.CoreConcepts.md) — 链式 API、可见性、字体要求
- [布局容器](developer.Layout.md) — StackPanel / Canvas / EntryRow 规则
- [交互与事件](developer.Interaction.md) — 输入转发、悬停、焦点家族
- [覆盖层](developer.Overlays.md) — 四象限对照与 overlays().push 入口
- [常见使用模式](developer.QuickStart.md#常见使用模式) — 快速开始内的各场景完整示例
- [动画](developer.Animation.md) — Animator 与 8 种缓动函数
- [快速开始](developer.QuickStart.md) — 最小屏幕与 7 个转发方法
- [架构: 交互引擎](../Contributor/contributor.InteractionManager.md) — H0/H1/L1/H3/L3/H5 命中分层与分发优先级
- [架构: 元素系统](../Contributor/contributor.ElementSystem.md) — markDirty 与 pressFlags 内部
