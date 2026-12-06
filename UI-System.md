# UI 系统

核心是 `UIContainer`：容器既是控件，也是子项的布局 / 裁剪 / 合成边界。

## 基本结构

```csharp
var root = new UIContainer { Name = "root" };

root.AddChild(new UIBox
{
    Position = new Coord2(Vector2.Zero, Vector2.One), // 铺满父容器
    Size = new Coord2(Vector2.Zero, Vector2.One),
    TouchMode = TouchMode.None,
});

root.AddChild(new UIText(fontManager)
{
    Text = "Hello",
    Position = new Coord2(new Vector2(40, 40), Vector2.Zero),
    Size = new Coord2(new Vector2(400, 80), Vector2.Zero),
});
```

- `Children` 的顺序就是绘制顺序；
- `Position` / `Size` 是 `Coord2`：`Offset` 为绝对像素，`Scale` 为父容器尺寸的百分比；
- `Origin` 决定 `Position` 指向自身矩形的哪个点，`Anchor` 是旋转支点；
- `TouchMode`：`None`（不参与命中）、`Children`（只有子项可命中，容器默认）、`All`。

## 布局管线

容器可以在 `LayoutPipeline` 里挂 `PipelineItem<LayoutContext>`，在每轮布局中对子项矩形做最后调整：

```csharp
container.LayoutPipeline.Add(new VerticalStackItem { Padding = 12, Spacing = 10 });
```

管线项只改 `view.Rect` 之类的槽位，不负责绘制。

## 内容缓存

控件的顶点会被缓存，`ContentVersion` 变化或显式 `Refresh` / `InvalidateContent()` 时才重建。
透明度、旋转不进入内容缓存，所以淡入淡出和旋转动画不会触发重新排版或字形重建。

## 裁剪

`UIClipItem` 是布局管线项，负责把裁剪矩形写进子项的 view：

```csharp
new UIClipItem(container)
{
    Position = new DynamicValue<Coord2>(new Coord2(new Vector2(20, 20), Vector2.Zero)),
    Size = new DynamicValue<Coord2>(new Coord2(new Vector2(300, 200), Vector2.Zero)),
};
```

语义：

- 矩形定义在**拥有该 `UIClipItem` 的容器**的局部显示空间；
- 多层裁剪在屏幕空间求交（凸多边形，不限于矩形）；
- 容器自身的内容、普通叶子、子容器、`ShaderContainer` 都会继承祖级裁剪；
- 容器自己的裁剪随容器旋转（局部空间），祖先的裁剪相对祖先固定（屏幕空间）。

离线容器（`ShaderContainer`）的材质 pass 只使用容器自身裁剪；祖级裁剪应用在合成 quad 上，避免旋转时每帧重裁材质。

## 焦点与命中

- `GetWidgetAt(point)` 查询指针位置上的控件；
- `FocusAt(point)` 在点击时转移焦点；
- `Focus` 给出当前焦点链；
- 触摸与鼠标都通过 `InputManager` 汇总后进入同一套焦点逻辑。
