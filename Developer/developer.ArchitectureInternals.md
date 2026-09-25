# 架构原理（开发者视角）

> [← 返回索引](developer.index.md)

> **视角**：本文写给不想通读源码、但需要知道**框架内部怎么转**的使用侧开发者：树怎么长、脏怎么冒泡、输入怎么进树。本文回答了为什么改一个 `width()` 全树会重排、为什么渲染前要调 `layout()`、一次点击在树里走了哪几道门、浮层和根树谁先拿到事件。

前置：[核心概念](developer.CoreConcepts.md)与[快速开始](developer.QuickStart.md)。

---

## 树与层次

界面由两棵树组成：**根元素树**与**浮层树**。根元素树是一棵 `LayoutElement` 为根的多层结构——`StackPanel`、`FlowPanel` 这类容器通过 `addChild` 挂子元素，子元素再挂孙元素；所有权在 `FluentScreen` 的子类（你写的 Screen 持有 `root` 字段）。浮层树是并列的多根森林，装 Tooltip、右键菜单这类不进根树的浮动物，所有权同样在 Screen（`OverlayManager` 由 Screen 构造），`InteractionManager` 只借引用做路由——完整所有权论证在[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。注意 `FluentScreen` 基类自己**不**持有 root／overlays／interactionManager 三个字段，那是 QuickStart 模板里由你的子类声明的。

每个 `Element` 有位置、尺寸、可见性、z 序和一条指向父节点的回指；容器额外持有子列表。生命周期是一条单向链：

```
创建 → 挂到父节点 → 标记 dirty → 布局测量 → 渲染 → 事件处理
```

1. **创建**：`new Button("text", 120, 24)` 初始化几何与默认属性。
2. **挂到父节点**：`parent.addChild(child)` 设置回指并触发 `markDirty()`。
3. **标记 dirty**：链式 setter（`width()`、`size()`、`margin()` 等）赋值后自动 `markDirty()`，并沿父链一路冒泡到根。
4. **布局测量**：`layout()` 只在脏时执行 `measure()` → `arrange()` → `clearDirty()`（方法名就是 `layout()`，别按别的名字去找重列入口）。
5. **渲染**：`extractRenderState()` 自上而下走树，容器先 `layout()` 再按 z 序画子元素。
6. **事件处理**：输入从 Screen 转发进 `InteractionManager`，再按命中结果落到具体元素的回调——这条路径是下一节"输入如何进树"的主题。

**自界定泛型的链式 API** 使第 3 步的书写更简洁：`Element<T extends Element<T>>` 里每个 setter 返回 `(T) this`，于是 `new Button(...).size(100, 24).action(...)` 一路保持 `Button` 类型；一旦把变量声明成 `Element<?>`，子类方法（如 `action`）就不可见——类型系统由此保证链式调用不会中断。

树与层次讲完，自然的问题是：这些尺寸、位置什么时候真的算出来？答案在下一节——框架不每帧重算，它等一个脏标记。

---

## 脏与布局

**dirty 是一个沿父链冒泡的重算请求。** 任何链式 setter 改了几何或外观就调 `markDirty()`，它把自己置脏并递归让父节点也置脏，直到根；真正干活的只有 `Element.layout()` 一个入口——脏时依次执行 `measure()`（测自身与子代）、`arrange()`（排子代）、`clearDirty()`（清标记），干净时整段跳过。`LayoutElement.layout()` 在自己的三步之后还会对每个子元素递归调 `layout()`，所以根一脏，整条链在下一次渲染前全部重算。

渲染侧的接入点在 `LayoutElement.extractRenderState` 开头：每帧入口先 `layout()`，保证画出来的几何是新的。这就是"惰性布局"——每帧只做一次脏检查，不脏的子树空转一次比较就过。

```java
// 典型写法：改尺寸，等渲染时统一重算
panel.size(400, 300);        // → markDirty() → 置脏并冒泡到根
// 下一次 extractRenderState 进来时，layout() 沿链重算 measure/arrange
```

你不需要手动调 `layout()`；把它写进渲染路径的义务由框架自己的容器承担。需要强制重排时调 `markDirty()` 即可——它就是"请下次重算"的全部语义。反面是绕过 setter 直接写 `width = ...`：字段变了但没人置脏，界面停在旧布局上，这是脏机制唯一防不住的写法。

**与贡献者文档的分工**：脏冒泡与 measure/arrange 的算法细节（含"为什么单点入口"的完整论证）见[布局系统](../Contributor/contributor.LayoutSystem.md)；上面这段是架构纵览，够你在使用侧回答"为什么改了没生效／为什么每帧都在算"，需要改布局引擎时再跳过去。

脏与布局解决了"树长什么样"，下一节回答另一半问题：鼠标点在屏幕上，事件怎么找到树里的那个节点。

---

## 输入如何进树

`FluentScreen.mouseMoved` 一级驱动 `InteractionManager.updateHover`（鼠标一动就刷新悬停归属），其余七个输入方法转发给 `InteractionManager`（转发清单见[快速开始](developer.QuickStart.md)）。`InteractionManager` 收到明确输入后的完整流水线：

1. 右键拦截守卫（`BLOCK_RIGHT`）与捕获路径（`mouseCapture` 优先）；
2. `suspendLevel > 0` 时整体短路——`suspend()`／`resume()` 是使用者冻结路由的开关（语义见[交互与事件](developer.Interaction.md)）；
3. **外部关闭清扫** `dismissOverlaysOutside`（调用点在四个明确输入分发器里，分发前各跑一次）——细节与四象限见[覆盖层与浮动元素](developer.Overlays.md)，本文不展开；
4. **L3 全 UI 命中只算一次**：`topmostAnywhere` 先查浮层树、再查根树，得到的 `hit` 被向下复用——tooltip 消除遍历它、焦点转移也读它。这是一条硬不变量：同一击的多个决策读同一份命中，判定不会分裂。
5. 浮层树按最上层优先的深度优先分发（根逆序、子先于父），`blocksMouse` 且可见且命中的节点吸收未消费事件；
6. 根树分发：容器经 `HitTest.hitOrder` 按 z 序自上而下试消费，第一个返回 `true` 的元素赢，按下簿记写入 `pressOwner`。

命中判定本身是分层的（下表是架构速览，**完整标签表与分发优先级的权威在[交互引擎](../Contributor/contributor.InteractionManager.md)**，本文不自造标签）：

| 标签 | 谁在回答 | 这一层问什么 |
|------|----------|--------------|
| H0 | `Element.rectHit(el, mx, my)` | 点是否落在元素自身的几何矩形内；不可覆写 |
| H1 | `el.shapeHit(mx, my)` | 点是否落在元素的**有效形状**内——唯一可覆写点，默认实现就是 H0 |
| L1 | `Element.isHit(el, mx, my)` | 命中要求**形状命中成立**，并且落在**祖先裁剪范围内**——分发门控、外部关闭、阻断判定共用的统一谓词 |
| H3 | `HitTest.hitOrder / hitPath / topmost` | 单棵树内的搜索：本层全命中、根到最深路径、路径末端 |
| L3 | `topmostAnywhere(mx, my)` | 全 UI 最上层：先浮层树后根树，一次算出向下复用 |
| H5 | `OverlayTree.anyNode(predicate)` | 浮层树上的布尔深度优先组合查询（阻断判定用它表达） |

覆写自定义形状时只覆写 H1 的 `shapeHit`，且只谈形状（开关门限、动画中间态几何），不谈裁剪、不谈树——L1 会自动把你的形状回答与祖先裁剪合成统一谓词，你若在 `shapeHit` 里自己查树或裁剪，就重复且破坏了这层分工（症状与确认方法见[交互与事件](developer.Interaction.md)）。

浮层与根树的关系只留架构级一句：**渲染根按加入顺序父先子后，输入按最上层优先深度优先，两者方向互逆**；`blocksMouse × dismissOnOutsideClick` 四象限、外部关闭只响应明确输入等全部细节见[覆盖层与浮动元素](developer.Overlays.md)——需要改浮层行为时读那一篇，本文不复制其表。

至此三段合起来回答了"框架内部怎么转"：树提供结构，脏标记驱动何时重算，输入流水线决定事件落到哪个节点。下面五条不变量与波及面是改动前必须过目的红线。

---

## 不变量

1. **L3 全 UI 命中一次算出、向下复用**（`topmostAnywhere` 算一次，下游复用）：tooltip 消除与焦点转移读同一份命中结果，不各自重算。改分发顺序或让某个环节绕开 `hit` 重查，会让"看到的悬停"与"点中的目标"判定分裂。
2. **重排只有一个入口**：`Element.layout()` 在 `dirty` 时执行 `measure → arrange → clearDirty`；绕过 setter 直写字段不置脏，界面停在旧布局。全库的重列入口只有这一个方法名（[布局系统](../Contributor/contributor.LayoutSystem.md)同此结论）。
3. **树所有权**：Screen 持有根树与 `OverlayManager`，`InteractionManager` 借引用做路由，不拥有它们——权威在[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。`FluentScreen` 基类不持有 root／overlays／interactionManager 字段。
4. **命中分层不可越级**：组件只覆写 H1 `shapeHit` 且只谈形状；L1 的裁剪合取、H3 以下的树搜索、L3 的跨树优先都由框架完成。完整标签表见[交互引擎](../Contributor/contributor.InteractionManager.md)，本文不自造表外标签。
5. **渲染与输入的浮层遍历方向互逆**：渲染父先子后自下而上盖，输入最上层优先自上而下收。改任何一侧的遍历序而不改另一侧，浮层会出现"看到的在上、点到的在下"的错位。

---

## 改动波及

- **改 `markDirty` 的冒泡或 `layout()` 的执行条件**：波及全 UI 所有组件的重算时机——不脏也重算则每帧白干，漏置脏则界面冻结；[布局系统](../Contributor/contributor.LayoutSystem.md)的不变量同步失效。
- **改 `topmostAnywhere` 的复用点（L3）**：波及 tooltip 消除与焦点转移两个读取方，二者可能对同一击得出不同"最上层"，症状是关不掉 tooltip 或点 A 焦点落 B。
- **改四个输入方法里 `dismissOverlaysOutside` 的调用位置或时机**：波及所有可外关浮层——清扫必须在分发前执行，分发过程中新建的浮层才不会被该次清扫关闭，挪到分发后会误关刚弹出的浮层；调用点清单与四象限见[覆盖层与浮动元素](developer.Overlays.md)。
- **改浮层渲染或分发的遍历序**：波及所有多层叠加的浮层（菜单上的子菜单、菜单里的 tooltip），与不变量 5 互为镜像，必须两侧同改。
- **改 `HitTest` 的候选过滤或 `isHit` 的裁剪链**：波及滚动容器内外的一切命中——症状是裁剪外误点、滚动区外的元素收事件；这是[交互引擎](../Contributor/contributor.InteractionManager.md)与[布局系统](../Contributor/contributor.LayoutSystem.md)的交界，改动前先读两篇的不变量节。

---

## 相关文档

- [交互与事件](developer.Interaction.md) — 使用侧怎么响应输入（悬停查询、回调清单、suspend、focusFamily）
- [覆盖层与浮动元素](developer.Overlays.md) — 四象限与外部关闭
- [布局系统](../Contributor/contributor.LayoutSystem.md) — 脏与 measure/arrange 的算法
- [交互引擎](../Contributor/contributor.InteractionManager.md) — 分发流水线与命中链完整表
- [根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md) — 两棵树的所有权归属
- [覆盖层系统](../Contributor/contributor.OverlaySystem.md) — 浮层树内部实现
