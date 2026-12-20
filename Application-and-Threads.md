# Application and Threads

`Application` owns modules and the threads they register. It lives in
`Line.Framework.Default/App` and is built on top of the abstraction layer in
`Line.Framework`.

## Threading model

| Thread | Owned by | Typical work |
| --- | --- | --- |
| Application / main thread | `Application`, `Entry` pump | window events, module lifecycle, `Entry` callbacks |
| Window thread | `SDL3WindowModule` (`SDL3Window`) | SDL window and event pumping |
| Render / GPU thread | `RenderWorkerThread` (from `RendererModule`) | command lists, swapchain, UI composition |
| Update thread | sample-defined (`GameUpdateThread`) | game logic |

Rules:

- A window or GPU object is used only on the thread that created it. Setters
  such as size or visibility on `SDL3Window` update a cached value and queue the
  native call onto the window thread (`RunOnWindowThread`).
- Cross-thread work goes through module entry points:
  `app.Invoke(...)` for the application thread, `gpuModule.OnGpuThread(...)` for
  the GPU thread.
- Threads registered with the application are stopped together during shutdown.
- `AppThread.OnDone` runs on the thread that executed the round: the worker thread
  for threads with their own OS thread, the application thread for inline threads.

## Lifecycle

```
Entry.Run
  └── Application (auto-run thread or explicit Run)
        ├── Init modules        (application thread, mount order)
        ├── start worker threads
        ├── steady state
        └── OnShutdown modules  (reverse order)
              └── OnDispose modules (reverse order)
```

Shutdown is two-phase so no tick can observe a disposed resource.

## Frame scheduling

- `UIRendererModule` drives the render tick; `FramePerSecond` caps it, and
  `SyncToVerticalBlank` (or the emulated `RefreshRate` of a virtual swapchain)
  paces it.
- When nothing is visible the renderer drops to 1 fps.
- `Application.ThreadWaitMode` and `MultiThread` decide whether registered
  threads are scheduled cooperatively or independently.

## Composing the sample

`SimpleGame` demonstrates the full chain: mount modules, run an update thread,
attach logic to the render tick, and expose optional virtual devices
(`VirtualGPUDevice`, `UIWindow`'s derived device) that share the parent's queue
but have their own resource lifetime.
