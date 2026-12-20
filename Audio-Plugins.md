# Audio Plugins

Plugins are effects that can be attached to an `IAudioGroup`, an `IAudio` or an
`IAudioInput`.

## Quick start

```csharp
// built-in PCM plugins
var lowPass = new LowPassPlugin(1200f);
audio.AddPlugin(lowPass);          // or group.AddPlugin(...)
lowPass.Enabled = false;           // bypass without detaching
lowPass.Dispose();                 // auto-detaches from every node it was attached to

// rate plugin (resampling, changes pitch too) on an audio or a whole group
var speed = new SpeedPlugin(1.25f);
group.AddPlugin(speed);            // whole subtree plays 1.25× faster

// input plugins use the same IPcmAudioPlugin chain
input.AddPlugin(new GainPlugin(0.5f));
```

## Contract

- `IAudioPlugin : IDisposable`
  - `Name`, `Enabled` (bypass), `IsDisposed`
  - `event Disposed` — raised on `Dispose`; nodes use it to auto-detach.
- `AudioPlugin` — base class implementing the common part (Enabled, disposal,
  `Disposed` event, `OnDispose()` hook).
- `IPcmAudioPlugin : IAudioPlugin`
  - `void Process(Span<float> samples, int channels, int sampleRate)` — in-place
    processing of interleaved float frames.
  - Called on the mixing thread; parameters may be changed from other threads
    (use volatile fields / `DynamicValue`).

Attachment rules:

- `node.AddPlugin(plugin)` — same plugin twice on the same node throws; the same
  node list order is the processing order.
- `node.RemovePlugin(plugin)` returns whether it was attached.
- Plugins are **not disposed by the node or the system** — the developer decides
  when to dispose. Disposal removes them from all nodes they were attached to.
- A stateful plugin instance (filters, delay lines) must not be attached to more
  than one node at the same time — create a separate instance per node.
  (Currently not enforced by code.)

## Built-in plugins (`Line.Framework/Audio/Plugins`)

| Plugin | Parameters | Notes |
| --- | --- | --- |
| `GainPlugin` | `Gain` (linear, 0..16) | scales samples |
| `PanPlugin` | `Pan` (-1 left .. 1 right) | stereo only, constant-power pan |
| `LowPassPlugin` | `CutoffHz` | first-order RC, per-channel state |
| `HighPassPlugin` | `CutoffHz` | first-order RC, per-channel state |
| `DelayPlugin` | `DelayMs`, `Feedback`, `Mix` | per-channel delay line; resizes when delay changes |
| `SpeedPlugin` | `Speed` (0.05..8) | rate plugin (see below) |

All PCM plugins are safe to attach to groups, audios and inputs.

## SpeedPlugin

- A **rate plugin**, not a PCM plugin: it does not implement `IPcmAudioPlugin`.
- Attached to an `IAudio`: multiplies that instance's playback rate by `Speed`.
- Attached to an `IAudioGroup`: multiplies the whole subtree's rate by `Speed`
  (nested groups multiply).
- Implemented as resampling at the read-rate level (no per-block artefacts, no
  extra buffering): changing speed changes pitch as well
  (`IAudio.Speed × 2^(IAudio.Pitch/12) × SpeedPlugin products`).
- No effect on `IAudioInput` (inputs have no playback rate).

## Writing a custom PCM plugin

```csharp
public sealed class InvertPlugin : AudioPlugin, IPcmAudioPlugin
{
    public override string Name => "Invert";

    public void Process(Span<float> samples, int channels, int sampleRate)
    {
        for (int i = 0; i < samples.Length; i++)
            samples[i] = -samples[i];
    }
}
```

Use `volatile` fields for parameters read inside `Process`; allocate buffers
lazily inside `Process` (it is called with varying frame counts).

## Next

- [Audio Graph](Audio-Graph)
- [Audio Input](Audio-Input)
