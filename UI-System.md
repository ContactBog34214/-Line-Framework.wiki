# UI System

The UI is a tree of `UIContainer`s. A container is both a widget and the boundary
for layout, clipping and composition of its children.

## Building a tree

```csharp
var root = new UIContainer { Name = "root" };

root.AddChild(new UIBox
{
    Position = new Coord2(Vector2.Zero, Vector2.One), // fill the parent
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

- `Children` order is draw order.
- `Position` / `Size` are `Coord2`: `Offset` is in pixels, `Scale` is a fraction
  of the parent container size.
- `Origin` selects which point of the widget `Position` refers to; `Anchor` is
  the rotation pivot.
- `TouchMode` is `None` (not hit-testable), `Children` (only children are
  hit-testable, the default for containers) or `All`.

## Layout pipeline

Containers can run layout items over their children before drawing:

```csharp
container.LayoutPipeline.Add(new VerticalStackItem
{
    Padding = 12,
    Spacing = 10,
});
```

A `PipelineItem<LayoutContext>` only adjusts slots such as `view.Rect`; it does
not draw anything.

## Content caching

Widget vertices are cached. The cache is rebuilt when `ContentVersion` changes or
when `Refresh` / `InvalidateContent()` is requested.

Opacity and rotation are applied at composition time and do **not** invalidate
the content cache, so fades and spin animations are cheap.

## Focus and hit testing

- `GetWidgetAt(point)` returns the widget under a screen point.
- `FocusAt(point)` moves focus on click.
- `Focus` exposes the current focus chain.
- Mouse and touch both feed the same `InputManager` and focus logic.

## Next

- [Clipping](Clipping)
- [ShaderContainer](ShaderContainer)
- [Nested Windows](UIWindow)
