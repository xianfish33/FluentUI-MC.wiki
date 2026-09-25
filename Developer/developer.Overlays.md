# 覆盖层与浮动元素

> [← 返回索引](developer.index.md)

> **视角**：本文写给要在自己屏幕里弹出下拉、右键菜单、对话框、提示气泡的**使用侧开发者**。本文回答了一块浮层推上去之后到底挡不挡鼠标、点外面关不关，由哪两个标志决定；`overlays().push` 的各个入口把默认值定成了什么；为什么鼠标悬停扫过浮层外部它却不关。

前置：读过 [快速开始](developer.QuickStart.md) 并持有 `interactionManager` 字段。

---

## 覆盖层是什么

覆盖层（Overlay）是推入一棵独立**浮层树**的元素，它与屏幕的根元素树并列存在：根树是 `FluentScreen` 子类自己创建并持有的那棵 `LayoutElement`，浮层树则由 Screen 持有的 `OverlayManager` 封装（`InteractionManager` 只借引用做路由，不拥有它）。推入浮层不改变元素在根树里的位置——`Tooltip`、`ContextMenu`、`Dialog` 这类东西本来就不是根树的子节点。

浮层树是一片**多根森林**（`OverlayTree`）：每个根是一块独立浮层，后推入的根渲染在上。视觉堆叠与输入优先是同一件事的两面：

- **渲染**按加入顺序走：根先画、后加入的盖在先加入的上面，每个根内部父节点先画、子节点后画；
- **输入**按最上层优先的深度优先搜索走：最后推入的根最先拿到事件。

这两个方向互逆——渲染自下而上盖，输入自上而下收（`OverlayManager.renderOverlay` 的实现注释）。浮层树的结构与遍历细节见[覆盖层系统](../Contributor/contributor.OverlaySystem.md)。

---

## 推入浮层：push API

理解了上面的概念后，API 就是把元素送进这片森林的入口。有两个入口面：组件内部通常走 `OverlayElement.pushToActiveManager`（见下一节基类）；手动推入则经 `InteractionManager.active.overlays()` 取借用引用，再调 `OverlayManager` 的 `push`／`remove`。所有权与访问路径如下：

```text
组件 (Tooltip / SelectDropdown / AutoCompleteBox / OverlayElement)
  │  经 InteractionManager.active.overlays() 取借用引用
  ▼
OverlayManager          ← 所有权：Screen；增删入口 push/remove；渲染入口 renderOverlay
  ▼
 OverlayTree             ← 纯数据结构：多根森林、索引、遍历算法

InteractionManager      ← 仅输入路由：分发 / 清扫 / 命中（overlays.tree().…）
                           不提供浮层推入／移除转发
```

