# Input Handlers

`InputManager` (core, `Line.Framework/IO/Manager.cs`) only dispatches events.
All input capabilities come from registered `InputHandler`s.

## Quick start

```csharp
// mount the handlers you need (order = dispatch order)
inputModule.Input.RegisterHandler(new MouseHandler());
inputModule.Input.RegisterHandler(new KeyboardHandler());
inputModule.Input.RegisterHandler(new TouchHandler());

// query a handler instance
if (inputModule.Input.TryGetHandler<MouseHandler>(out var mouse))
    bool pressed = mouse.IsMouseButtonDown(MouseButton.Left);

// observe events
inputModule.Input.RawEvent += e => { /* all events after handler dispatch */ };
mouse.CursorDown += c => { /* pointer down */ };
```

`InputModule { AutoMountDefaultHandlers = true }` mounts the mouse / keyboard /
touch handlers for you; the default is `false` (explicit capability set).

## Contract

`InputHandler` declares:

| Member | Meaning |
| --- | --- |
| `Group` | registration key; one handler per group (defaults to the concrete type) |
| `EventTypes` | abstract `IWindowEvent` types this handler consumes |
| `RawEventTypes` | raw native event types (`UnknownEvent.Native`) this handler consumes |
| `Handle(IWindowEvent)` | process one event; return `true` when consumed |

Dispatch rules:

- Events are offered to handlers in **registration order**; the first handler
  returning `true` consumes the event and stops the chain.
- `InputManager.RawEvent` fires **after** handler dispatch for every event, so
  subscribers observe the already-updated state.
- Unconsumed events are reported through `InputManager.OnUnknown`.
- `InputManager.RegisterHandler` rejects a duplicate `Group` with
  `InvalidOperationException`.

## Built-in handlers (`Line.Framework.Default/IO/Input`)

| Handler | Capabilities | Events |
| --- | --- | --- |
| `MouseHandler` | cursor position, buttons, wheel | `MouseDown/MouseUp/MouseWheel/MouseMove`, `CursorDown/CursorMove/CursorUp` |
| `KeyboardHandler` | key state, text input | `KeyDown/KeyUp/TextInput` |
| `TouchHandler` | active touches (`Touches`) | `FingerDown/FingerUp/FingerMove`, `CursorDown/CursorMove/CursorUp` |
| `ChildUIInputHandler` | forwards child UI events | used by containers |
| `UIHandlers` (`UIMouseHandler`, `UITouchHandler`, …) | per-widget events inside `UIInputManager` | cursor events routed by the UI input tree (see [UI Input Tree](UI-Input-Tree)) |

## Writing a custom handler

```csharp
public sealed class MyHandler : InputHandler
{
    public override IReadOnlyList<Type> EventTypes => [typeof(MouseDownEvent)];
    public override IReadOnlyList<Type> RawEventTypes => [/* native types you parse */];

    public override bool Handle(IWindowEvent evt)
    {
        if (evt is MouseDownEvent down)
        {
            // ... update your own state ...
            return true; // consumed
        }
        return false;
    }
}

inputModule.Input.RegisterHandler(new MyHandler());
```

Handlers keep their own parsed state; consumers fetch them with
`manager.TryGetHandler<T>(out var h)` / `manager.GetHandler<T>()`.

## LegacyInputManager facade

`LegacyInputManager` (`InputModule.Legacy` / `IHost.Input`) wraps an
`InputManager` and forwards the old API to its handlers:

- `Mouse` / `IsMouseButtonDown` / `MouseDown` / `MouseUp` / `MouseWheel` /
  `MouseMove` → `MouseHandler`
- `Keyboard` / `IsKeyDown` / `KeyDown` / `KeyUp` / `TextInput` → `KeyboardHandler`
- `Touch` / `FingerDown` / `FingerUp` / `FingerMove` → `TouchHandler`
- `CursorDown` / `CursorMove` / `CursorUp` / `CursorPosition` → mouse or touch
  handler (subscribes lazily)

No handler mounted → that member throws `NotSupportedException`. The facade also
exposes `Manager` (the underlying `InputManager`) and forwards `RawEvent`.

## Events and hosts

- `InputModule` pumps the window event stream into `InputModule.Input` on its own
  thread (`InputEventThread`); `InputModule.Input.Host` is the `IHost` used for
  scale / window size / relative-mouse mode.
- `InputModule.Scale` (written by `UIModule.Scale`) is the window → UI coordinate
  factor.
