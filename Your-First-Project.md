# Your First Project

## Requirements

- .NET 10 SDK
- On Linux, SDL3 native libraries (the `SDL3-CS.Linux` package carries them)

## Project structure

A game is a normal console application referencing the framework:

```
MyGame/
  MyGame.csproj        <- references Line.Framework + Line.Framework.Default
  Program.cs
  assets/
```

There is no `dotnet new` template yet; create a console project and add project
references (or the `Line.Framework` / `Line.Framework.Default` packages).

## A minimal entry point

Everything runs inside an `Entry` application. `Application` owns the loop and the
modules; each module is mounted with `AddModule`.

```csharp
using Line.Framework;
using Line.Framework.Default.App;
using Line.Framework.Default.App.Modules.Graphics;
using Line.Framework.Default.App.Modules.IO;
using Line.Framework.Default.App.Modules.Resource;
using Line.Framework.Default.App.Modules.UI;
using Line.Framework.Graphics;
using Line.Framework.IO;

await Entry.Run(async (handle, args) =>
{
    var app = new Application(autoRun: true) { Name = "MyGame" };

    app.AddModule(new SDL3WindowModule(new WindowCreateInfo
    {
        Title = "MyGame",
        Width = 1280,
        Height = 720,
        Flags = WindowFlags.Resizable | WindowFlags.MouseFocus | WindowFlags.InputFocus,
    }));

    app.AddModule(new VeldridGPUModule { Backend = GraphicBackend.Vulkan });
    app.AddModule(new InputModule());
    app.AddModule(new UIModule());
    app.AddModule(new UIRendererModule { FramePerSecond = 120 });
    app.AddModule(new ResourceModule());

    try
    {
        await Task.Delay(Timeout.Infinite, handle.Token);
    }
    finally
    {
        app.Dispose();
    }
}, args);
```

- `autoRun: true` lets the application own its loop thread.
- Modules are initialised on the application thread, in mount order.
- The `Entry` handle provides cancellation; `app.Dispose()` tears everything down.

See [Application Modules](Application-Modules) for module ordering and lookup rules.

## Running the sample

```bash
dotnet run --project SimpleGame.Desktop
```

Common flags:

| Flag | Purpose |
| --- | --- |
| `--virtualGpu` | Wrap the real device in a `VirtualGPUDevice` (Veldrid) |
| `--sdl3gpu` | Use the SDL3 GPU backend |
| `--shaderContainer` | Render SpinnerBox through a `ShaderContainer` |
| `--shaderBuffers=N` | Material swapchain slot count (default 2) |
| `--shaderImmediate` | Synchronous material presentation |
| `--shaderClip` | Container-local clip + blur shader demo |
| `--uiWindow` | Nested `UIWindow` demo |
| `--vsync` | Throttle the nested window to a simulated refresh rate |
| `--syntheticInput` | Inject synthetic mouse/touch events |
| `--exitAfter=<ms>` | Close the window automatically (full dispose path) |

```bash
dotnet run --project SimpleGame.Desktop -- --virtualGpu --shaderContainer --uiWindow
```
