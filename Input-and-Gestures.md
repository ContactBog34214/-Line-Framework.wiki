# 输入与手势

## 事件流

```
SDL3 事件泵 → SDL3Window → IWindowEvent 队列 / InputManager → 控件
```

- 鼠标、触摸、键盘、文本输入都先经过 `InputManager`；
- `IHost` 负责开关 TextInput / 相对鼠标，并把窗口尺寸与缩放告诉输入层；
- 触摸坐标在转换时从归一化（0..1）换算成窗口逻辑坐标。

## UIInput 手势

| 手势 | 行为 |
| --- | --- |
| 点击（位移 ≤ `ClickSlop`） | 聚焦 + 光标落到点击位置 |
| 未聚焦时拖动 | 平移视图 |
| 已聚焦、鼠标拖动 | 直接拖选 |
| 已聚焦、触摸快速拖动 | 平移视图 |
| 已聚焦、触摸长按后拖动 | 拖选 |
| 滚轮 | 惯性滚动 |
| 松开 | 按拖动速度惯性滑行 |

可调参数：

```csharp
input.ClickSlop = 6f;                 // 点击判定（UI 像素）
input.LongPressMilliseconds = 450;    // 触摸长按阈值
input.LongPressSlop = 10f;            // 长按期间允许的位移
input.PanFriction = 6f;               // 惯性衰减（1/秒）
input.ScrollRate = 40f;               // 一格滚轮的总位移
```

焦点在**抬起时**判定：只有按下到抬起位移很小的点击才会转移焦点，拖动不会抢焦点。

## 惯性：InertialValue

`Line.Framework.Default.Types.InertialValue` 是通用的标量惯性：

```csharp
var value = new InertialValue { Friction = 6.0, MinimumVelocity = 2.0 };

value.Value = 0;
value.Velocity = 600;        // 总位移约为 600/6 = 100
double now = value.Value;    // 读取时按 Stopwatch 时间推进

value.MinValue = 0;          // 触底自动钳位，并清零向外的速度
value.MaxValue = 500;
```

- 解析积分（指数减速），与调用频率无关；
- `Velocity` 可随时读写；`AddVelocity` 叠加冲量；
- `IsMoving` / `Stop()` 用于状态判断与急停；
- 读写加锁，可跨线程。

UIInput 的滚动偏移就是两个 `InertialValue`（X/Y），滚轮注入速度冲量，拖动松手把估计速度交给它。

## 嵌套窗口的触摸

`UIWindow` 把触摸转换成鼠标事件转发给嵌套 UI，同时携带 `IsTouch` 标记。
`InputManager.IsPointerTouch` 与 `UIInput` 的手势判断会识别它，所以嵌套窗口里的触摸同样需要长按才能拖选。

## 自动化验证

`SimpleGame --syntheticInput --noRelativeMouse` 会向 SDL 队列注入鼠标/触摸事件，走完整事件泵链路，但不动系统指针：

- 未聚焦拖动 → 只平移、不抢焦点；
- 点击 → 聚焦；
- 鼠标拖选 / 触摸长按拖选；
- 滚轮惯性、平滑缩放；
- 嵌套窗口鼠标与触摸路径。
