# Known Limitations

## Graphics

- The abstraction layer has no scissor or stencil; all clipping is CPU vertex
  clipping.
- Compute pipelines, storage buffers and writable textures are not wired up yet.
- The SDL3 backend does not expose an MSAA switch yet.
- `SDL3Swapchain` still queries the window size directly (device-thread path).

## ShaderContainer

- The material pass and the main pass share one queue: fences decide *when* a
  completed result is presented, not whether rendering runs in parallel. True
  concurrency needs multi-queue support.
- Material content only applies the container's own clip; ancestor clipping is
  done on the composited quad.
- Shaders always receive the fixed 32-byte vertex layout (position / colour / UV).

## Clipping

- The clip region is a convex polygon; multi-level clipping is intersected in
  screen space.
- Ancestor clips are fixed relative to the ancestor; a container's own clip
  rotates with the container.

## Input

- In relative-mouse mode the cursor position is accumulated from deltas; synthetic
  event tests need `--noRelativeMouse`.
- Multi-finger gestures / pinch zoom are not implemented.
- Touch inside nested windows is converted to mouse events but keeps its meaning
  through the `IsTouch` marker.

## Audio

- The audio system is still the old implementation; the rewrite has not started.

## Platform

- The SDL2 backend only provides window and events; it cannot drive a rendering
  backend (see the project file comment).
- On Wayland some compositors do not support window icons
  (`xdg-toplevel-icon-v1`).
