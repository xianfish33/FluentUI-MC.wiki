# 常见问题（贡献者）

> [← 返回索引](contributor.index.md)

> **视角**：本文写给正在读框架源码、准备改代码的贡献者，按真实提问顺序分组排布。本文回答了交互、布局、覆盖层、组件四类高频疑问的一句话答案，以及每类问题该去哪一篇文档深挖。

前置：[元素系统](contributor.ElementSystem.md) 是多数问题的背景。

---

## 交互类

这组问题的答案几乎都收敛到交互引擎一篇。

**Q: 元素的命中检测是怎么分层的？**

**A:** 分层规则、各层职责与「哪一层可以覆盖」的完整表在 [交互引擎](contributor.InteractionManager.md)，本文不复制。需要判断「该覆盖哪个方法」时直接去查那张表。

**Q: `mouseClicked` 的事件路由按什么顺序走？**

**A:** 固定优先级清单（谁先拿到事件、何时算消费）以 [交互引擎](contributor.InteractionManager.md) 为准。排查点击未送达时按那篇的顺序查。

**Q: `pressFlags` 是什么？为什么 Slider 要那一串标志？**

**A:** `pressFlags` 是按下期间控制事件去向的位标志，其定义、逐项含义与 Slider 的组合示例都在 [元素系统](contributor.ElementSystem.md)。

---

## 布局类

**Q: 惰性布局和立即布局差在哪，为什么框架选惰性？**

**A:** 链式 setter 只调 `markDirty()` 把脏标记向上传播，真正的 `measure`/`arrange` 推迟到渲染前的 `layout()` 一次性完成——连续改多个属性只算一遍，避免中间态。完整机制、脏标记传播路径与容器行为见 [布局系统](contributor.LayoutSystem.md)。

---

## 覆盖层类

**Q: OverlayTree 的「多根森林」是什么意思？**

**A:** 每个覆盖层元素都是独立的根，根按加入顺序向上堆叠，新推入的同类节点会替换旧节点——结构与遍历细节见 [覆盖层系统](contributor.OverlaySystem.md)。

**Q: 什么是四象限？**

**A:** 四象限是覆盖层交互的划分模型，讲解见 [Developer: 覆盖层](../Developer/developer.Overlays.md)。

**Q: `overlays().push` 的几个重载分别什么意思？**

**A:** 推浮层统一经 `InteractionManager.overlays()` 取 Screen 持有的 OverlayManager：`push(el)` 用默认值**不挡鼠标 + 点外部自动关闭**（anchor 为 null）；要指定两个标志就用全参形式 `push(el, null, blocksMouse, dismissOnOutsideClick)`；移除走 `overlays().remove(el)`。语义与选择指南见 [Developer: 覆盖层](../Developer/developer.Overlays.md)。

---

## 组件类

**Q: 如何添加一个新的 UI 组件？**

**A:** 见 [常见实现模式: 添加新组件](contributor.CommonPatterns.md#添加新组件)——完整步骤见这篇。

**Q: 为什么 Screen 是元素的单一所有者？root/overlays/interactionManager 该由谁持有？**

**A:** 所有权模型（谁构造、谁持有、InteractionManager 为什么不拥有覆盖层）的权威在 [根树与层级系统](contributor.RootTreeAndLayers.md)。

**Q: 为什么要用自界定泛型 `Element<T extends Element<T>>`？**

**A:** 它让链式 setter 返回具体子类型——`new Button(...).size(100, 24)` 仍能接着调 `.action(...)` 而不丢类型。定义与完整讨论见 [元素系统](contributor.ElementSystem.md)。

**Q: `visible(false)` 和 `setEnabled(false)` 是一回事吗？**

**A:** 不是。`visible(false)` 隐藏整个子树——既不渲染也不参与命中，子元素跟着消失；`setEnabled(false)` 只作用于该组件本身，它照常渲染（按钮画成灰色），但不再消费鼠标事件，点击会落到下层元素。要「移除交互但保留在画面上」用 `setEnabled`，要「彻底不出现」用 `visible(false)`。

**Q: `removeFromParent()` 和 `setParent()` 有什么区别？**

**A:** `setParent()` 只改元素身上的父回指，不把元素从父容器的子列表里摘走——那是框架内部簿记用的；`removeFromParent()` 会把本元素从父容器的 `children` 中真正移除。元素要从布局宿主迁去浮层树时应调 `removeFromParent()`，让旧宿主彻底放手，详见 [元素系统](contributor.ElementSystem.md)。

**Q: 为什么我一创建 ItemView 就崩溃？**

**A:** 因为 ItemView 要读取所属 ItemStack——**创建该组件的屏幕必须运行在游戏内**（进世界或至少游戏实例已就绪），在主菜单或游戏外构造它会拿不到 ItemStack 而直接炸。确认方式：把构造代码放到你实际 `setScreen` 的时机，或先判 `Minecraft.getInstance().level != null`。

**Q: TextBox 能撤销多少步？**

**A:** 撤销栈上限是 **50** 条记录（`MAX_UNDO = 50`），继续编辑会挤出最旧的记录；`AutoCompleteBox` 用的是同一个上限值。

**Q: AutoCompleteBox 的下拉什么时候弹出、最多显示多少条？**

**A:** 下拉**只在过滤出结果时**打开——空查询或零命中都会保持关闭；过滤渲染上限是 **20** 条，下拉面板最大高度 `MAX_DD_H = 150` 像素，超出部分滚动查看。

---

## 文档约定

- **本文不养表**：命中分层、事件优先级、pressFlags、Screen 所有权、四象限这类成表内容一律链接，不在 FAQ 复制——这是本文的去重不变量，改文档时不要把表抄回来。
- **链接只写文件名、不锚行号**：被链的专篇（[交互引擎](contributor.InteractionManager.md)、[元素系统](contributor.ElementSystem.md)、[根树与层级系统](contributor.RootTreeAndLayers.md) 等）内容更新时，本文链接无需跟着改；但若某篇改名或职责转移，本文所有对应链接要一起换。

## 相关文档

- [交互引擎](contributor.InteractionManager.md) — 命中分层、事件优先级、pressFlags 的权威
- [元素系统](contributor.ElementSystem.md) — Element 基类与自界定泛型
- [根树与层级系统](contributor.RootTreeAndLayers.md) — Screen 所有权模型
- [覆盖层系统](contributor.OverlaySystem.md) — OverlayTree 结构
- [布局系统](contributor.LayoutSystem.md) — 惰性布局机制
- [常见实现模式](contributor.CommonPatterns.md) — 添加组件完整步骤
- [Developer: 覆盖层](../Developer/developer.Overlays.md) — 四象限与 overlays().push 用法
- [Developer: 常见问题](../Developer/developer.FAQ.md) — 使用框架时的常见问题
