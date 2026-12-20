# Audio Backends

`Line.Framework` defines the audio contracts; `Line.Framework.Default` ships the
miniaudio backend and the `AudioModule`. The pure-managed `SoftwareAudioSystem`
lives in `Line.Framework.Virtual.Audio` and can be used with only the core
package.

## Quick start

```csharp
// default: miniaudio backend (PulseAudio → ALSA → JACK probe order)
app.AddModule(new AudioModule());

// pick a backend order (or set LF_AUDIO_BACKEND=alsa,alsa,pulseaudio)
app.AddModule(new AudioModule
{
    CreateSystem = () => new MiniaudioAudioSystem(new[] { MiniaudioBackend.Alsa }),
});

// pure managed (no native library): usable headless / in tests
app.AddModule(new AudioModule { CreateSystem = () => new SoftwareAudioSystem() });

// a virtual wrapper around any parent system (see below)
app.AddModule(new AudioModule { CreateSystem = () => new VirtualAudioSystem(rootSystem, "SceneA") });
```

`AudioModule` owns the `IAudioSystem` (`audioModule.System`), disposes it on
module teardown, and registers the `"Audio"` resource type with the
`ResourceModule` (whichever module initialises first, the other one completes
the registration). `AudioModule.System` is always the module's own system —
children created through a `VirtualAudioSystem` wrapper still report the parent
backend as `Output.System` etc.

## MiniaudioAudioSystem (bundled default)

- Backed by **miniaudio** (MIT-0 / public domain, a single C header) plus a flat
  C shim `lf_audio_native.c`; managed side in `Line.Framework.Default/Audio`
  (`MiniaudioNative`, `MiniaudioAudioSystem`, `MiniaudioAudioDevice`,
  `MiniaudioAudioInput`, `MiniaudioChannel`, `MiniaudioFileChannel`,
  `MiniaudioDecodeStream`).
- **Build**: `Line.Framework.Default.csproj` has a `BuildMiniaudioNative` target
  (BeforeBuild) that runs `scripts/build-miniaudio.sh` when the native source is
  newer or the output is missing. Output: `liblf_audio.so` (Linux) /
  `liblf_audio.dylib` (macOS) / `lf_audio.dll` (Windows). The artifact is
  gitignored, copied to the output directory and packed under
  `runtimes/<rid>/native/`. The script auto-detects `cc`/`gcc`/`clang`
  (override with `CC`).
- Thin backend: device I/O and decoding come from miniaudio; the mixing tree,
  plugins, dB meters, multi-output fan-out and input reuse the core software
  mixer (`SoftwareAudioSystem`), driven by the device data callback.
- **Multi-backend**: one `ma_context` per backend. Default probe order is
  PulseAudio → ALSA → JACK. Each enabled backend contributes a `Default` device
  plus its enumerated devices.
- **Device IDs**: `Backend:DeviceName` — `PulseAudio:Default`,
  `ALSA:Default`, `PulseAudio:USB Audio#2` (same-named duplicates within one
  backend get `#2`, `#3`, ...). Passing `null`/empty selects the default device
  of the first enabled backend.
- **Capabilities**: `DspPlugins | Capture | MultiOutput`; `Loopback` is added
  only when a PulseAudio monitor source is available; `Tempo` is not supported.
- **Multi-output**: `CreateOutput(dev1, dev2, ...)` requires same channel count
  and sample rate. The clock device renders the mix and fills the other devices'
  queues; on clock loss the next active device takes over; if all devices are
  lost the silent clock advances the tree.
- **Device loss / recovery**: miniaudio `stopped` / `interruption` notifications
  switch the device to `Lost`; a background probe retries every 500 ms
  (reopening the device when needed) and switches back to `Active`.
  `SimulateLost()` stops the native device and enters the same path.
- **Low latency**: devices request `low_latency` performance profile, period
  10 ms × 2 periods.

## SoftwareAudioSystem (pure managed)

- `SoftwareAudioSystem : IAudioSystem, IAudioSystemLifetime` — the managed
  software mixer (silent clock, virtual devices, `VirtualWavDecoder` for WAV,
  virtual input that can emit silence or a test tone). No native dependency.
- It is the base class of `MiniaudioAudioSystem` (which overrides device, input
  and channel creation to use miniaudio while reusing the mixer).
- Used headless / in tests, and as the reference implementation for a backend.

## VirtualAudioSystem (wrapper)

`VirtualAudioSystem(IAudioSystem parent, string name = null)` mirrors
`VirtualGPUDevice`: it forwards backend operations to the parent and tracks the
**Device / Output / Channel / Input** created through it.

```csharp
using var scene = new VirtualAudioSystem(rootSystem, "Scene");
var dev = scene.CreateDevice();                 // created via rootSystem
var outA = scene.CreateOutput(dev);             // owned by the wrapper
var ch = scene.CreateChannel(File.ReadAllBytes("sfx.wav"));   // owned by the wrapper
// ...
scene.Dispose();                                // disposes those objects, rootSystem stays alive
```

- `Dispose` releases the wrapper's own objects in reverse order; it never
  disposes the parent. `TrackedCount` / `Owns(obj)` expose the ownership table.
- `Parent` is the shared backend; created objects still belong to the parent
  (`IAudioOutput.System` returns the parent backend), so cross-wrapper references
  are legal — only ownership is isolated.
- If the parent implements `IAudioSystemLifetime`, the wrapper subscribes to its
  `Disposing` event and is disposed automatically **before** the parent releases
  its own objects (otherwise a warning is logged and the caller must dispose the
  wrapper first). Wrappers can be nested (inner disposes first).
- `Capabilities`, `GetDevices`, `GetInputDevices`, `MinDb`, `Post` are forwarded.

## Writing a backend

Implement `IAudioSystem` (and optionally `IAudioSystemLifetime`) in a package
that references only `Line.Framework`:

- `CreateDevice` / `CreateInput` / `CreateOutput` / `CreateChannel(...)` /
  `GetDevices` / `GetInputDevices` / `Post` / `Capabilities` / `MinDb`.
- Reusable building blocks in the core: `PcmStreamBuffer` (incremental PCM to
  float conversion for all `AudioFormat`s), `VirtualWavDecoder`,
  `InputRingBuffer`, `Line.Framework.Audio.Plugins`, `WavWriterStream`.
  Deriving from `SoftwareAudioSystem` (as the miniaudio backend does) is the
  shortest path: override device I/O, input and channel decoding and keep the
  software mixer.
- `Post(Action)` must marshal backend events (`Ended`, `Lost`/`Recovered`) to the
  logic thread.
- Capability flags to declare honestly: `MultiOutput`, `DspPlugins`, `Capture`,
  `Loopback`, `Tempo`.

## Next

- [Audio Graph](Audio-Graph)
- [Audio Channels](Audio-Channels)
- [Audio Input](Audio-Input)
