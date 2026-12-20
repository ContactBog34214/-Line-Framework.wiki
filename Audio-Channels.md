# Audio Channels

`IAudioChannel` is **audio data**: a PCM stream plus a format description. It
holds no playback state; each `IAudio` created from it has its own position,
state and settings.

## Quick start

```csharp
// The IAudioSystem contract creates channels from Stream or byte[] only
// (encoded audio → decoded file channel; PCM stream/bytes → PCM channel).
var channel = system.CreateChannel(File.ReadAllBytes("music.mp3"));   // or CreateChannel(Stream)
// miniaudio backend convenience for a file path (not part of IAudioSystem):
//   var channel = new MiniaudioAudioSystem().CreateChannel("music.mp3");
// optional: choose the decoder's output sample format before playback starts
if (channel is MiniaudioFileChannel file)
    file.DecodeFormat = AudioFormat.Int16;                  // null = default Float32

// raw PCM wrapped directly (e.g. an input stream)
var pcm = system.CreateChannel(input.OpenStream(), AudioFormat.Float32,
                               input.ChannelCount, input.SampleRate);

// playback instance bound to an output (and optionally a group)
var audio = channel.CreateAudio(output, group);
```

## Members

| Member | Meaning |
| --- | --- |
| `Stream` | underlying PCM data stream (encoding described by `Format`) |
| `Format` | `AudioFormat`: `UInt8 / Int16 / Int24 / Int32 / Float32 (default) / Float64` |
| `ChannelCount` / `SampleRate` | source format (after decoding for file channels) |
| `Length` | duration, or a negative value when unknown (`AudioMath.UnknownLength`, -1 s) |
| `IsDisposeRequested` | `Dispose()` has been called (deferred release) |
| `CreateAudio(output, group = null)` | creates a playback instance |

The mixing pipeline converts incoming samples to float internally; `AudioFormat`
describes how the stream bytes are encoded.

## File channels (`MiniaudioFileChannel`)

- `CreateChannel(Stream)` / `CreateChannel(byte[])` (the `IAudioSystem` contract; path is
  miniaudio's own convenience overload) return a `MiniaudioFileChannel : MiniaudioChannel`
  on the miniaudio backend.
- Decoding is **incremental**: the `MiniaudioDecodeStream` inside holds a
  miniaudio decoder session and a growing `MemoryStream`; chunks (~2048 frames)
  are decoded as playback (or seeking) requires them. `DecodedBytes` exposes the
  decode progress.
- Seek / loop supported: seeking forward decodes on demand; already decoded range
  is direct.
- `DecodeFormat` (`AudioFormat?`, null = `Float32`): sample format produced by the
  decoder (converted by miniaudio while decoding). It can only be changed before
  decoding starts; changing it re-opens the decoder and updates `Format`.
- Length comes from the decoder's reported total frames (Vorbis/unknown may be
  unknown → -1 s until the stream ends).
- Supported built-in decode formats: WAV, FLAC, MP3 (plus anything registered in
  miniaudio).

## PCM stream channels (`MiniaudioChannel` / `VirtualAudioChannel`)

- Wrapper around a caller-provided PCM stream; does not decode.
- Seekable streams are read into memory on creation (length known, seekable).
- Non-seekable streams (pipes, capture streams, e.g. `IAudioInput.OpenStream()`)
  are read incrementally as frames are needed; `Length` is negative (-1 s) until
  the stream ends, then becomes the actual duration.
- Underrun (no data yet) is not treated as end of stream: the mix fills the
  remaining frames with silence and keeps going when data arrives.
- `Position` for a non-seekable channel can only be set within the buffered
  range; beyond that a `NotSupportedException` is thrown.
- **Memory note**: a non-seekable stream channel keeps every frame read so far
  (positions refer to the source timeline), so a long-running loopback grows
  linearly (~384 KB/s for 2 ch / 48 kHz).

## Lifetime

- `Dispose()` puts the channel into **release requested**: live `IAudio`
  instances keep using it; the PCM data and the stream are released when the last
  audio is disposed.
- After `Dispose()`, `CreateAudio` throws `ObjectDisposedException`.
- Channels are created by `IAudioSystem` and removed from the system when
  actually released.

## Resource manager integration

`AudioModule` registers the `"Audio"` resource type (`TAudio : ResourceType` →
`RAudio : IResource`):

```csharp
resourceManager.Create("Audio", "bgm", stream);              // stores encoded bytes
var channel = await resourceManager.GetResource<IAudioChannel>("bgm");  // decodes on Load
```

`RAudio` wraps an `IAudioChannel` (`CanBeFree = true`); releasing the resource
calls `channel.Dispose()` (the deferred-release semantics above still apply).

## Next

- [Audio Graph](Audio-Graph)
- [Audio Input](Audio-Input)
