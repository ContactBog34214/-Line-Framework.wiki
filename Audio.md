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

- `IAudioChannel` is **data**, created by `IAudioSystem`, reusable by several
  `IAudio` instances (each has its own playback state).
- `IAudio` is a **playback instance**, created by `channel.CreateAudio(output, group)`;
  it is bound to one `IAudioOutput` for its whole life.
- `IAudioGroup` belongs to one Output at birth (`Output` is read-only); reparenting
  is only allowed inside the same Output.
- Tree semantics (volume inheritance, dB meters, cascade disposal, plugins) live
  in the core and do not depend on the backend.

## Quick start

```csharp
app.AddModule(new ResourceModule());
app.AddModule(new AudioModule());   // after ResourceModule (order either way now works)
// ... build UI on the GPU thread:
var res = resourceModule.Resource;

var system = audioModule.System;                                  // MiniaudioAudioSystem by default
var device = system.CreateDevice(new AudioDeviceCreateInfo { Channels = 2, SampleRate = 48000 });
var output = system.CreateOutput(device);                         // multi-output: CreateOutput(dev1, dev2)
output.Volume.SetValue(0.8f);

var group = output.CreateGroup();
var channel = system.CreateChannel("music.mp3");                  // or Stream / byte[] / PCM stream overloads
var audio = channel.CreateAudio(output, group);
audio.Loop.SetValue(true);
audio.Play();
```

## Semantics

### Volume inheritance (relative gain)

- `IAudioGroup.Volume` is `DynamicValue<float?>`; `null` means **1.0 pass-through**
  (relative inheritance), `0` mutes.
- `EffectiveVolume(node) = EffectiveVolume(parent) * (node.Volume ?? 1.0f)`.
- `IAudioOutput.Volume` is the root gain; `IAudioDevice.Volume` (0..1) is applied
  after the root gain, per device (so each member of a multi-output has its own gain).

### Level meters (dB)

- Range `[MinDb, 0]`, `MinDb` defaults to -120 and is adjustable on `IAudioSystem`.
- Always the **final output of that node**: volume, plugins and device gain are
  reflected. `IAudio.LevelsDb` is the audio's own final output (after its plugins
  and own volume, before parent group volume); `IAudioOutput.LevelsDb` is the
  final device mix; `IAudioGroup` / `IAudioDevice` meter their own output.
- `GetLevels(Span<float>)` is the allocation-free variant.

### Channels

- `IAudioChannel` = a PCM `Stream` + `AudioFormat` (`UInt8 / Int16 / Int24 /
  Int32 / Float32 (default) / Float64`) + channel count + sample rate. The
  mixing pipeline always works in float.
- Creation entry points:
  - `CreateChannel(string path)` / `CreateChannel(Stream)` / `CreateChannel(byte[])`:
    encoded audio decoded into a `MiniaudioFileChannel` (incremental decode into a
    growing `MemoryStream`, seek/loop supported, optional `DecodeFormat` sample
    format for the decoder output).
  - `CreateChannel(Stream pcm, AudioFormat, channels, sampleRate)` /
    `CreateChannel(byte[] pcm, ...)`: wraps caller-provided PCM (e.g. an input
    stream).
- `Length` is actual duration when known; for a non-seekable stream that has not
  finished it returns a negative value (`AudioMath.UnknownLength`, -1 s in the
  miniaudio backend) and becomes real once the stream reaches EOF.
- `Dispose()` puts the channel into "release requested": live `IAudio`s keep it
  alive until the last one is disposed, then the PCM data and stream are freed;
  `CreateAudio` throws `ObjectDisposedException` after that.

### Playback control

- `Play(bool restart)`, `Pause()`, `Stop()`, `Position` (seek), `State`,
  `Length`, `Loop`, `Ended` (posted to the logic thread via `IAudioSystem.Post`).
- `Volume` (0..1), `Speed` (rate multiplier), `Pitch` (semitones). Both speed and
  pitch are implemented by resampling: changing speed changes pitch too
  (`Speed × 2^(Pitch/12)`) — there is no pitch-preserving tempo (see below).
- Natural end (non-looping) fires `Ended` and moves to `Stopped`.

### Disposal

- Disposing a parent cascades to its children; a child never disposes its parent.
- `System.Dispose` releases all devices / outputs / channels / inputs. Plugins
  are **not** disposed by the system — the developer owns them.
- `Output.Dispose` disposes the whole group/audio tree; it does **not** dispose
  the `IAudioDevice`s (the creator owns devices).
- `Group.Dispose` disposes child groups, attached audios and plugin attachments.
- `IAudio.Dispose` does not cascade upwards.

### Plugins

- `IAudioPlugin` (`AudioPlugin` base class) with `Enabled`, `Dispose`; plugins
  auto-detach from every node they were attached to when disposed.
- Portable PCM plugins implement `IPcmAudioPlugin` (`Process(Span<float>,
  channels, sampleRate)`, in-place interleaved float).
- Built-in plugins (`Line.Framework/Audio/Plugins`): `GainPlugin`, `PanPlugin`,
  `LowPassPlugin`, `HighPassPlugin`, `DelayPlugin`.
