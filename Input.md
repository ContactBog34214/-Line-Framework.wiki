# Input

Input is split into three layers:

```
SDL3 event pump (WindowModule / InputModule thread)
  └── InputManager            core: handlers registered by group, dispatch + RawEvent
        ├── MouseHandler / KeyboardHandler / TouchHandler / (custom handlers)
        └── UIInputManager      per-widget input tree (attached to root container)
              └── widget UIInputManager → children …
```

## Modular InputManager

- `InputManager` only dispatches events. Capabilities come from registered
  `InputHandler`s: each handler declares the abstract event types and/or raw
  native event types it consumes; events are offered in registration order and a
  handler returning `true` consumes the event.
- One handler per `Group` (group defaults to the handler's type).
- `InputManager.RawEvent` fires after handler dispatch for every event (used by
  UI input trees and listeners); `OnUnknown` receives events no handler consumed.
- Handler state (cursor positions, pressed keys, touches) is stored in the
  handler and read via `IHost` / `LegacyInputManager`.

Built-in handlers live in `Line.Framework.Default/IO/Input`:
`MouseHandler`, `KeyboardHandler`, `TouchHandler` (plus `ChildUIInputHandler` and
UI handlers used by widgets).

`InputModule`:

- Pumps the window event stream into `InputModule.Input` on its own thread.
- `AutoMountDefaultHandlers` (default `false`) mounts the mouse / keyboard / touch
  handlers; otherwise register your own with `Input.RegisterHandler(...)`.
- `LegacyInputManager` (`InputModule.Legacy`, also `IHost.Input`) is a facade
  over the modular manager: old call sites keep working; calling a member whose
  handler is not mounted throws `NotSupportedException` instead of silently doing
  nothing.

## UI input tree

- Every widget that touches input gets its own `UIInputManager`
  (`widget.Input.UIManager`, lazily created). `UIInputManager.Dispatch` runs the
  local handlers and then forwards the event to every child manager that is
  interested (`OnlyHandledEvents`, `AcceptEvent` provide filtering).
- Managers are attached to the parent container's manager; removing / reparenting
  a widget updates the tree.
- A **root container** (`UIRootContainer`) connects its root `UIInputManager` to
  an `InputManager` (`ConnectInput(source, ingressScale, pointerPosition)`).
  Events are converted by `IngressScale` into UI coordinates before entering the
  tree. The root's `SourceIM` selects which `InputManager` feeds it; `null` means
  the host decides (the `UIModule` connects it to its `InputModule.Input`).
- `UIWidgetInput` gives widgets cursor position (screen and local space, inverse
  of the view matrix), wheel delta, key / mouse state; `CursorInside` shares the
  same hit test as `UIWidget.HitTest`.
- Nested windows (`UIWindow`) run their own input tree: `WindowInputBridge`
  converts parent events to the window's logical space and feeds the nested
  `InputManager`.

## UIInput gestures

| Gesture | Result |
| --- | --- |
| Click (mouse or touch, movement ≤ 6 px) | Focus the widget |
| Drag while unfocused | Pan the view, with inertia on release |
| Mouse drag while focused | Select text |
| Touch long-press (≈450 ms) then drag | Select text |
| Mouse wheel | Inertial scrolling |

Scrolling and panning use `InertialValue`, which is frame-rate independent.

## Focus

- Click focus is requested on the input thread (`UIRootContainer.RequestFocus`)
  and consumed on the render thread (`TryConsumeFocusRequest` → `FocusAt`) because
  hit testing reads the layout snapshot owned by the render thread.
- `UIModule` attaches the click detection to the pointer handlers of the
  currently active input source (`Root.SourceIM ?? InputModule.Input`), so a
  custom `SourceIM` also drives click-to-focus.
- `GetWidgetAt(point)`, `Focus`, `AddPersistentFocus` etc. are on `UIContainer`.

## Known gaps

- Multi-finger gestures and pinch zoom are not implemented.
- Relative-mouse mode accumulates cursor deltas; synthetic tests need
  `--noRelativeMouse`.
