# Audio Input

Capture is decoupled from playback: an `IAudioInput` reads frames into a bounded
ring buffer and is pulled by the caller, or exposed as a PCM stream that can be
wrapped in a channel.

## Quick start

```csharp
var system = audioModule.System;

foreach (var dev in system.GetInputDevices())
    Log.Info($"input: {dev.Id} ({dev.Name})");

var input = system.CreateInput();          // default input device, native format
input.Start();

var buffer = new float[48000 * 2];         // interleaved float32 frames
int frames = input.Read(buffer);           // frames read (0 = nothing available yet)
float db = input.LevelsDb[0];              // per-channel peak dB after input plugins
```

### Loopback monitor (input → playback)

```csharp
var input = system.CreateInput();
input.Start();
// optional: drain stale frames before opening the stream
var drain = new float[input.ChannelCount * 48000];
while (input.FramesAvailable > 0 && input.Read(drain) > 0) { }

var channel = system.CreateChannel(input.OpenStream(), AudioFormat.Float32,
                                   input.ChannelCount, input.SampleRate);
var monitor = channel.CreateAudio(output, group);
monitor.Play();                            // stop with monitor.Stop(); input.Stop() ends the stream
```

`OpenStream()` yields a float32 PCM byte stream (length unknown → -1 s until
the input stops). It is pollable and blocking reads work with arbitrary byte
counts (sub-frame reads are buffered internally). Do not consume the same input
through both `Read` and `OpenStream()` at the same time.

## `IAudioInput`

| Member | Meaning |
| --- | --- |
| `Info`, `ChannelCount`, `SampleRate` | device description and negotiated format |
| `State` (`Active` / `Lost`) | device state |
| `IsRunning`, `Start()`, `Stop()` | whether frames are being accepted |
| `Volume` (`DynamicValue<double>` 0..1) | input gain, applied after input plugins and before level metering / the ring buffer |
| `FramesAvailable`, `Read(Span<float>)` | pull interleaved float32 frames (ring buffer drops oldest when full) |
| `LevelsDb`, `GetLevels(Span<float>)` | peak dB per channel after input plugins |
| `OpenStream()` | expose the input as a float32 PCM stream (for `CreateChannel`) |
| `AddPlugin` / `RemovePlugin` | same `IPcmAudioPlugin` chain as the output side |
| `Lost` / `Recovered` | device loss events (posted on the logic thread) |
| `Dispose()` | stop and release |

## Formats

- `CreateInput(new AudioDeviceCreateInfo { DeviceId = "PulseAudio:Monitor of ..." , Channels = 2, SampleRate = 48000 })`.
- With `null` / `-1` values the format is decided automatically: channels and
  sample rate are passed through as "device native" to the backend (e.g. 2 ch /
  192 kHz on some devices) and the negotiated result is used for the ring buffer
  and `ChannelCount` / `SampleRate`. Pass explicit values to force a format.
- Input device IDs have the same `Backend:DeviceName` form as output devices
  (`PulseAudio:Default`, `ALSA:Default`, ...; same-named duplicates get `#2`, `#3`).

## Behaviour details

- The ring buffer capacity is 2 seconds (48 kHz × 2); overflow drops the oldest
  data (real-time monitoring).
- `Read` returns the number of frames actually copied; frames are interleaved
  float32 (`destination.Length / ChannelCount` frames max).
- `OpenStream()` returns an `IPollablePcmStream` implementation: `PollRead`
  never blocks (0 = temporarily no data, not end of stream), `IsEnded` becomes
  true once the input is stopped/disposed and the buffer is drained.
- If the input stream underruns while playing through a channel, the mixer writes
  silence for the missing frames and continues when data arrives (no blocking of
  the mixing thread).
- Input plugins and the input `Volume` run inside the capture callback (`PushFrames`),
  on the frames before they enter the ring buffer and level metering.

## Device loss

- `Lost` switches the input to `Lost`; frames currently in the ring buffer can
  still be read.
- Recovery probes every 500 ms (reopening the device if needed) and raises
  `Recovered`.
- The virtual software backend's input can generate a test tone
  (`VirtualAudioInput.ToneFrequency` / `ToneAmplitude`) instead of silence.

## Next

- [Audio Graph](Audio-Graph)
- [Audio Plugins](Audio-Plugins)
- [Audio Backends](Audio-Backends)
