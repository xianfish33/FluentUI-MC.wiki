# 颜色与工具

> [← 返回索引](developer.index.md)
>
> **视角**：本文写给要在组件里做配色、渐变、遮罩的**使用侧开发者**：什么时候拿 `Colors`、什么时候拿 `UIRenderUtil`、每个常量与方法的真实行为是什么。本文回答了 `lerp` 到底插几个通道、`darken` 对半透明色做了什么（含一处注释与实现不一致的已知疑惑）、`alpha()` 是覆盖还是缩放、两套常量怎么选。

前置：[核心概念](developer.CoreConcepts.md)。

---

## 什么时候用 Colors，什么时候用 UIRenderUtil

两个类都在 `xianfish.fluentui.client.ui.util` 包，职责按"算色"与"渲染配菜"分：

- **`Colors` 是颜色数学库**：语义调色板常量（白、黑、蓝、灰及其透明变体）＋ 两个插值/变暗函数。凡是"在两个颜色之间过渡""往黑压一档"这类纯计算，用它。
- **`UIRenderUtil` 是渲染工具类**：遮罩/强调色常量（`COLOR_` 前缀）＋ 按比例缩放 alpha 的 `alpha()` ＋ 四通道 `lerpColor()`。凡是"给现成颜色乘一层透明度""渲染层常用的半透明黑"这类渲染配菜，用它。

**选择口诀**：写业务配色、动画取色 → `Colors`；写遮罩、压暗、渲染辅助 → `UIRenderUtil`。两者都有四通道插值（`Colors.lerp` 与 `UIRenderUtil.lerpColor` 行为一致），随便用哪个都对；新代码建议统一走 `Colors.lerp`，少记一个名字。

---

## Colors

### 常量（Colors.java 全文核对）

| 常量 | 值 | 含义 |
|------|----|------|
| `WHITE` | `0xFFFFFFFF` | 不透明白 |
| `WHITE_50` | `0x80FFFFFF` | 50% 白 |
| `WHITE_20` | `0x33FFFFFF` | 20% 白 |
| `BLACK_50` | `0x80000000` | 50% 黑（标准遮罩） |
| `BLACK_75` | `0xC0000000` | 75% 黑（深遮罩） |
| `BLUE` | `0xFF3B82F6` | 主题蓝（与 `UIRenderUtil.COLOR_BLUE_ACCENT` 同值） |
| `BLUE_50` | `0x803B82F6` | 50% 主题蓝 |
| `BLUE_DARK` | `0xFF1D4ED8` | 深蓝（与 `COLOR_BLUE_DARK` 同值） |
| `GRAY_30` | `0x4D808080` | 30% 灰 |
| `GRAY_50` | `0x80808080` | 50% 灰 |

选择建议：界面语义色（"这是主题蓝""这是标准遮罩"）按上表名字取；需要 `COLOR_` 系的悬停蓝、浅蓝等渲染专用色，去 `UIRenderUtil` 常量表拿。

### lerp：四通道含 alpha

```java
// 两色之间的匀速插值——渐变、悬停高亮、动画取色都用它
int blended = Colors.lerp(colorA, colorB, t);   // t ∈ [0,1]，越界由调用方自控
```

`Colors.lerp(a, b, t)` 把 **ARGB 四个通道各自线性插值再拼回**——红、绿、蓝之外，**alpha 也插**。所以从不透明色插到透明色，中间帧的透明度是渐变的，不会整段跳变。`t` 不在函数内钳制，传 `0.5f` 得中点，传负数或大于 1 由你的上层逻辑负责。

### darken：向不透明黑插值

```java
int darker = Colors.darken(color, 0.3f);   // t=0 原样，t=1 纯不透明黑
```

`darken(color, t)` 先把 `t` 钳到 `[0, 1]`，然后执行 `lerp(color, 0xFF000000, t)`——朝**不透明**的纯黑 `0xFF000000` 插值。

拿一个**带透明度**的色（alpha 不是 0xFF）调 `darken` 时，`t` 钳 0–1 后走向 `0xFF000000` 插值，由于 `lerp` 四通道都插，alpha 也从原值朝 255 走——半透明黑压暗后会**变得更不透明**。方法头注释写的是"向黑色加深（**保留透明度不变**）"，与实现不符，属已知的注释失真；想要"只压 RGB、锁死 alpha"的语义，现有 `darken` 不提供，需要自己 mask 或用别的写法。验证很直接：`darken(0x80000000, 1f)` 返回 `0xFF000000`（alpha 从 0x80 变 0xFF），与注释字面矛盾——以代码行为为准写文档与调用，机制细节与注释实现差异的深挖在[工具类](../Contributor/contributor.Utilities.md)。

---

## UIRenderUtil

### 常量（UIRenderUtil.java 全文核对）

