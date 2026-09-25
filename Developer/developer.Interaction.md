# 交互与事件

> [← 返回索引](developer.index.md)

> **视角**：本文写给要**在自己组件里响应输入**的使用侧开发者：怎么查悬停、覆写哪个回调、怎么临时冻结路由、怎么让弹出菜单不算"点外面"。本文回答了悬停该调哪个方法、七个输入回调各自默认返回什么、`suspend()` 对使用者意味着什么、`focusFamily` 解决什么问题、覆写错了方法会有什么症状。

前置：[快速开始](developer.QuickStart.md)（会转发七个输入方法）与[核心概念](developer.CoreConcepts.md)。

---

## 先分清两件事：怎么转发，怎么响应

**转发**由 Screen 层完成：`FluentScreen` 基类只自动处理 `mouseMoved`（鼠标一动就刷新悬停归属），**其余七个输入方法必须由你的 Screen 子类转发给 `InteractionManager`**——这七个方法的完整清单与逐条写法见同目录[快速开始](developer.QuickStart.md)的「七个输入转发方法」小节，照抄即可，本文不重列。漏转发任何一个的症状是对应输入进不了树（滚动没反应、键盘不进输入框）；核对方式是对照那一页数 Screen 覆写了几个方法。不要在 Screen 的方法体里加入自定义逻辑，路由统一走 `InteractionManager`。

**响应**由组件实现：覆写元素自己的回调、查询悬停、管理焦点——这是本文余下的内容。

---

## 悬停检测

组件判断"鼠标是否在我身上"的唯一正道是静态方法 `InteractionManager.hovering(el, mx, my)`，源码里没有第二个悬停查询入口。

```java
// 在渲染或点击回调里
boolean hovered = InteractionManager.hovering(this, mx, my);
```

`hovering` 在有活动管理器时走全 UI 最上层仲裁（浮层优先、可见性与裁剪都算），保证"被别的浮层盖住时我不算悬停"；无活动管理器（如单测）回退到裸矩形，不崩。不要用 `rectHit` 自己判——裸矩形不看遮挡、不看浮层优先级，下拉面板开着时底下的按钮会"以为"自己还悬停。核对处是 `hovering` 的实现：有活动管理器才进 `isHover` 仲裁，`active == null` 时才回退裸矩形；仲裁细节见[交互引擎](../Contributor/contributor.InteractionManager.md)。

库内组件全部用它：`Button`、`ItemView`、`SelectBox`、`Slider`、`ListView`、`TextBox` 等的悬停分支都是 `InteractionManager.hovering(this, mx, my)`（各组件渲染或回调里的原句）。

---

## Element 回调清单

组件响应输入的挂钩全在 `Element`，默认行为如下——覆写你想消费的那个，不碰其他的：

| 回调 | 签名要点 | 默认行为 |
|------|----------|----------|
| `mouseClicked(mx, my, btn)` | 返回 `true` 表示消费 | 返回 `false`（不消费） |
| `mouseReleased(mx, my, btn)` | 返回 `true` 表示消费 | 返回 `false` |
| `mouseDragged(mx, my, btn, dx, dy)` | 返回 `true` 表示消费 | 返回 `false` |
| `mouseScrolled(mx, my, ha, va)` | 返回 `true` 表示消费 | 返回 `false` |
| `mouseEntered(mx, my)` | 悬停进入 | 空 |
| `mouseMoved(mx, my)` | 悬停内移动 | 空 |
| `mouseExited()` | 悬停离开 | 空 |
| `onOutsideInteraction()` | 明确输入落在浮层外时由管理器调用 | 空（`OverlayElement` 覆写为 `close()`，见[覆盖层与浮动元素](developer.Overlays.md)） |

**消费语义**：同一层里按 z 序自上而下逐个试，第一个把 `mouseClicked` 返回 `true` 的元素赢，事件不再下放；全返回 `false` 才轮到更下层。所以"返回 `true`"不只是记账，它**挡住了后面的兄弟**。

三个悬停回调（Entered/Moved/Exited）是空方法不是布尔——它们由管理器在悬停归属翻转时主动调用（`updateHover` 驱动），你只覆写动作，不用担心消费语义。

---

## suspend() / resume()：使用者视角的路由冻结

`InteractionManager.suspend()` 把挂起计数加一，`resume()` 减一（不低于零），`isSuspended()` 报告计数是否大于零。**挂起计数大于零时，输入分发的各个入口整体短路**——点击、释放、拖拽、滚轮、键盘都会立刻返回，不进树、不触发外部关闭清扫、不动焦点。

对使用者来说，`suspend()` 提供一个全局屏蔽输入的开关：打开全屏模态确认框、播放接管输入的过场、或在根因排查中临时屏蔽全部 UI 输入时，调用 `suspend()` 进入屏蔽、调用 `resume()` 退出屏蔽。调用要**成对**——`resume()` 不会把计数减到负，但漏掉一次 `resume()` 会使分发永久挂起，排查时先用 `isSuspended()` 查看计数。

挂起期间悬停归属照常更新：`updateHover` 不是分发入口，被暂停的只有"明确输入"这条主干。核对落在两处：四个鼠标分发器开头的 `if (suspendLevel > 0) return ...` 短路句，以及 `updateHover`。

---

## focusFamily：弹出的自己人不算"点外面"

焦点的取得与失去由点击链的焦点转移算法统一裁定：点中可聚焦元素则领焦，点到聚焦元素（及其家族）之外则失焦。**输入框弹出的右键菜单、候选下拉是"点中也不算失焦"的特例**——它们命中的不是输入框本身，若按裸规则会把正在编辑的框弄丢焦点。`focusFamily` 就是登记这类自己人的名册：

