# Input

> **Placeholder.** The input system is being redesigned; this page will be
> rewritten together with the new implementation.

## What exists today

- `InputModule` pumps SDL3 events into the `InputManager` (`Manager.cs`).
- Mouse, keyboard and touch share the same event stream; touch events carry an
  `IsTouch` marker.
- `UIInput` implements text editing and gestures on top of this: click to focus,
  drag to pan when unfocused, drag to select when focused, long-press then drag
  to select for touch.
- Scrolling and panning use an inertial value (`InertialValue`) that is
  frame-rate independent.

## The current semantics at a glance

| Gesture | Result |
| --- | --- |
| Click (mouse or touch, movement ≤ 6 px) | Focus the widget |
| Drag while unfocused | Pan the view, with inertia on release |
| Mouse drag while focused | Select text |
| Touch long-press (≈450 ms) then drag | Select text |
| Mouse wheel | Inertial scrolling |

## Known gaps

- Multi-finger gestures and pinch zoom are not implemented.
- Relative-mouse mode accumulates cursor deltas; synthetic tests need
  `--noRelativeMouse`.