- `SpeedPlugin` is a rate plugin (no PCM processing): attaches to an `IAudio`
  (instance rate × Speed) or `IAudioGroup` (whole subtree × Speed, nestable).
  It resamples, so pitch changes with speed as well. It has no effect on inputs.
- A stateful plugin instance must not be shared by several nodes (each node
  should get its own instance).

### Recording

- `IAudio.OutputWriter` (a `Stream`): while set, the instance's final output
  (after plugins and own volume, source channel count/sample rate, interleaved
  float32) is also written to that stream on the mixing thread. Set to `null` to stop.
- `WavWriterStream` wraps a seekable stream and produces 32-bit float WAV
  (backfills RIFF/data sizes on `Dispose`; writes beyond the RIFF 32-bit limit
  ~4 GB throw).

### Input (capture)

- `IAudioSystem.GetInputDevices()` and `CreateInput(AudioDeviceCreateInfo = null)`.
- `IAudioInput`: `Start()`, `Stop()`, `FramesAvailable`, `Read(Span<float>)`
  (interleaved float32, bounded ring buffer dropping oldest on overflow),
  `LevelsDb`, `OpenStream()`, `AddPlugin/RemovePlugin` (same `IPcmAudioPlugin`
  chain as the output side), `Lost`/`Recovered`.
- `OpenStream()` exposes the input as a float32 byte stream for
  `CreateChannel(stream, AudioFormat.Float32, channels, sampleRate)`: a loopback
  monitor path (length unknown until the input stops). Both `Read` and
  non-blocking poll reads handle arbitrary byte counts.
- `Channels`/`SampleRate` default to the backend-negotiated native format when
  `-1` is passed (e.g. 2 ch / 192 kHz on some devices); pass explicit values to
  force a format.

## Backends

### MiniaudioAudioSystem (Default, bundled)

- Backed by `miniaudio` (MIT-0 / public domain, single C header plus a flat C
  shim `lf_audio_native.c`). Built automatically during
  `dotnet build Line.Framework.Default` (`BuildMiniaudioNative` target runs
  `scripts/build-miniaudio.sh`; outputs `liblf_audio.so` / `.dylib` / `.dll` and
  copies/Packs them for the current platform).
- Thin backend: device I/O and decoding come from miniaudio; mixing tree,
  plugins, dB meters, multi-output fan-out, input are reused from the core
  software mixer (`SoftwareAudioSystem`), driven by the device callback.
- **Multi-backend**: one `ma_context` per backend. Default probe order is
  PulseAudio → ALSA → JACK, configurable via
  `new MiniaudioAudioSystem(new[]{ MiniaudioBackend.Alsa })` or the
  `LF_AUDIO_BACKEND=alsa` environment variable. `BackendName` reports the active
  combination.
- **Device IDs** are `Backend:DeviceName` (`PulseAudio:Default`,
  `ALSA:Default`, `PulseAudio:USB Audio#2` for same-named duplicates). Merge
  `AudioDeviceCreateInfo { DeviceId = "PulseAudio:Default" }`; pass `null` for
  the first enabled backend's default device.
- **Capabilities**: `DspPlugins | Capture | MultiOutput`, plus `Loopback` when a
  PulseAudio monitor source is present. `Tempo` is not implemented.
- **Multi-output**: `CreateOutput(dev1, dev2, ...)` requires identical channel
  count / sample rate. One device is the clock (renders the mix and fills the
  other devices' queues); if the clock device is lost the next active device
  takes over; when all devices are lost a silent clock keeps playback position
  moving.
- **Device loss/recovery**: miniaudio `stopped` / `interruption` notifications
  switch the device to `Lost`; a background probe retries every 500 ms
  (reopening the device if needed) and switches back to `Active` when it succeeds.
  `MiniaudioAudioDevice.SimulateLost()` / `MiniaudioAudioInput` follow the same
  path for testing.
- **Low latency**: devices use `performanceProfile = low_latency`,
  period 10 ms × 2 periods.

### SoftwareAudioSystem and VirtualAudioSystem

- `SoftwareAudioSystem : IAudioSystem, IAudioSystemLifetime` is the pure managed
  implementation (software mixer + silent clock + virtual devices). It is the
  base class of `MiniaudioAudioSystem` and is usable headless / in tests.
- `VirtualAudioSystem(IAudioSystem parent)` is a **wrapper** (like
  `VirtualGPUDevice`): it forwards backend operations to the parent and tracks
  the Device / Output / Channel / Input created through it. `Dispose` releases
  those in reverse order and does **not** touch the parent. If the parent
  implements `IAudioSystemLifetime`, the wrapper is disposed automatically before
  the parent releases its own objects. Wrappers can be nested.

### Writing a backend

Implement `IAudioSystem` (and optionally `IAudioSystemLifetime`) in your own
package referencing only `Line.Framework`. The mixing layer (`VirtualAudio`
etc., `PcmStreamBuffer`, `IPcmChannelSource`) is reusable protected/public
infrastructure; `Line.Framework.Audio.Plugins` and `WavWriterStream` are
backend-independent.

## Known limitations

See [Known Limitations](Known-Limitations#audio). Highlights: no tempo
(time-stretch without pitch change); streaming channel buffers never trim old
frames (long-running loopback grows memory); device lists are enumeration
snapshots (no hotplug notification); the same plugin instance attached to
multiple nodes is not prevented.