```java
// 输入框弹出菜单时
inputBox.addFocusFamily(contextMenu);      // 登记：点它，我仍算境内
// 菜单关闭时对称摘除，避免泄漏已关闭浮层的引用
inputBox.removeFocusFamily(contextMenu);
```

判定入口是 `isInFocusFamily(hit)`——命中自己或名册里任一成员都算境内，点空地恒为境外；集合按**同一性**（identity）比较，登记的就是那个实例本身。焦点转移读的是 L3 全 UI 命中那一份结果（管理器一次算出向下复用，见[架构原理](developer.ArchitectureInternals.md)），所以菜单开着时点菜单，命中落在家族内，输入框不失焦；`isInFocusFamily` 里的 `hit == this || focusFamily.contains(hit)` 就是全部规则，别无分支。

---

## 覆写错方法：症状与确认

最容易踩的两种覆写错误，面向使用者记在这里：

**症状 A：把逻辑写进 `shapeHit` 却在谈树或裁剪。** `shapeHit`（H1）是唯一可覆写点，但它只判定该点是否落在自身形状内——裁剪由 L1 `isHit` 统一合取，树搜索由 `HitTest` 完成。你在 `shapeHit` 里自己遍历祖先、自己查浮层，症状是：滚动容器裁剪外的区域误命中（你绕过了裁剪合取）、或浮层盖住时底下元素仍报命中（你绕过了 L1 统一谓词）。核对处是 `shapeHit` 的 javadoc：其中限定覆写只涉及形状、不涉及裁剪与树；覆写体里出现的 `getParent`、`isMouseWithinClipBounds`、`OverlayTree` 字样逐个删掉，只留几何判断，再对症状复测。

**症状 B：该用 `hovering` 却缓存自己一份悬停状态。** 自己在 `mouseClicked` 里翻一个 `hovered = true`、又在别处置 `false`，与管理器的仲裁脱钩后：浮层盖住时旧状态残留（按钮一直显示高亮）、或 `mouseExited` 漏调后永远收不回。自查入口是全局搜索自己的 `boolean hovered` 字段：凡手维护的都换成每帧 `InteractionManager.hovering(this, mx, my)` 的即时查询——库内组件（`Button`、`ItemView` 等）无一例外都是这么写的。

---

## 焦点与键盘（速览）

焦点自动管理：点中 `FocusableElement` 领焦，点到家族外失焦，键盘与 IME 分发给当前焦点目标。判断"是否有文本框正在收字"（全局热键抑制常用）：

```java
boolean typing = InteractionManager.active != null
        && InteractionManager.active.hasFocusedTextInput();
```

`FluentScreen.isTextInputFocused()` 封装了同一判断。键盘回调 `keyPressed` / `charTyped` / `preeditUpdated` 的默认返回 `false`，输入框类组件覆写它们消费按键——转发仍由 Screen 层的七个方法负责（见[快速开始](developer.QuickStart.md)）。

---

## 不变量

1. **悬停查询只有一个入口**：组件侧唯一正道是 `InteractionManager.hovering`，源码中没有第二个查询入口。手维护悬停状态或用裸矩形自判，都破坏"管理器统一仲裁遮挡与浮层优先"的性质。
2. **`shapeHit` 只谈形状**：裁剪、树、浮层一概不碰，由 L1 与树搜索统一合成；违反则分发门控、外部关闭、阻断判定三个读同一谓词的地方同时出错。
3. **挂起计数必须成对**：`suspend()` 与 `resume()` 配对，计数归零前所有明确输入入口短路；悬停路径不在此列。
4. **分发与命中链的算法不在本文**：标签表（H0/H1/L1/H3/H5、L3 等）与优先级的权威在[交互引擎](../Contributor/contributor.InteractionManager.md)；本文任何表述与那一篇冲突时以那一篇为准。
5. **转发七件套归[快速开始](developer.QuickStart.md)**：Screen 层的转发清单只此一处；本文只解释转发之后发生的事。

---

## 改动波及

- **覆写 `shapeHit` 时谈树或裁剪**：波及分发门控、外部关闭、阻断判定——三处共用 L1 谓词，一处被污染全错；症状见上文 A。
- **手缓存悬停代替 `hovering`**：波及一切遮挡场景（浮层盖压、裁剪区外），症状见上文 B；确认方式是把字段查询换成即时 `hovering` 后复测盖压场景。
- **漏覆写某个输入回调**（默认 `false` 不消费）：波及该输入的下层兄弟——事件被放行给更下层，表现为"我明明在最上面却点到了底下"；对照[快速开始](developer.QuickStart.md)的七件套与本页回调清单核对。
- **`suspend()` 漏 `resume()`**：波及整个屏幕的输入（全部入口短路），排查先看 `isSuspended()`。
- **`focusFamily` 只加不摘**：泄漏已关闭浮层的引用，且旧菜单实例仍在名册里——新实例点中时命中不匹配，输入框莫名失焦；确认方式是在关闭路径搜 `removeFocusFamily` 是否对称存在。

---

## 相关文档

- [快速开始](developer.QuickStart.md) — 七个输入转发方法的完整模板
- [核心概念](developer.CoreConcepts.md) — 链式 API 与元素层次
- [覆盖层与浮动元素](developer.Overlays.md) — 四象限、外部关闭、`onOutsideInteraction`
- [架构原理](developer.ArchitectureInternals.md) — 输入进树的架构纵览
- [交互引擎](../Contributor/contributor.InteractionManager.md) — 分发流水线与命中链标签表
