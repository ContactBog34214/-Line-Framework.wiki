# Logging

The framework uses a small static logger in `Line.Framework.Log`.

## Levels and output

```csharp
Log.Debug("detail useful while developing");
Log.Info("normal lifecycle message");
Log.Warning("recoverable problem");
Log.Error(exception);
```

Configure it once at startup:

```csharp
Log.SetMinLevel(LogLevel.Debug);
Log.EnableConsole(true);
Log.EnableFileLog(false);   // file logging off by default
Log.SetLogFile("logs/game.log");
```

- `SetMinLevel` filters everything below the given level.
- Console and file output can be toggled independently.
- Passing an exception to `Log.Error` prints the full exception.

## Fold keys

Repeating messages can be folded by passing a `foldKey`:

```csharp
Log.Warning("swapchain acquire is slow", foldKey: "swapchain.slow");
```

All framework log messages are in English so they are searchable and consistent
in issue reports.

## Diagnostics are opt-in

Per-frame diagnostics (render tree dumps, focus lists, vertex counts) are disabled
by default. Enable them explicitly when debugging:

```csharp
var renderer = new UIRendererModule
{
    FramePerSecond = 120,
    EnableDiagnostics = true,
};
```

The sample exposes this as `--uiDiagnostics`.

## Where to look

| Symptom | Useful logs |
| --- | --- |
| Window / input problems | `[SDL3Window]`, `[InputModule]` |
| UI not appearing | `[UIRenderer]` tree dump (`EnableDiagnostics`) |
| Resource lifetime | `[VirtualGPU]`, `[UIWindow]` |
| Shader / pipeline issues | `[Veldrid]`, `[SDL3]` |
