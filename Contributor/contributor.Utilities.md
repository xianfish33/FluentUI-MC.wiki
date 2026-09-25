# 工具类

> [← 返回索引](contributor.index.md)
>
> **视角**：向框架贡献代码的开发者——你写组件、调渲染或做颜色动画时，需要知道框架里两套颜色工具的分工与边界。本文回答了 `Colors` 和 `UIRenderUtil` 各自提供什么、`lerp`/`darken`/`alpha` 在边界输入下行为如何、改动这些方法会波及谁。

前置：了解 [元素系统](contributor.ElementSystem.md) 中 Element 的渲染流程。

---

## Colors：组件配色的静态工具类

`Colors` 是一个不可实例化的静态工具类（`final` + 私有构造），为组件提供不依赖渲染上下文的 ARGB 颜色计算与常用语义色常量。颜色一律以 `int`（ARGB，最高字节为 alpha）表示——这一点全框架通用。

### `lerp(a, b, t)`：四通道线性插值

`Colors.lerp` 对 alpha、R、G、B 四个通道分别做线性插值（`Math.round` 取整），`t = 0` 返回 `a`，`t = 1` 返回 `b`。

- **边界**：`lerp` **不钳制 `t`**。`t` 超出 `[0, 1]` 时插值结果经 `& 0xFF` 掩码写回——越界值不是饱和截断，而是**回绕**（例如算出 256 会变成 0）。需要钳制语义时在调用方自己夹紧，或改用 `darken`（它内部先钳 `t`）。
- **何时用**：组件做悬停色、按下色、主题过渡色时，把当前色与目标色交给 `lerp`，进度由 `Animator.get()` 提供。

### `darken(color, t)`：向黑加深

`Colors.darken` 先把 `t` 钳到 `[0, 1]`，再执行 `lerp(color, 0xFF000000, t)`，即把颜色向**不透明黑**插值；`t` 越大颜色越深。

- **已知疑惑点（以代码为准）**：`darken` 的 javadoc 写着「向黑色加深（保留透明度不变）」，但实现把整个颜色（**含 alpha 通道**）向 `0xFF000000` 插值——**对半透明颜色调用 `darken` 后，alpha 实际会升高（更不透明）**，`t = 1` 时完全不透明。依赖「半透明保持不变」的调用方请先确认输入是否带透明度，或在调用后自行写回原 alpha。

### 常用颜色常量

组件默认配色优先引用这些语义常量，避免在各组件里散落 ARGB 字面量：

| 常量 | 值 | 含义 |
|------|-----|------|
| `Colors.WHITE` | `0xFFFFFFFF` | 不透明白 |
| `Colors.WHITE_50` | `0x80FFFFFF` | 50% 白（前景淡字） |
| `Colors.WHITE_20` | `0x33FFFFFF` | 20% 白（分隔线弱化） |
| `Colors.BLACK_50` | `0x80000000` | 50% 黑（遮罩） |
| `Colors.BLACK_75` | `0xC0000000` | 75% 黑（重遮罩） |
| `Colors.BLUE` | `0xFF3B82F6` | 强调蓝（Fluent 主色） |
| `Colors.BLUE_50` | `0x803B82F6` | 50% 强调蓝（选中底色） |
| `Colors.BLUE_DARK` | `0xFF1D4ED8` | 深强调蓝（按下态） |
| `Colors.GRAY_30` | `0x4D808080` | 30% 灰（禁用描边） |
| `Colors.GRAY_50` | `0x80808080` | 50% 灰（禁用文字） |

---

## UIRenderUtil：渲染期遮罩与叠色工具

`UIRenderUtil` 同样是 `final` + 私有构造的静态类，服务渲染期最常见的**临时压低透明度**与**近似色叠层**需求，并带渲染遮罩常用常量。

### `alpha(color, alpha)`：按系数缩放透明度

`UIRenderUtil.alpha` 把颜色**已有的 alpha 乘以系数 `alpha`**（四舍五入后写回），RGB 不变。

