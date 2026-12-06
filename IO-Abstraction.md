# IO Abstraction

The IO contracts in `Line.Framework/IO` describe a window, a host and the input
state, independent of SDL or any other platform layer.

## `IWindow`

Represents one native or nested window: size, position, title, visibility,
fullscreen, focus, cursors and close. State events (`Resized`, `Moved`,
`FocusGained`, `FocusLost`, `CloseRequested`) follow **latest-value** semantics:
consumers should read the current state rather than replay every event.

## `IHost`

What the input/UI layer needs from whatever hosts it — a real window module or a
nested `UIWindow`:

```csharp
public interface IHost
{
    InputManager Input { get; }
    float Scale { get; }          // UI coordinates = window logical coords × Scale
    Vector2 Size { get; }
    bool TextInput { get; set; }
    bool EnableMouseRelative { get; set; }
    event Func<IWindowEvent, Task> OnEvent;
}
```

The event stream is **ordered and lossless** — the opposite of the window state
events. `InputManager` subscribes to it and keeps cursor/key/touch state.

There is deliberately no `OnUpdate` / `OnRender` on `IHost`: input has no fixed
frame rate. Rendering is driven by the renderer module; game logic runs on the
caller's own thread (`AppThread`). Putting update here once forced `UIModule` to
own an update thread that belonged to the user.

## Input events

`Line.Framework/IO/Events` defines `MouseMotionEvent`, `MouseButtonEvent`,
`MouseWheelEvent`, `KeyEvent`, `TextInputEvent`, touch events and device events.
Mouse and button events carry an `IsTouch` flag so a touch converted into a mouse
event still lets `UIInput` apply touch semantics (long-press to select rather
than immediate selection).

## Managers

- `InputManager` (`Manager.cs`) holds `Mouse`, `Keyboard`, `Touch`, cursor
  position and focus state. It also tracks `IsPointerTouch` and `IsTouchActive`.
- `FileManager` handles asset paths.

## SDL layer (in `Line.Framework.Default`)

- `Sdl3EventPump` polls SDL events and converts them with
  `SDL3EventConverter`; finger events are routed with their own window ID and
  normalized coordinates are denormalized to window pixels.
- `SDL3Window` caches window state and marshals native calls onto the window
  thread (`RunOnWindowThread`), because SDL windows are thread-affine.
- `SDL2Window` provides the same `IWindow` surface for platform work where only a
  window is needed.

`UIWindow` implements `IHost` itself, so nested windows receive the same input
contract with coordinates translated into their logical space.
