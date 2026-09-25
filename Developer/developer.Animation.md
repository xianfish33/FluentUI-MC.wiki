# 动画

> [← 返回索引](developer.index.md)
>
> **视角**：本文写给要给自己的组件加过渡、悬停高亮、按压反馈的**使用侧开发者**。本文回答了一个 `Animator` 从起动到停住经历了什么、为什么渲染里不调 `get()` 动画就不动、想换缓动感该从哪八项里挑、悬停／按压动画在真实组件里长什么样。

前置：读过[核心概念](developer.CoreConcepts.md)了解链式 API。

---

## Animator 是什么

`Animator` 是一个由 `System.currentTimeMillis()` 驱动的从-到标量插值器：你给它起点、终点、毫秒数和缓动曲线，它随真实时间推进，每帧吐出一个当前值。它不挂在游戏 tick 上——tick 快慢不影响一段 120ms 的动画实际耗时 120ms。

Animator 提供五个对使用者可见的方法：

| 方法 | 作用 |
|------|----------|
| `animate(from, to, ms, easing)` | 从 `from` 插值到 `to`，历时 `ms` 毫秒，按 `easing` 曲线推进；立即开始 |
| `to(target, ms, easing)` | 从**当前值**动画到 `target`——重启动画的便捷写法 |
| `set(v)` | 直接跳到 `v` 并停止动画 |
| `get()` | 取当前值；取值前先推进一步（见下文懒更新） |
| `isRunning()` | 动画是否仍在进行；查询前同样先推进一步 |

**默认缓动是 `Easing.EASE_OUT_CUBIC`**（字段初始化写死在 `Animator` 里）——不传曲线时的观感是"快启动、慢停住"。

---

## 用法：悬停高亮

一个组件维护悬停态，用 `Animator` 把背景色从常态插值到悬停色。

```java
private final Animator hoverAnim = new Animator();

// 在输入回调里（悬停状态翻转时）
hoverAnim.animate(0f, 1f, 120, Easing.EASE_OUT_CUBIC);

// 在渲染里
float t = hoverAnim.get();                       // 每帧取值 = 每帧推进
int color = Colors.lerp(normalColor, hoverColor, t);
```

`animate` 只负责"定下这次动画的起止与曲线"，真正的推进发生在**每次调用 `get()` 时**——`get()` 内部先算 `t = min(1, 已耗时/总时长)`、按缓动算出新值再返回。所以渲染路径里必须每帧取一次值；组件不渲染的那几帧动画也不会自己跑，下一帧取值时按真实流逝的时间一把补齐（时间源是墙钟，不是帧数）。`set(v)` 用于不该有过渡的场合（比如初始化、程序性赋值），它直接落值并停掉在飞的动画。

---

## 懒更新：get() 与 isRunning() 是唯二的推进点

`Animator` 没有自己的更新循环。它只有在 `get()` 或 `isRunning()` 被调用时才检查墙钟、重算插值——这就是**懒更新**。对使用者意味着两件事：

1. **动画依赖调用方每帧 `get()`。** 只 `animate()` 不 `get()`，值永远停在起点；把 `get()` 写在渲染里而渲染被整体跳过（元素不可见、屏幕没重绘），动画就冻结在最后取到的值，恢复渲染时会跳到按真实时间应处的位置。
2. **`isRunning()` 也推进。** 用 `isRunning()` 判断动画是否结束是安全的——调用它同样会把值推进到当前时刻；但它并非无副作用，和 `get()` 一样会修改内部状态。

进度 `t` 的算法是 `t = min(1, (now - startTime) / durationMs)`：到时封顶为 1，把值精确落在终点，然后把运行标志置回停止。时间不足一帧、时长为零以外的边界都由这个 `min` 兜住。

---

## 缓动函数

下表逐项对照 `Easing.java`：`Easing` 恰好八项，没有第九项，表外的枚举名在源码里不存在。缓动取值在文档侧只此一张表——其他文档（含贡献者侧的动画页）链接本表，不另抄出第二张取值不同的表。

| 枚举名 | 曲线行为（一句话） | 适用场景 |
|--------|------------------|----------|
| `LINEAR` | 匀速直进，无加减速 | 进度条、不需要缓动的程序性插值 |
| `EASE_IN_QUAD` | 慢起步，二次方加速离开起点 | 想强调"起势"的进入、按压蓄力 |
| `EASE_OUT_QUAD` | 快起步，二次方减速逼近终点 | 轻量的落位、淡出收尾 |
| `EASE_IN_CUBIC` | 慢起步，三次方加速——比 `EASE_IN_QUAD` 更沉 | 按下反馈（真实 `Button` 的 `bgAnim` 按下用它） |
| `EASE_OUT_CUBIC` | 快起步，三次方减速停住——`Animator` 的默认曲线 | 悬停高亮、开关滑动、通用进出场（最常用） |
| `EASE_OUT_QUINT` | 快起步，五次方强力减速，收尾拖得很长 | 需要"重重落下"感的归位、强调型出场 |
| `EASE_IN_OUT_CUBIC` | 前半慢加速、后半慢减速，中段最快 | 往返移动、折叠展开——两头都要柔的过渡 |
| `EASE_OUT_BACK` | 减速到位且**越过终点再回弹**一次 | 弹出菜单、徽章出现——要一点活泼的过冲感 |

