# Audio

The audio system is a node tree rooted at an `IAudioSystem`, shaped after the
graphics layer (`IGraphicsDevice` / `VirtualGPUDevice`). Every `IAudioSystem`
instance is an independent root: multiple backends and multiple systems can
coexist, and the core holds no static state.

```
IAudioSystem (root)
 ├─ IAudioDevice     opened device (state, device volume, lost/recovered)
 ├─ IAudioOutput     mix tree root (device array, root volume, level meters)
 │   └─ IAudioGroup  bus node (nestable, relative volume inheritance, plugins)
 │       └─ IAudio   playback instance (must be attached to a Group to be audible)
 ├─ IAudioChannel    audio data (PCM stream + format), no playback state
 ├─ IAudioInput      capture (start/stop, ring buffer, read / OpenStream)
 └─ IAudioPlugin     effect attached to an Audio / Group / Input
```

Parts of the system:

- [Audio Graph](Audio-Graph) — devices, outputs (multi-output), groups, playback
  instances, volume inheritance, dB meters, disposal, device loss, recording.
- [Audio Channels](Audio-Channels) — audio data: formats, decoded file channels
  (incremental decode), PCM stream channels, durations, disposal.
- [Audio Plugins](Audio-Plugins) — `IAudioPlugin` / `IPcmAudioPlugin`, built-in
  effects (`Gain`, `Pan`, `LowPass`, `HighPass`, `Delay`, `Speed`).
- [Audio Input](Audio-Input) — capture devices, `IAudioInput`, loopback via
  `OpenStream()`.
- [Audio Backends](Audio-Backends) — `MiniaudioAudioSystem` (bundled),
  `SoftwareAudioSystem`, the `VirtualAudioSystem` wrapper, how to write a backend.

## Quick start

```csharp
app.AddModule(new ResourceModule());
app.AddModule(new AudioModule());          // order vs ResourceModule no longer matters
// ... build UI on the GPU thread, using the resource manager:
var res = resourceModule.Resource;

var system = audioModule.System;          // MiniaudioAudioSystem by default
var device = system.CreateDevice(new AudioDeviceCreateInfo { Channels = 2, SampleRate = 48000 });
var output = system.CreateOutput(device); // multi-output: CreateOutput(dev1, dev2, ...)
output.Volume = 0.8d;                      // IVariableVolume: DynamicValue<double>, 0..1 (assignment works)

var group = output.CreateGroup();
var channel = system.CreateChannel(File.ReadAllBytes("music.mp3"));   // contract: Stream / byte[] (encoded or PCM)
// miniaudio convenience: ((MiniaudioAudioSystem)system).CreateChannel("music.mp3")
var audio = channel.CreateAudio(output, group);    // bound to this Output for its whole life
audio.Loop.SetValue(true);
audio.Volume = 0.7d;
audio.Play();
```

Volume is a `DynamicValue<double>` property everywhere: `IVolume { DynamicValue<double> Volume { get; } }`,
`IVariableVolume : IVolume { new DynamicValue<double> Volume { get; set; } }`. Devices, outputs, groups,
audios and inputs all implement `IVariableVolume`. You can assign a literal (`node.Volume = 1.0d;`),
call `node.Volume.SetValue(0.5d)`, or bind a dynamic value
(`node.Volume = new DynamicValue<double>(() => expr);`); read the current value with `node.Volume.Value`
(clamped to 0..1, NaN as 1).

Common additions:

```csharp
audio.AddPlugin(new LowPassPlugin(1200f));  // effects; audio.AddPlugin / group.AddPlugin
audio.Position = TimeSpan.FromSeconds(30);  // seek
float db = audio.LevelsDb[0];               // per-channel peak dB (own final output)

var input = system.CreateInput();           // capture (default input device / native format)
input.Start();
var sink = system.CreateChannel(input.OpenStream(), AudioFormat.Float32,
                                input.ChannelCount, input.SampleRate);   // loopback monitor
```

Resource loading (`"Audio"` resource type, registered by `AudioModule`):

```csharp
res.Create("Audio", "bgm", stream);                     // TAudio → RAudio (IAudioChannel)
var ch = await res.GetResource<IAudioChannel>("bgm");   // decode happens on Load
```

## Core principles

- `IAudioChannel` is **data**, created by `IAudioSystem`, reusable by several
  `IAudio` instances (each has its own playback state).
- `IAudio` is a **playback instance**, created by `channel.CreateAudio(output, group)`;
  it is bound to one `IAudioOutput` for its whole life.
- `IAudioGroup` belongs to one Output at birth (`Output` is read-only); reparenting
  is only allowed inside the same Output.
- Tree semantics (relative volume inheritance, dB meters, cascade disposal,
  plugins) live in the core and do not depend on the backend.
- Disposing a parent cascades to children; a child never disposes its parent.
  Plugins are owned by the developer.

## Known limitations

See [Known Limitations](Known-Limitations#audio). Highlights: no tempo
(time-stretch without pitch change); streaming channel buffers never trim old
frames; device lists are enumeration snapshots; a stateful plugin instance
attached to several nodes is not prevented.
