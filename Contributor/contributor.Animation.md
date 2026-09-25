# 动画系统

> [← 返回索引](contributor.index.md)
>
> **视角**：本文写给要给组件加动效、或想改动画机制本身的贡献者——`Animator` 的时间源、懒更新与每帧取值是本文的机制范围，曲线取值表不在其中。本文回答了动画时间从哪来、为什么渲染里不调 `get()` 动画就不动、增删 `Easing` 成员会破坏哪些组件、改时间源会波及哪些持有者。

---

## Animator 的机制

`Animator` 是一个从-到插值器（全框架共享的极小实现），一次 `animate` 调用记录起止值、起始时间与时长，之后由调用方读取进度。

```java
Animator anim = new Animator();
anim.animate(fromValue, toValue, 150, Easing.EASE_OUT_CUBIC); // 启动
float v = anim.get();      // 渲染时读取：内部懒推进并返回当前值
boolean running = anim.isRunning(); // 同样触发懒推进
```

### 时间源：墙钟毫秒

`Animator` 用 `System.currentTimeMillis()` 记录 `startTime` 并计算 `t = min(1, 已过毫秒 / 时长)`——**进度按真实时间走，与游戏 tick 频率解耦**。

这个设计保证客户端帧率或 TPS 波动时动画仍按声明的毫秒数完成，不会因掉帧变慢、也不会因高 TPS 变快。也因此 `Animator` 无法靠暂停 tick 来暂停动画；需要「暂停」效果时调用 `set(v)` 将值固定（同时停止 running）。动画时长不对时先查时间源而不是 tick——`animate` 传的是毫秒墙钟时长。

### 懒更新：只有读取才推进

`Animator` 没有后台线程、也不挂在任何 tick 上——**`get()` 和 `isRunning()` 是仅有的两个会调用内部 `update()` 的入口**。

组件若声明了 `Animator` 字段却没在渲染路径里读 `get()`，值就原地不动、停留在上一次读取时的状态，下一次读取时再按墙钟一次性补齐进度。由此产生的表象是：启动动画后隔了很久才第一次 `get()`，会直接看到值已处于动画终点——这不是动画未启动，而是时长早已耗尽；断点或日志打在 `get()` 上即可确认，如果从未被调用，说明动画未进入渲染路径。

`animate(from, to, ms, e)` 每次调用都重置 `value = from` 并刷新起始时间（打断进行中的动画、从头开始）；`to(target, ms, e)` 则以**当前值**为起点接力到目标（适合 hover 反向回弹）；`set(v)` 直接赋值并令 `running = false`。进度完成时 `running` 自动归 false，`get()` 停在终点值。

Easing 字段的默认值是 `Easing.EASE_OUT_CUBIC`，但实际生效的曲线由每次 `animate`/`to` 传入的参数决定。`Easing` 枚举现有 8 项，**完整取值表见 [Developer: 动画](../Developer/developer.Animation.md)**。

---

## 悬停 / 按下动画写在哪里

悬停、按下动画**不集中在任何交互引擎里**，而是各组件自己的 `Animator` 字段在绘制时驱动：

- [`Button`](../../src/client/java/xianfish/fluentui/client/ui/component/Button.java) 持有 `borderAnim`、`bgAnim`，在 `extractRenderState` 中轮询悬停状态，状态变化时对它们 `animate`/`set`，再用 `get()` 的进度做 `Colors.lerp` 插值边框与底色。
- [`ItemView`](../../src/client/java/xianfish/fluentui/client/ui/component/ItemView.java) 持有 `hoverAnim`，同样在绘制时按悬停状态 `animate(0,1,120,EASE_OUT_CUBIC)`，进度驱动物品图标缩放。

**给组件加 hover 动效的正确姿势**：仿照上面两个类，把 `Animator` 声明为组件字段，在状态变化处 `animate`/`to`，在 `extractRenderState` 里 `get()`——而不是把动画逻辑塞进输入分发层。

---

## 不变量

- **`Animator` 不是线程安全的**：它没有任何同步，全部字段假定只在客户端渲染线程读写。不要从异步任务里启动或读取动画。
- **调用方必须每帧 `get()`**：动画没有自驱动能力；组件把 `Animator` 藏起来不读，动画就不会走。新组件引入 `Animator` 字段时，必须保证它出现在 `extractRenderState` 的读取路径上。
- **组件内 `Animator` 字段的生命周期与组件实例一致**：字段随组件创建、随组件被 Screen 弃用而不再被读取；不要把 `Animator` 提升为静态字段——那会让动画状态跨 Screen 泄漏，上一个界面的残余进度会污染下一个界面。
- **不要给 `Animator` 加 tick 驱动或线程**：懒更新 + 墙钟是当前所有组件动画的共同假设，改成自动推进会让「读取才生效」的语义全面失效。

### 连带影响

- **改时间源**（例如换成 tick 计数、`System.nanoTime()` 或游戏时间）会波及所有持有 `Animator` 字段的组件——至少包括 `Button`、`ItemView`、`Toggle`、`Slider`、`SelectDropdown`、`AutoCompleteBox`（下拉高度动画）——它们的动画时长语义会一起变。
- **改 `update()` 的进度公式**（钳制方式、完成条件）会波及每一个在渲染路径调 `get()` 的组件。
- **增删 `Easing` 枚举成员**是编译期破坏性改动：所有显式引用该常量的组件都要跟着改；曲线取值表见 [Developer: 动画](../Developer/developer.Animation.md)，改枚举时同步那一份。

## 相关文档

- [工具类](contributor.Utilities.md) — `Colors.lerp` 消费 `Animator.get()` 的进度做颜色动画
- [Developer: 动画](../Developer/developer.Animation.md) — 缓动曲线权威取值表与使用教程
- [交互引擎](contributor.InteractionManager.md) — 事件如何路由到组件（动画本身不在其中）
