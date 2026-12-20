# UI System

The UI is a tree of `UIContainer`s. A container is both a widget and the boundary
for layout, clipping and composition of its children.

## Root container

A UI tree is rooted at a `UIRootContainer : UIContainer` rather than a plain
`UIContainer`. It adds what only a root needs:

- `SourceIM`: which `InputManager` feeds the root input tree (`null` = host's
  default, i.e. `InputModule.Input`); setting it reconnects input delivery.
- `ConnectInput(...)` / `DisconnectInput()` / `IngressScale`: wire the root
  `UIInputManager` to an input source.
- `RequestFocus(point)` / `TryConsumeFocusRequest(out point)`: focus request
  queue written by the input thread, consumed by the render thread.

`UIModule.Root` is a ready-made root. You can also create your own and pass it to
`UIRendererModule.Render(root, swapchain)` — see [UI Rendering](UI-Renderer).

```csharp
var root = new UIRootContainer { Name = "root" };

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

- [Text](Text)
- [UI Rendering](UI-Renderer)
- [Clipping](Clipping)
- [ShaderContainer](ShaderContainer)
- [Nested Windows](UIWindow)
