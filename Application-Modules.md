# Application Modules

`Application` is a container of `AppModule`s. Modules provide windows, GPU devices,
input, UI, rendering and resources.

## Mounting modules

```csharp
var app = new Application(autoRun: true) { Name = "MyGame" };

app.AddModule(new SDL3WindowModule(windowInfo));
app.AddModule(new VeldridGPUModule { Backend = GraphicBackend.Vulkan });
app.AddModule(new InputModule());
app.AddModule(new UIModule());
app.AddModule(new UIRendererModule { FramePerSecond = 120 });
app.AddModule(new ResourceModule());
```

- `AddModule` runs on the application thread; `Init` always executes there.
- Modules are initialised in mount order and disposed in reverse order.
- `GPUModule` / renderer lookups are by **group**, not concrete type.

## Groups

Every module registers under `Group ?? GetType()`:

- `SDL3GPUModule` registers under `GPUModule`, so consumer code asks for
  `GPUModule` and does not care which backend was mounted.
- A group can only hold one module at a time. Mounting a second module with the
  same group throws instead of silently replacing it.
- Use `AddModuleAsType<T>` only when one implementation must occupy two slots.

Lookups:

```csharp
app.TryGetModule<GPUModule>(out var gpu);
app.TryGetModule<SDL3GPUModule>(out var concrete); // concrete lookup still works
```

## Lifecycle

| Phase | Runs on | Purpose |
| --- | --- | --- |
| `Init()` | application thread | create window / device / queues |
| `OnShutdown()` | application thread | stop threads and timers, do **not** free resources |
| `OnDispose()` | application thread | release resources |

Shutdown is two-phase on purpose: every module stops doing work first, then
resources are released. This prevents a still-running render tick from reading a
texture that was already disposed.

## Dispatching work

```csharp
app.Invoke(() => { /* application thread */ }, "load save");

gpuModule.OnGpuThread(() => { /* GPU / render thread */ }, "build UI");
```

- GPU and window objects must be used on the thread that created them.
- Modules may expose their own worker threads (`RenderWorkerThread`, `GameUpdateThread`),
  but those threads are registered with the application so they shut down together.

## What the sample does

`SimpleGame` mounts the six modules above, then runs its own update thread and
attaches logic to the UI render tick. `Application.MultiThread` and
`ThreadWaitMode` control how registered threads are scheduled.
