# Audio Graph

The playback side of the audio system is a small tree:

```
IAudioOutput ── IAudioGroup ── IAudioGroup ── IAudio
   (root gain)    (relative gain, nestable)     (playback instance)
```

## Quick start

```csharp
var system = audioModule.System;
var device = system.CreateDevice(new AudioDeviceCreateInfo { DeviceId = null, Channels = 2, SampleRate = 48000 });
var output = system.CreateOutput(device);              // multi-output: CreateOutput(d1, d2)
var group  = output.CreateGroup();                     // bus under the output root
var sub    = output.CreateGroup(group);                // child bus (optional)

sub.Volume = 0.5d;                                     // relative gain (default 1.0)
output.Volume = 0.8d;                                  // root gain
device.Volume = 1.0d;                                  // device gain, applied after the root gain

var channel = system.CreateChannel(File.ReadAllBytes("music.mp3")); // contract: Stream/byte[]
// or miniaudio path convenience: ((MiniaudioAudioSystem)system).CreateChannel("music.mp3")
var audio   = channel.CreateAudio(output, sub);        // group must belong to the same output
audio.Play();
```

## Devices — `IAudioDevice`

- `CreateDevice(AudioDeviceCreateInfo info = null)`: `DeviceId` (`null` = default
  device of the first enabled backend), `Channels` / `SampleRate` (`-1` = decide
  automatically).
- `Info` (device description, including the resolved id), `Channels`,
  `SampleRate` (actual negotiated format).
- `State`: `Active` / `Lost`; `Lost` / `Recovered` events (posted on the logic thread).
- `Volume` (`DynamicValue<double>`, 0..1): device-level gain applied after `IAudioOutput.Volume`.
- Disposal is independent: `Output.Dispose` does **not** dispose the device; the
  creator disposes devices explicitly.

See [Audio Backends](Audio-Backends) for device ids and device-loss behaviour.

## Outputs — `IAudioOutput`

- `CreateOutput(params IAudioDevice[] devices)`: one device = single output;
  more than one = **multi-output fan-out** (same mix rendered to every device).
  Backends must declare `AudioCapabilities.MultiOutput`; all devices must share
  channel count and sample rate. Duplicate device instances are rejected.
- Multi-output: one device is the clock (renders the mix and fills the other
  devices' queues). If the clock device is lost the next active device takes
  over; when all devices are lost a silent clock keeps the tree advancing.
- `Volume` (root gain, `DynamicValue<double>` 0..1), `CreateGroup(parent = null)`, `Devices`, `ChannelCount`,
  `LevelsDb` / `GetLevels(Span<float>)` (final device mix, includes the clock
  device's `Volume`).
- `Dispose` disposes the whole group/audio tree; it does not dispose devices.

## Groups — `IAudioGroup`

- `Output` (read-only), `Parent` (reparenting only inside the same Output;
  cannot parent to own descendants; null = under the output root),
  `Children`, `Audios` (weak snapshot of attached audios).
- `Volume` (`DynamicValue<double>`, 0..1, default 1.0): relative gain; `1.0` is pass-through, `0` mutes.
  `EffectiveVolume = EffectiveVolume(parent) * Volume`, computed on read (so lambda-bound
  `DynamicValue`s update live). Assignment: `group.Volume = 0.5d;` or `group.Volume.SetValue(0.5d)`.
- `LevelsDb`: the group's own final output (after its plugins and its volume).
- `AddPlugin` / `RemovePlugin`: effects applied to the whole subtree.
- `Dispose` disposes child groups, attached audios and plugin attachments, and
  detaches itself from its parent.

## Playback instances — `IAudio`

- Created from a channel: `channel.CreateAudio(output, group = null)`. `Output`
  is fixed for its entire life; `Group` may be rebound (`null` = unbound/silent)
  but only to a group of the same Output.
- Control: `Play(restart = false)`, `Pause()`, `Stop()`, `Position` (seek),
  `State` (`Playing` / `Paused` / `Stopped`), `Length` (source duration).
- `Volume` (`DynamicValue<double>` 0..1, `= 0.7d;`), `Speed` (rate multiplier, >0, DynamicValue),
  `Pitch` (semitones, DynamicValue), `Loop` (DynamicValue).
  Speed and Pitch are resampling-based: changing speed changes pitch too
  (`Speed × 2^(Pitch/12)`). There is no pitch-preserving tempo.
- `Ended`: fires when a non-looping playback reaches the end naturally (posted
  through `IAudioSystem.Post`).
- `LevelsDb`: the instance's own final output after its plugins and own volume
  (not including parent group gain).
- `AddPlugin` / `RemovePlugin`.
- `OutputWriter`: a `Stream` receiving this instance's final output (source
  channels/rate, interleaved float32) while rendering — see Recording below.
- Disposal does not cascade upwards.

### Playback end and playback rate notes

- `Position` and `Length` are on the source timeline; `Speed` changes how fast
  `Position` advances, not `Length`.
- `Ended` fires at most once per completion; calling `Play()` again after the end
  restarts from the beginning.

## Levels (dB)

- Range `[MinDb, 0]`; `MinDb` defaults to `-120` and is adjustable on
  `IAudioSystem` (all meters follow).
- Always the final output of that node: volume, plugins and (for devices/outputs)
  the device gain are included. Silence clamps to `MinDb` (never `-∞`).

## Disposal rules

| Dispose this | Cascades to | Does not touch |
| --- | --- | --- |
| `IAudioSystem` | devices, outputs, channels, inputs | plugins (developer-owned) |
| `IAudioOutput` | its group/audio tree | devices |
| `IAudioGroup` | child groups, attached audios, plugin attachments | parent, output |
| `IAudio` | nothing | group, channel |

Calling a disposed node throws `ObjectDisposedException` (or the usual
`IDisposable` conventions). A disposed object should not be reused.

## Device loss and the silent clock

- When a device is lost the tree state (groups, audios, positions, volumes,
  loops, plugins) is kept. The system advances playback with a **silent clock**
  (mix rendered and discarded) so playback position and `Ended` keep advancing.
- When the device comes back it continues from the logical position.
- If an output has an active device, that device's callback drives rendering (the
  silent clock does not advance a tree that is already driven).
- `MiniaudioAudioDevice.SimulateLost()` on the miniaudio backend walks the same
  path; the virtual software backend offers `SimulateLost` / `SimulateRecovered`.

## Recording

```csharp
await using var file = File.Create("record.wav");
var wav = new WavWriterStream(file, channels: audio.ChannelCount, sampleRate: channel.SampleRate);
audio.OutputWriter = wav;     // audio output is written while rendered
// ...
audio.OutputWriter = null;
wav.Dispose();                // backfills RIFF/data sizes and disposes the file stream
```

- `OutputWriter` receives the instance's final output (after plugins and own
  volume, source channel count / sample rate, interleaved float32), written on
  the mixing thread — use a buffered stream.
- `WavWriterStream` produces 32-bit float WAV; it requires a seekable stream and
  rejects data beyond the RIFF 32-bit limit (~4 GB).

## Next

- [Audio Channels](Audio-Channels)
- [Audio Plugins](Audio-Plugins)
- [Audio Input](Audio-Input)
- [Audio Backends](Audio-Backends)
