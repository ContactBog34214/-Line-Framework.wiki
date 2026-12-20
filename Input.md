# Input

Input is split into layers:

```
SDL3 event pump (WindowModule / InputModule thread)
  └── InputManager            core: handlers registered by group, dispatch + RawEvent
        ├── MouseHandler / KeyboardHandler / TouchHandler / (custom handlers)
        └── UIInputManager      per-widget input tree (attached to the root container)
              └── widget UIInputManager → children …
```

Parts of the system:

- [Input Handlers](Input-Handlers) — the modular `InputManager` / `InputHandler` dispatch
  chain, the built-in mouse / keyboard / touch handlers, and the `LegacyInputManager`
  facade.
- [UI Input Tree](UI-Input-Tree) — per-widget `UIInputManager`, `UIWidgetInput`,
  root input wiring, click-to-focus and `UIInput` gestures.

## Quick start

Mount `InputModule` after `WindowModule` (and before `UIModule`):

```csharp
app.AddModule(new WindowModule(...));        // SDL3WindowModule
app.AddModule(new InputModule { AutoMountDefaultHandlers = true });
app.AddModule(new UIModule());               // its root container connects to InputModule.Input
```

`AutoMountDefaultHandlers` defaults to `false`: register only the handlers you need.

```csharp
inputModule.Input.RegisterHandler(new MouseHandler());
inputModule.Input.RegisterHandler(new KeyboardHandler());
inputModule.Input.RegisterHandler(new TouchHandler());
```

Read state or subscribe to events:

```csharp
var input = inputModule.Legacy;              // IInputRoot facade (also IHost.Input)
Vector2 cursor = input.CursorPosition;
input.CursorDown += c => { /* pointer down */ };

// Modular API (same underlying state):
inputModule.Input.RawEvent += e => { /* every event, after handler dispatch */ };
inputModule.Input.TryGetHandler<MouseHandler>(out var mouse);
bool down = mouse.IsMouseButtonDown(MouseButton.Left);
```

- `inputModule.Legacy` forwards to the handlers registered on `InputModule.Input`.
  Calling a facade member whose handler is not mounted throws `NotSupportedException`
  instead of silently doing nothing.
- UI widgets do not touch `InputManager` directly: each widget gets its own
  `UIInputManager`, descending from the root container's manager
  (see [UI Input Tree](UI-Input-Tree)).
- A root container can be fed by a different source via
  `UIRootContainer.SourceIM` / `ConnectInput(...)` (see [UI Input Tree](UI-Input-Tree)).

## Known gaps

- Multi-finger gestures and pinch zoom are not implemented.
- Relative-mouse mode accumulates cursor deltas; synthetic tests need
  `--noRelativeMouse`.