`overlays()` 返回 Screen 持有的浮层管理器（借用引用）——浮层的推入／移除经此访问，`InteractionManager` 本类不代持；Screen 与 `OverlayManager` 的构造归属见[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。

### 手动推入：overlays().push

下面的代码是几种典型推法；每种得到的两个标志（`blocksMouse`、`dismissOnOutsideClick`）写在代码后面：

```java
OverlayManager overlays = InteractionManager.active.overlays();

// ① 单参：最常用的推法
overlays.push(menu);

// ② 全参、无锚点：自己指定幕布，外部关闭保持默认
overlays.push(menu, /* anchor */ null, /* blocksMouse */ true, /* dismissOnOutsideClick */ true);

// ③ 全参：两个标志都显式
overlays.push(menu, /* anchor */ null, /* blocksMouse */ true, /* dismissOnOutsideClick */ false);

// 移除：连子树一起摘掉
overlays.remove(menu);
```

单参 `push(el)` 的默认是 anchor=`null`、`blocksMouse=false`、`dismissOnOutsideClick=true`，结果是**点击穿透（blocksMouse=false）＋外部点击关闭（dismissOnOutsideClick=true）**。全参 `push(el, anchor, blocksMouse, dismissOnOutsideClick)` 把四个参数一次给全；无锚点时 `anchor` 传 `null`，推为新根。`remove(el)` 摘除该浮层及其整棵子树。

### Manager 与树侧的默认值对照

`OverlayManager` 的单参与全参 push 转发到 `OverlayTree` 的对应重载，两边的默认值以源码为准，对齐如下：

| 入口 | 签名 | anchor | blocksMouse | dismissOnOutsideClick |
|------|------|--------|-------------|------------------------|
| Manager 单参 | `overlays.push(el)` | `null`（新根） | `false` | `true` |
| Manager 全参 | `overlays.push(el, anchor, blocksMouse, dismiss)` | 传入值 | 传入值 | 传入值 |
| 树单参 | `tree.push(child)` | `null`（新根） | `false` | `true` |
| 树双参 | `tree.push(child, anchor)` | 传入值 | `false` | `true` |
| 树三参 | `tree.push(child, anchor, blocksMouse)` | 传入值 | 传入值 | `true` |
| 树全参 | `tree.push(child, anchor, blocksMouse, dismiss)` | 传入值 | 传入值 | 传入值 |

Manager 单参与全参（`anchor` 传 `null`）落在同一格：新根、穿透、外关。树侧第二参是锚点 `anchor`（类型 `OverlayNode`）而不是 `blocksMouse`（类型 `boolean`），读签名即可分辨；Manager 全参把两个标志放在后两位，调用方也不会和锚点混淆。

### OverlayElement 基类的自挂载

浮层元素通常继承 `OverlayElement`，它自带一个 `dismissOnOutsideClick` 字段（**默认 `true`**）。子类在自己的 `show()` 里调 `pushToActiveManager(blocksMouse)`，基类取出 `overlays()` 后执行 `push(this, null, blocksMouse, dismissOnOutsideClick)`——幕布由调用方传、外部关闭由字段决定。真实组件的取值：`Tooltip` 经 `overlays().push(current, null, false, false)` 推入（穿透且不外关，靠悬停丢失关闭）；`ContextMenu` 用 `pushToActiveManager(true)`（幕布＋字段默认的外关）；`MessageFlyout` 用 `pushToActiveManager(false)`（穿透＋外关）；`SelectDropdown`、`AutoCompleteBox` 经 `overlays().push(...)` 单参推入（穿透＋外关）。

---

## 四象限：blocksMouse × dismissOnOutsideClick

一块浮层推入后的行为完全由这两个布尔标志决定。全库四象限的取值集中在下表，其他文档只做概述并链接到此、不另立取值表；它们若出现缺维或取值不同的变体，是没有同步本表的旧写法。

| | **dismissOnOutsideClick = true**（外部明确输入时关闭） | **dismissOnOutsideClick = false**（留驻） |
|---|---|---|
| **blocksMouse = false**（点击穿透到下层浮层／根树） | **穿透＋外关。** 下层仍能收到点击，同时浮层自己在外部点击时关闭。**这是所有默认推入的落点**（`overlays().push` 单参、树单参／双参、`OverlayElement` 字段默认）。典型：下拉面板、自动补全、消息条——用户点别处它既不挡路又自己消失。 | **穿透＋留驻。** 点击照常落到下层，浮层不动，除非自己代码移除它。典型：`Tooltip`（靠悬停丢失关闭，不靠点击）；不想被外部点击关掉的被动浮层。与默认值的关系：dismiss 默认是 `true`，要留驻必须显式传 `false`（如 `Tooltip` 的全参推法）。 |
| **blocksMouse = true**（幕布式挡住） | **幕布＋外关。** 落在它命中区域上的事件被吸收、不再穿透，点到它外面则关闭。**`push(el, null, true, true)` 的落点**。典型：右键菜单——挡着下层，点空白收起。 | **幕布＋留驻。** 挡住下层输入，点外面也不关，只能靠自带的关闭按钮或代码移除。典型：模态对话框（自带关闭按钮）；需要用户显式确认的弹窗。两个标志都要显式传（全参 `push(el, null, true, false)`）。 |

**四格速记**：横读看"挡不挡"，纵读看"关不关"。默认永远落在左上格（穿透＋外关）——单参推入与树侧少参重载都在往这个格子收敛；想离开这个格子就必须显式传参。

---

## 外部关闭怎么触发

一块 `dismissOnOutsideClick=true` 的浮层开着时，用户在它子树之外做出的明确输入（点击、松开、拖拽、滚轮）会让它关闭。`InteractionManager` 的四个明确输入分发器——点击（`mouseClicked`）、释放（`mouseReleased`）、拖拽（`mouseDragged`）、滚轮（`mouseScrolled`）——在分发**之前**调用同一个私有方法 `dismissOverlaysOutside`。它对每棵根浮层做一次深度优先遍历：跳过不可见的节点；若光标落在该节点的子树内则跳过（`subtreeHit`）；若该节点的 `dismissOnOutsideClick` 为 `false` 也跳过；剩下的节点收到一次 `onOutsideInteraction()` 调用——`OverlayElement` 的默认实现就是 `close()`。清扫跑在分发之前，所以分发过程中新诞生的浮层在清扫时还不存在，天然免疫本次外部关闭。清扫的粒度是"子树是否在光标下"：光标压在任一后代上，祖先也被视为在光标下，不会被子浮层的悬停误关。

**悬停不会触发外部关闭。** 鼠标移入、移出、移动扫过浮层外部，浮层不会因此关闭——这是刻意设计。`Element.onOutsideInteraction` 的 javadoc 写明它是"明确输入专属，悬停不触发"，只响应点击、松开、拖拽、滚轮这四类明确输入。所以 `Tooltip` 才需要另一套机制（悬停丢失时由组件自己移除）；如果你的浮层只靠悬停进出就想关闭，它不会动。要确认这一点，在 `InteractionManager` 里查 `dismissOverlaysOutside` 的调用点——它们分别位于四个明确输入分发器内，而 `updateHover`（悬停路径）里没有任何调用。

---

## 锚点与同类替换

`push` 的锚点参数决定新浮层挂在浮层树的哪个位置：锚点为 `null` 时新浮层成为新的根（渲染最上层）；锚点非空且与新元素**运行时类不同**时，新浮层挂为锚点的子节点；锚点非空且**运行时类相同**时发生**同类替换**——新浮层继承锚点已有的全部子节点并占据锚点在树中的槽位，于是"在同一种浮层上重新推一块同类型浮层"会就地替换而不是叠罗汉，嵌套子浮层（比如开在菜单上的子菜单、菜单里的 tooltip）得以保留。

这段行为的完整算法（节点字段、替换时的索引维护、重推即移动）见[覆盖层系统](../Contributor/contributor.OverlaySystem.md)；本文到此为止——使用侧只需要记住"同类推同类会继承子节点占槽"这一条，需要改树结构时再跳过去。

---

## 示例：推一块会自己关的下拉面板

示例是一个继承 `OverlayElement` 的面板：用默认字段（外关开启）＋幕布推入，关闭时从树上摘掉。

```java
public class MyPanel extends OverlayElement<MyPanel> {
    public void show() {
        // 基类经 overlays() 全参推入：blocksMouse=true（幕布），dismiss 取字段默认 true
        pushToActiveManager(/* blocksMouse */ true);
    }
    @Override public void close() {
        super.close();               // 隐藏 + open=false + 清陈旧 pressOwner
        removeFromActiveManager();   // 再从浮层树摘掉（ContextMenu 同款写法）
    }
}
```

该浮层落在四象限的**幕布＋外关**格——点在它身上不穿透，点在它外面会触发 `onOutsideInteraction → close()` 关闭自身。把 `pushToActiveManager(true)` 改成 `pushToActiveManager(false)` 后，浮层变为穿透＋外关，下层按钮在其下方仍可点击；若要让浮层在点击外部时不关闭，构造后调 `.dismissOnOutsideClick(false)`（基类推入时读该字段）。`removeFromActiveManager` 必须调，否则 `close()` 只隐藏节点、节点仍留在树中（隐藏节点不参与命中与阻断，但仍接收 `tick` 调用）。

---

## 不变量

1. **外部关闭只响应明确输入。** 点击、松开、拖拽、滚轮四类输入会触发外部关闭清扫；悬停（移入／移出／移动）永远不触发。改动 `dismissOverlaysOutside` 的调用点或给悬停路径加调用，都直接违反这条不变量。
2. **块判定与命中判定都要求浮层可见。** 幕布阻断（`isMouseBlocked` 与分发守卫）在判定 `blocksMouse` 前先检查 `element.isVisible()`（分发条件与阻断查询都是 `isVisible()` 与 `blocksMouse` 的与条件）。因此**隐藏的幕布不再挡鼠标**——`close()` 只把 `visible` 置 `false` 的浮层，即使节点还在树里、`blocksMouse=true`，鼠标也会穿透它。验证方式：把一块 `blocksMouse=true` 的浮层 `visible(false)` 后再查 `isMouseBlocked`，应返回 `false`。
3. **默认组合永远是穿透＋外关。** `overlays().push` 单参与树侧的少参重载都把 `dismissOnOutsideClick` 钉在 `true`；`blocksMouse` 只有显式传入才为 `true`。任何一版源码里出现"默认不外关"的推入入口都是回归。
4. **浮层树所有权在 Screen。** `OverlayManager` 由 Screen 构造并持有，`InteractionManager` 只借引用做路由（分发／清扫／命中遍历），不管理生命周期——`overlays()` 是借用不是自持，推入与移除都发生在 Manager 上。所有权的完整论证在[根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md)。

---

## 改动波及

- **改 push 重载的默认值**（任何一个少参重载里写死的 `false`/`true`）：波及全库所有按旧默认推入的弹层——下拉、补全、消息条、右键菜单的行为一起翻转，而且调用方大多感知不到自己依赖了默认值。改之前先把本文四象限表与全部调用点过一遍。
- **改 `dismissOverlaysOutside` 的调用点**（增删那四行、或把它挪到分发之后）：波及所有可外关浮层——要么全部关不掉，要么在分发过程中新建的浮层会被随后的外部关闭判定立刻关掉；悬停路径若被加进调用点，违反不变量 1。
- **改 `isVisible` 在块判定中的位置**（把可见性检查从幕布条件里去掉）：波及所有"隐藏但未摘除"的浮层，它们会重新挡住下层输入，`close()` 只隐藏的组件（如依赖 `close()` 语义的 `OverlayElement` 子类）全部变成不可见却仍挡鼠标的幕布。
- **改同类替换分支**：波及所有依赖"重推同类型即替换"的组件（子菜单、菜单内 tooltip 的挂载点）；架构级的正确性论证在[覆盖层系统](../Contributor/contributor.OverlaySystem.md)，改动须同步那一篇。

---

## 相关文档

- [交互与事件](developer.Interaction.md) — 组件侧怎么查询悬停、怎么覆写输入回调
- [快速开始](developer.QuickStart.md) — Screen 的七个输入转发方法
- [UI 组件](developer.Components.md) — Tooltip、ContextMenu、MessageFlyout 的具体用法
- [覆盖层系统](../Contributor/contributor.OverlaySystem.md) — 浮层树内部实现（节点、同类替换、渲染遍历）
- [根树与层级系统](../Contributor/contributor.RootTreeAndLayers.md) — 树的所有权归属
