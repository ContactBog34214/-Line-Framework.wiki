# UI Rendering

Rendering the UI is split into two modules:

- `UIModule` — UI scale, the **root container**, input wiring and the per-frame
  `RaiseRender` callback (`OnRender`).
- `UIRendererModule : AutoRendererModule` — composes a root container into
  vertices and draws them; by default it renders `UIModule.Root` to
  `GPUModule.MainSwapchain` on the render thread.

## Quick start

```csharp
app.AddModule(new UIModule());
app.AddModule(new UIRendererModule { FramePerSecond = 960 });

// Default: every render tick draws ui.Root to gpuModule.MainSwapchain automatically.

// Render another root container to a swapchain (presents) …
renderer.Render(myRoot, swapchain);
// … or directly to an offscreen target (no present; caller presents).
renderer.Render(myRoot, renderTarget);

// When a swapchain is retired:
renderer.ReleaseSwapchain(swapchain);
```

## Root container (`UIRootContainer`)

`UIModule.Root` (and `UIWindow.Root`) is a `UIRootContainer : UIContainer`:

- `SourceIM` — `InputManager` that feeds the root input manager (`null` =
  `InputModule.Input`). Changing it reconnects the root input tree and the click
  focus detection.
- `ConnectInput(source, ingressScale, pointerPositionProvider)` /
  `DisconnectInput()` / `IngressScale` — wire the root `UIInputManager` to an
  input source.
- `RequestFocus(point)` / `TryConsumeFocusRequest(out point)` — cross-thread
  focus request queue (written on the input thread, consumed on the render thread
  at the start of a frame).

## Rendering an arbitrary root / target

`UIRendererModule` exposes:

```csharp
renderer.Render(root, swapchain);   // render a root to a swapchain (presents)
renderer.Render(root, renderTarget); // render a root to an offscreen target (no present)
```

- The default render tick calls `Render(ui.Root, Swapchain)` automatically.
- `Render(root, renderTarget)` draws directly to the given target (offscreen,
  screenshot, another layer's swapchain target).
- The root's layout size is derived from the target size divided by
  `root.Scale`; the UI content space is the target size (or `ui.RootSize` for
  `UIModule.Root`).
- **Format check**: the renderer's pipeline is built for its initial swapchain
  output format. Passing a target/swapchain whose colour attachment format
  differs throws `ArgumentException`.
- `ReleaseSwapchain(swapchain)` frees the presentation state (offscreen
  materials etc.) for a retired swapchain; dead swapchains are also pruned
  automatically (weak references).

## Swapchain presentation pipeline

When the target is a swapchain, the frame is not drawn straight into the
backbuffer:

1. The frame is rendered to an **offscreen material** (one of **3 rotating
   slots**; each slot owns a render target, its sampling resource set, a
   fullscreen-quad vertex buffer, a blit command list and a fence).
2. The **most recently finished material** is blitted (fullscreen quad) into the
   current swapchain backbuffer and `Swap()` is issued without waiting.
3. Only the slot that is about to be written is checked against its per-slot
   fence — if it is still in use, that frame is skipped. The fence of a submit is
   attached to both the written and the blitted slot; retired fences are
   disposed once they signal.
4. `Swap()` completion is asynchronous; because the presented material is a
   different slot, it is never overwritten while being presented.

The 3 offscreen slots plus the swapchain's own images behave like a triple
buffer. The fullscreen quad is static and uploaded once per slot.

## Composition

- `IUIContainerCompositor` (`Compositor`, default `DefaultUIContainerCompositor`)
  writes vertex lists into an `ArenaWriter` (a reusable `List<Vertex>`).
- `UIRootContainer.Scale` scales all content; `UIModule.Scale` feeds both layout
  and input scale.
- Each root has its own composition state (frame counter, last render time,
  vertex list) so several roots can be rendered by the same module.
- Diagnostics: `EnableDiagnostics` logs frame stats (every 600 frames) and a
  one-time tree dump; `LastVertexCount` holds the previous frame's vertex count.

## Frame pacing note

`AutoRendererModule` attaches a render tick to `RenderWorkerThread` with
`Interval = 1 / FramePerSecond`. A round's work must fit inside that interval:
if a round overruns, the next scheduled dispatch is skipped and the next one runs
a full interval later, so the effective frame period is quantised to multiples
of the interval (e.g. with 960 fps target and ~1.5 ms per-frame work the result
is ~2 × 1.04 ms ≈ 480 fps). This is a scheduler property of `Application`, not a
renderer limit.

See also: [Text](Text), [Nested Windows](UIWindow), [Graphics Abstraction](Graphics-Abstraction).
