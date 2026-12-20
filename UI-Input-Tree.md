# UI Input Tree

Every widget that needs input owns a `UIInputManager`; managers form a tree that
mirrors the widget tree. Events enter at the root container, are converted to UI
coordinates and are pushed down the tree.

## Quick start

Widgets read pointer state through `Input` (`UIWidgetInput`) and listen to events
through their own `UIInputManager`:

```csharp
// inside a custom widget (after it is added to a container)
var ui = Input.GetOrCreateUIManager();      // lazily created, attached to parent's manager
var mouse = new UIMouseHandler(ui);
ui.Manager.RegisterHandler(mouse);
mouse.CursorDown += c =>
{
    if (Input.CursorInside) { /* clicked inside this widget */ }
};

// read state (no handler needed)
Vector2 screen = Input.CursorPosition;
Vector2 local = Input.CursorLocal;          // inverse of the widget's view matrix
bool hover = Input.CursorInside;            // same hit test as UIWidget.HitTest
bool left = Input.IsMouseButtonDown(MouseButton.Left);
```

For a custom root container fed by your own input source:

```csharp
var root = new UIRootContainer();
root.SourceIM = myInputManager;             // null → UIModule connects it to InputModule.Input
root.ConnectInput(myInputManager, ingressScale: 1f);
```

## Managers

`UIInputManager` (`Line.Framework/UI/Input/UIInputManager.cs`):

| Member | Meaning |
| --- | --- |
| `Owner` | the widget owning this manager |
| `Manager` | a plain `InputManager` holding this node's handlers |
| `Parent` / `Children` | tree links (`SetParent` maintains both sides) |
| `OnlyHandledEvents` | when true, only events declared by local handlers (or needed by children) are processed |
| `AcceptEvent` | per-event filter; returning `false` blocks this node **and its subtree** |
| `IngressScale` | root only: window → UI coordinate scale |
| `ConnectTo(rootInputManager, ingressScale, pointerPosition)` | root only: subscribe to the `InputManager` |
| `Dispatch(evt)` | run local handlers, then forward to interested children |

Rules:

- The local handlers run first; **a consumed event still propagates to children**
  (parent consumption does not block children; `true` only stops later handlers
  of the same node).
- Only children that already created a `UIInputManager` (i.e. registered a
  handler) take part — the tree is never instantiated just for propagation.
- Removing / reparenting a widget updates the tree (`DetachUIManager` /
  `ReparentUIManager`).
- Nested windows (`UIWindow`) have their own root manager; `WindowInputBridge`
  converts parent events into the window's logical coordinates and feeds the
  nested `InputManager`.

## `UIWidgetInput`

- `Root` (`IInputRoot`, injected by the root container via
  `PropagateRootInput`), `CoordinateScale` (informational).
- `CursorPosition` — screen space (same space as `UIView.Rect`).
- `CursorLocal` — widget-local, computed by inverting the view matrix.
- `CursorInside` — geometric hit test (independent of `TouchMode`).
- `WheelDelta`, `IsKeyDown(key)`, `IsMouseButtonDown(button)`.

## Root wiring and focus

- `UIRootContainer.RequestFocus(point)` (input thread) records a click;
  `TryConsumeFocusRequest(out point)` (render thread) pops it and the renderer
  calls `root.FocusAt(point)` — hit testing needs the render-thread layout snapshot.
- `UIModule` installs the click detection on the pointer handlers of the currently
  active input source (`Root.SourceIM ?? InputModule.Input`): down records the
  point, up within 6 px requests focus. Changing `SourceIM` re-hooks automatically.
- `UIContainer.FocusAt`, `GetWidgetAt`, `Focus`, `SetPersistentFocus`,
  `AddPersistentFocus`, `ClearFocusPosition` control focus; `UIModule.RequestFocus`
  forwards to the root's queue.

## UIInput gestures

| Gesture | Result |
| --- | --- |
| Click (mouse or touch, movement ≤ 6 px) | Focus the widget |
| Drag while unfocused | Pan the view, with inertia on release |
| Mouse drag while focused | Select text |
| Touch long-press (≈450 ms) then drag | Select text |
| Mouse wheel | Inertial scrolling |

Scrolling and panning use `InertialValue`, which is frame-rate independent.

## Known gaps

- Multi-finger gestures and pinch zoom are not implemented.
- Relative-mouse mode accumulates cursor deltas; synthetic tests need
  `--noRelativeMouse`. In that mode the root passes a `pointerPosition`
  provider (`inputModule.Legacy.CursorPosition`) so events carry the accumulated
  position instead of the raw relative delta.
