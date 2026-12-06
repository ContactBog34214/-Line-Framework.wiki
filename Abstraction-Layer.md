# Abstraction Layer

The core project (`Line.Framework`) is backend-agnostic. It defines the contracts
that `Line.Framework.Default` (SDL3 + Veldrid) implements. Everything above this
line — UI, rendering modules, `Application` — talks only to these contracts.

## Layers

```
SimpleGame                   game code
   │
Line.Framework.Default       Application, modules, SDL3 / Veldrid / SDL3-GPU backends,
   │                         UI widgets (UIText, UIInput, ShaderContainer, UIWindow)
Line.Framework               contracts + UI tree + Entry + input manager
   │
platform                     SDL3 / Veldrid / Vulkan
```

## What the core owns

- **Entry and cancellation** — `Entry`, `EntryHandle`, main-thread pump.
- **Input model** — `Manager`, event types, `IWindow` / `IHost` / `IMouse` /
  `ITouch` / `IKey` / `ICursor`.
- **Graphics contracts** — `IGraphicsDevice`, `IResourceFactory`,
  `ICommandList`, `ISwapchain`, `IPipeline`, textures, buffers, layouts, fences.
- **UI** — `UIContainer`, `UIView`, `UIWidget`, layout pipeline, content cache,
  clipping types.
- **Virtual devices** — `VirtualGPUDevice` derives a child device from a parent
  so UI layers can own their own resources without knowing the backend.

## What the default layer provides

- `Application` / `AppModule` / `AppThread` — module composition and threading.
- `SDL3WindowModule` + `SDL3Window` — window thread and event pump.
- `VeldridGPUModule` / `SDL3GPUModule` — swapchains and command submission.
- `UIModule`, `UIRendererModule`, `ResourceModule` — UI focus, rendering, assets.
- Widgets: `UIBox`, `UIText`, `UIInput`, `ShaderContainer`, `UIWindow`.

## Why the split

The abstraction exists so a different backend (SDL2 window + another renderer,
headless tests, a virtual device in tests) can slot in without touching the UI.
It also keeps CPU-side policy — clipping, content caching, gesture semantics — in
one place instead of duplicated per backend.

See [Graphics Abstraction](Graphics-Abstraction) and
[IO Abstraction](IO-Abstraction) for the two halves.
