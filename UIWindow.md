# Nested Windows (UIWindow)

`UIWindow` is a `UIWidget`, an `IWindow`, an `IGraphicsDevice` and an `IHost` at
the same time. It opens another window layer inside a UI.

## Quick start

```csharp
var window = new UIWindow(
    parentDevice: gpuModule.Device,
    sampleLayout: rendererModule.ResourceLayout,
    name: "NestedDemo"
)
{
    Position = new Coord2(Vector2.Zero, new Vector2(0.72f, 0.5f)),
    Origin = new Vector2(0.5f, 0.5f),
};

((IWindow)window).Size = new Vector2(300, 220); // logical size

window.Root.AddChild(new UIInput(fontManager) { /* ... */ });
root.AddChild(window);
```

## Three identities

- **Widget** — a leaf in the parent UI tree that composites its swapchain
  material as one quad.
- **Window** — exposes size, focus, events, resize and close to the nested root.
- **Device** — derives a `VirtualGPUDevice` from the parent device; resources
  created by the nested layer belong to the window and are released with it.

## Nested root

- `Root` is outside the parent UI tree. The window lays it out and renders it
  into the swapchain at its logical size.
- Input events are forwarded by the parent; coordinates are converted to the
  window's logical space.
- Focus, mouse hover and touch are forwarded. Touch is delivered as mouse events
  but keeps its `IsTouch` marker, so gesture semantics (e.g. long-press to
  select) are preserved.

## Rendering and throttling

- `BufferCount` — swapchain slots (default 2), must be set before the first draw.
- `ResolutionScale` — material resolution multiplier (`0` follows the parent
  scale automatically).
- `SyncToVerticalBlank` / `RefreshRate` — throttle to the emulated refresh rate.
- Hidden windows (self or an ancestor) drop to 1 fps, driven by
  `UIWindow.TickHiddenWindows()`.

## Events

- Queue cap is `MaxQueuedEvents = 65536`; on overflow the oldest event is dropped.
- `PollEvent(out evt, filter)` pops matching events in rotation.
- Close, resize and focus are raised through `IWindow` events.

## Nested application lifetime

```csharp
await window.RunNested(async (handle, args) =>
{
    Entry.AddFunc(ct => { /* every main-thread tick */ }, 60);
    await Task.Delay(Timeout.Infinite, handle.Token);
});
```

- The handle is created by `Entry.Run`; inside an existing application context it
  is a child handle.
- Disposing the window cancels that handle, stopping only the inner application.
- Must be called while `EntryHandle.Current != null`.