| 常量 | 值 | 含义 |
|------|----|------|
| `COLOR_BLACK_SEMI` | `0x80000000` | 半透明黑（与 `Colors.BLACK_50` 同值） |
| `COLOR_BLACK_75` | `0xC0000000` | 75% 黑（与 `Colors.BLACK_75` 同值） |
| `COLOR_BLACK_50` | `0x80000000` | 50% 黑（与 `SEMI` 同值，两个名字一个数） |
| `COLOR_BLACK_25` | `0x40000000` | 25% 黑（浅遮罩） |
| `COLOR_BLACK_12` | `0x1F000000` | ~12% 黑（极浅压暗） |
| `COLOR_BLUE_ACCENT` | `0xFF3B82F6` | 主题蓝（与 `Colors.BLUE` 同值） |
| `COLOR_BLUE_ACCENT_SEMI` | `0x803B82F6` | 半透明主题蓝（与 `Colors.BLUE_50` 同值） |
| `COLOR_BLUE_DARK` | `0xFF1D4ED8` | 深蓝（与 `Colors.BLUE_DARK` 同值） |
| `COLOR_BLUE_LIGHT` | `0xFF60A5FA` | 浅蓝（仅此表有） |
| `COLOR_BLUE_HOVER` | `0xFF2563EB` | 悬停蓝（仅此表有） |
| `COLOR_WHITE` | `0xFFFFFFFF` | 不透明白（与 `Colors.WHITE` 同值） |
| `COLOR_WHITE_SEMI` | `0x80FFFFFF` | 半透明白（与 `Colors.WHITE_50` 同值） |

选择建议：遮罩梯度（12/25/50/75）与悬停/浅蓝这类**渲染态**色从这里取；与 `Colors` 同值的条目两边随便用，但别在两处写**不同**的数——同名语义以本表与 `Colors.java` 当前源码为准。

### alpha：按比例缩放，不是设值

```java
// 给现成颜色乘一层透明度——淡出、遮罩渐隐用它
int semi = UIRenderUtil.alpha(0xFF3B82F6, 0.5f);   // 不透明蓝 → alpha 变 0x80
```

`alpha(color, factor)` 把颜色**当前的 alpha 乘以 `factor`** 再写回，RGB 不动。对不透明色，`0.5f` 得半透明；对**已经半透明**的色，是"再乘一层"（`0.5` 的一半是 `0.25`），不是"设成 50%"——想要设定语义请自己算好 factor 或直接换常量。方法参数名叫 `alpha` 容易被读成"设为该 alpha"，按乘法理解才对——`alpha()` 的实现体里就是 `Math.round(alpha * ((color >> 24) & 0xFF))`，确是乘积；工具类机制的更多细节见[工具类](../Contributor/contributor.Utilities.md)。

### lerpColor：四通道插值

`lerpColor(from, to, t)` 与 `Colors.lerp` 行为一致：ARGB 四通道各自插值拼回（内部 `lerpComponent` 就是 `round(a + (b-a)*t)`）。新代码用 `Colors.lerp`；若你改了其中一处的通道算法，**另一处必须同改**，否则两篇文档与运行时会出现互相矛盾的插值结果。

---

## 不变量

1. **`lerp` 与 `lerpColor` 都是四通道含 alpha**。任何"只插 RGB"的改法都破坏颜色动画的透明度渐变。
2. **`darken` 的行为按代码不按注释**：`t` 钳 0–1、向 `0xFF000000` 四通道 lerp，半透明输入 alpha 会变大；注释"保留透明度不变"与实现不一致是**已知疑惑**，调用方若需锁 alpha 必须自己处理。
3. **`alpha()` 是乘法缩放**，对半透明输入是叠乘不是设值。
4. **两篇常量真值同源**：本页两张表逐行核对过 `Colors.java` 与 `UIRenderUtil.java` 全文；[工具类](../Contributor/contributor.Utilities.md)的机制深挖可各留真值表，但取值不得与本页矛盾，改源码常量时两篇同步。

### 连带影响

- **改 `Colors.lerp` 的通道数或拼装顺序**：波及所有颜色动画（`developer.Animation.md` 的示例、`Button`/`ItemView` 的悬停插值、一切 `lerp(normal, hover, t)` 调用点）——透明渐变会变跳变或错位。
- **改 `darken` 的目标色或钳制**：波及所有压暗调用；若把目标从 `0xFF000000` 改成保留 alpha 的写法，注释与实现的已知疑惑消失，但既有依赖"压暗同时变实"的视觉要复测。
- **改任一常量字面值**：波及该常量的全部引用组件；同值双名（如 `BLACK_50` 与 `COLOR_BLACK_SEMI`）只改一边会造成两处遮罩深浅不一致——改时全库搜十六进制值。
- **改 `alpha()` 的乘法语义**：波及淡出/遮罩叠乘的组件，把乘法改成设值会让半透明输入的叠乘效果消失。
- **只改 `lerp` 或只改 `lerpColor`**：两套插值行为分裂，组件按用的工具分帮——两边必须同改（不变量 4）。

---

## 相关文档

- [动画](developer.Animation.md) — `Animator` 与 `Colors.lerp` 配对做颜色动画
- [核心概念](developer.CoreConcepts.md) — 链式 API 与元素层次
- [工具类](../Contributor/contributor.Utilities.md) — 工具类机制与注释实现差异的深挖（常量真值与本页同源核对）