- **边界**：这是**乘性缩放**，不是「绝对设置为 alpha」——对 `0xFFFFFFFF` 传 `0.5f` 得到 50% 白，对本身只有 50% alpha 的颜色再传 `0.5f` 会降到约 25%。`alpha` 超过 `1` 或为负时结果同样经写回高位字节截断，调用方应自行保证落在 `[0, 1]`。
- **何时用**：禁用态整体压暗、滚动时渐隐头部等「在现有颜色上再淡一点」的场景。

### `lerpColor(from, to, t)`：四通道插值

`UIRenderUtil.lerpColor` 与 `Colors.lerp` 一样对四通道做 `Math.round` 线性插值，**功能等价（重复 API）**。

- **分工建议**：新代码统一用 `Colors.lerp`——它位于 `Colors`，与语义常量、`darken` 在同一处，颜色语义更集中；`lerpColor` 供既有渲染调用使用。两者的差异仅为归属类不同，数学行为一致。

### 常用遮罩常量

这些常量供遮罩层、悬浮底、高亮底直接取用，避免渲染代码里重复拼 alpha：

| 常量 | 值 | 用途 |
|------|-----|------|
| `UIRenderUtil.COLOR_BLACK_SEMI` | `0x80000000` | 半透明黑遮罩（模态底） |
| `UIRenderUtil.COLOR_BLACK_75` | `0xC0000000` | 75% 黑遮罩 |
| `UIRenderUtil.COLOR_BLACK_50` | `0x80000000` | 50% 黑遮罩（与 `COLOR_BLACK_SEMI` 同值） |
| `UIRenderUtil.COLOR_BLACK_25` | `0x40000000` | 25% 黑遮罩（悬停底） |
| `UIRenderUtil.COLOR_BLACK_12` | `0x1F000000` | 12% 黑遮罩（弱悬停底） |
| `UIRenderUtil.COLOR_BLUE_ACCENT` | `0xFF3B82F6` | 强调蓝（焦点环/指示条） |
| `UIRenderUtil.COLOR_BLUE_ACCENT_SEMI` | `0x803B82F6` | 半透明强调蓝 |
| `UIRenderUtil.COLOR_BLUE_DARK` | `0xFF1D4ED8` | 深强调蓝（按下） |
| `UIRenderUtil.COLOR_BLUE_LIGHT` | `0xFF60A5FA` | 亮强调蓝 |
| `UIRenderUtil.COLOR_BLUE_HOVER` | `0xFF2563EB` | 悬停强调蓝 |
| `UIRenderUtil.COLOR_WHITE` | `0xFFFFFFFF` | 不透明白 |
| `UIRenderUtil.COLOR_WHITE_SEMI` | `0x80FFFFFF` | 半透明白 |

---

## 不变量

- **`Colors` 与 `UIRenderUtil` 必须保持可静态调用**：两者都是 `final` + 私有构造的纯函数/常量容器，不得引入实例状态或渲染上下文依赖——组件在 `measure`/`extractRenderState` 任何阶段调用它们都必须得到相同结果。
- **颜色一律 `int` ARGB**：不要改成 record 或 float[4] 之类的返回类型，全框架的 `fill`/`border`/插值调用点都以 `int` 为契约。
- **不要顺带修改 `darken` 的 alpha 行为**：javadoc 与实现不一致是已知问题；若要改语义（真的保留 alpha），属于行为变更，需先排查所有 `darken` 调用方（见下）并同步更新注释与本文。

### 连带影响

- **改 `Colors.lerp` 签名**（增参、换类型）会波及至少 6 处调用：`Button`、`ItemView`、`SelectBox`、`Toggle` 等组件的颜色过渡都在直接调用它。
- **改 `darken` 的钳制或 alpha 行为**会波及所有用它做按下/禁用色的组件——半透明输入的颜色会跟着变。
- **改 `UIRenderUtil.alpha` 的乘性语义**（比如改成绝对赋值）会波及所有禁用压暗、渐隐类渲染调用。
- **改任一常量的值**会同时改变引用该常量的全部组件观感；换值前先 grep 引用点。

## 相关文档

- [动画系统](contributor.Animation.md) — `Animator.get()` 的进度喂给 `Colors.lerp` 即得到颜色动画
- [元素系统](contributor.ElementSystem.md) — Element 基类与渲染约定（颜色工具本身不在 Element 里，就在本文对应的两个类中）