八项按"阶次递进 + 一个回弹特例"组织：`QUAD`／`CUBIC`／`QUINT` 控制减速段的陡度，`IN`／`OUT` 决定慢的一头在起点还是终点，`BACK` 是唯一带过冲的。挑曲线时先问"慢的一头在哪"，再问"要多极端"。

---

## 真实组件里的悬停与按压动画

库内组件把 `Animator` 与 `InteractionManager.hovering`（悬停查询见[交互与事件](developer.Interaction.md)）配对使用，可以直接照抄模式：

- **`Button`**：渲染时查 `hovering`，悬停态翻转驱动 `borderAnim`；按下时 `bgAnim.animate(0, 1, 60, Easing.EASE_IN_CUBIC)` 快速压深，松开时 `bgAnim.animate(1, 0, 100, Easing.EASE_OUT_CUBIC)` 弹回——**按下用慢起步的 `EASE_IN_CUBIC`，松开用慢收尾的 `EASE_OUT_CUBIC`**，一按一放的不对称就来自曲线选择。
- **`ItemView`**：字段 `hoverAnim` 对应悬停透明度（120ms `EASE_OUT_CUBIC`），按压时把值从 1 推到 1.4（60ms `EASE_IN_CUBIC`）做放大反馈，松开再推回（100ms `EASE_OUT_CUBIC`）。
- **`SelectBox`**：同款 `hoverAnim` 字段，悬停进出各 100ms `EASE_OUT_CUBIC`。

共性：动画起动写在输入回调或悬停翻转处，取值写在渲染里，曲线按"进 `IN`、出 `OUT`"配对。

---

## 不变量

1. **时间源与游戏 tick 解耦。** `Animator` 只读取 `System.currentTimeMillis()`，不读 tick、不读帧时长。改时间源（比如换成帧累积、`System.nanoTime()`、游戏内时钟）会波及**所有内置动画组件**——`Button`、`ItemView`、`SelectBox` 及一切自建 `Animator` 的手感一起变；如果你的场景要"暂停游戏时动画也暂停"，现行为做不到，那是另一个机制的事，不应通过修改 `Animator` 默认值来表达这一需求。
2. **懒更新依赖调用方每帧 `get()`。** 没有任何后台线程或全局 tick 负责推进；`animate()` 之后不取值，动画不会产生任何可见变化。写新组件时把 `get()` 放进渲染路径是硬性要求。
3. **进度封顶在 1，终点精确到达。** `t = min(1, elapsed/ms)` 保证动画不会越过终点漂走，也不会因除法超过 1 而把 `apply` 调出定义域（八条曲线的公式都按 `[0,1]` 设计）。
4. **缓动枚举恰好八项。** 八项取值全在上面那张表里；表外的任何枚举名在任何文档与示例里都不得出现——它们在源码里不存在。

### 连带影响

- **改时间源**（`animate`/`update` 里那两处 `System.currentTimeMillis()`）：波及所有内置动画组件与用户自建动画；与游戏 tick 的解耦关系整篇翻转，[动画系统](../Contributor/contributor.Animation.md)的设计论证需要同步修订。
- **改懒更新策略**（比如给 `Animator` 加主动 tick 推进）：波及所有把 `get()` 写在渲染里的组件——同一帧可能被推进两次，动画变快一倍；旧代码"渲染里取一次"的假设会静默失效。
- **改默认缓动**（字段初始化从 `EASE_OUT_CUBIC` 换成别的）：波及所有不显式传曲线的调用点——库里 `to(...)` 与省略曲线的写法观感一起变。
- **往 `Easing` 增删枚举项**：增删后必须同步改本文缓动表；其他文档只链本文的表，不各自维护取值。文档里若出现表外名字，那是该文档自造的——`Easing` 源码里没有它。

---

## 相关文档

- [颜色与工具](developer.Utilities.md) — `Colors.lerp` 四通道插值，颜色动画的取色端
- [交互与事件](developer.Interaction.md) — `InteractionManager.hovering`，悬停翻转动画的触发端
- [UI 组件](developer.Components.md) — 组件内置动画的实际表现
- [动画系统](../Contributor/contributor.Animation.md) — `Animator` 内部实现与设计取舍
