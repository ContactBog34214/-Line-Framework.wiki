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

- **Tempo**: `AudioCapabilities.Tempo` is not implemented; speed / pitch are
  resampling-based, so changing speed also changes pitch.
- **Streaming channel memory**: a non-seekable stream channel keeps every frame
  it has read in memory (positions refer to the source timeline); a long-running
  loopback grows linearly (~384 KB/s for 2 ch / 48 kHz).
- **Device enumeration** is a snapshot: newly plugged devices are not announced
  (a `GetDevices()` call is needed). Device-loss recovery itself is implemented.
- **Plugins**: the same stateful plugin instance attached to several nodes is not
  rejected (give each node its own instance); the plugin set is limited to
  Gain / Pan / LowPass / HighPass / Delay / Speed.
- **Recording**: `WavWriterStream` writes 32-bit float WAV only and rejects data
  beyond the RIFF 32-bit limit (~4 GB).
- **Default input format**: `CreateInput()` with `-1` lets miniaudio choose the
  device-native format (e.g. 2 ch / 192 kHz on some devices); pass explicit
  `Channels` / `SampleRate` to force a rate.
- **No automated tests** yet; verification is done via `SimpleGame` and ad-hoc
  console programs.

## UI Rendering

- `UIRendererModule` builds one pipeline for the output format of its initial
  swapchain; rendering to a target/swapchain with a different colour format
  throws `ArgumentException`.
- `ContinueWhenSwap` still uses the old direct-draw path (no offscreen material
  presentation).
- Frame pacing: the render tick runs at `1 / FramePerSecond`, and a round that
  overruns the interval causes the next scheduled dispatch to be skipped (the
  frame period is quantised to whole intervals).
- `UIWindow` still keeps its own focus-request queue instead of using the
  `UIRootContainer` one.

## Platform

- The SDL2 backend only provides window and events; it cannot drive a rendering
  backend (see the project file comment).
- On Wayland some compositors do not support window icons
  (`xdg-toplevel-icon-v1`).
