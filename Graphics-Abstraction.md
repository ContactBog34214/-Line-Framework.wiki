# Graphics Abstraction

## The device contract

```csharp
public interface IGraphicsDevice : IDisposable, IName
{
    IResourceFactory ResourceFactory { get; }
    IGraphicsCapabilities Capabilities { get; }
    void SubmitCommands(ICommandList commandList);
    void WaitForIdle();
    void DisposeWhenIdle(IDisposable resource);
}
```

- `SubmitCommands` submits a recorded command list. On SDL3 submitting also
  presents, so `ISwapchain.Swap` is a no-op there; Veldrid needs a separate
  `Swap`.
- `DisposeWhenIdle` releases a resource the GPU may still reference. Veldrid
  defers it to a queue reaped when idle; SDL3 releases are already deferred. It
  prevents *crashes*, not races — cross-thread mutation still needs caller
  serialization.
- `Capabilities` must be queried before relying on optional features rather than
  catching `NotSupportedException`.

## Fences

Devices that can report completion implement `IGraphicsDeviceFences`:

```csharp
public interface IGraphicsDeviceFences
{
    IGraphicsFence SubmitCommandsAndAcquireFence(ICommandList commandList);
}
```

`IGraphicsFence` exposes `IsSignaled` and `Wait()`. `ShaderContainer` and
`UIWindow` use this to present a material only after its render completed, and
`VirtualGPUDevice` uses it to reap deferred resources per submission.

## Resources

`IResourceFactory` creates textures, buffers, pipelines, resource layouts, sets,
samplers and swapchains. Descriptions are plain structs (`TextureDescription`,
`PipelineCreateInfo`, `SwapchainCreateInfo`, ...), so callers never touch
backend handles.

`ICommandList` mirrors a low-level graphics API: set render target, clear, set
pipeline / vertex / index buffers / resource sets, set viewport, draw.

## Presentation model

The UI renderer records a single command list:

```
SetRenderTarget(swapchain)
  for each visible item:
    SetPipeline / SetResourceSet / SetVertexBuffer
    Draw
SubmitCommands
Swap (Veldrid only)
```

`Vertex` is a fixed 32-byte layout (position, colour, UV). Everything the UI
sends — backgrounds, text, textures, shader containers — is drawn with this
layout, which is why custom shaders have a single contract to satisfy.

## Virtual devices

`VirtualGPUDevice` wraps a parent device and gives a UI layer (e.g. a nested
window) its own resource registry:

- resources created through it are tracked and released with it;
- submissions are forwarded to the parent queue;
- completion is tracked per submission when the parent supports fences;
- `DisposeWhenIdle` attaches resources to the last outstanding fence batch.

The GPU queue is shared; a virtual device isolates *ownership*, not parallelism.

## Backends

| Backend | Status |
| --- | --- |
| SDL3 GPU (`SDL3Device`) | fences, swapchains, pipelines, hints layouts |
| Veldrid (`VeldridDevice`) | Vulkan / D3D / OpenGL; fences via `CreateFence` |
| SDL2 | window + events only, no rendering |

See [Known Limitations](Known-Limitations) for what is not exposed yet.
