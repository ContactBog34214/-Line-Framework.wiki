<h2><span>Overview</span></h2><p class="ds-markdown-paragraph"><strong><span>Line.Framework</span></strong><span>
 is a cross-platform game framework written in C#, with a focus on 
rhythm game development. Its architecture is heavily inspired by </span><code>osu!framework</code><span>, providing a modular, thread‑safe audio subsystem, a custom game loop, and cross‑platform support using </span><code>Veldrid</code><span> (graphics) and </span><code>SDL2</code><span> (windowing/input).</span></p><p class="ds-markdown-paragraph"><span>The </span><strong><span>Audio</span></strong><span> module is a standalone, low‑latency audio engine built on top of </span><a href="https://github.com/ManagedBass/ManagedBass" target="_blank" rel="noreferrer"><span>ManagedBass</span></a><span>
 (a .NET wrapper for the BASS audio library). It runs on a dedicated 
audio thread, supports high‑precision playback, automatic device 
switching on hot‑plug, and seamless resource management.</span></p><hr><h2><span>Core Concepts</span></h2><ul><li><p class="ds-markdown-paragraph"><strong><span>AudioThread</span></strong><span>
 – Dedicated background thread that initializes/manages BASS, processes 
all audio commands, and provides cross‑platform native library 
resolution.</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>AudioManager</span></strong><span> – Main entry point used by game code. Handles loading/unloading of tracks, device enumeration/switching, and global shutdown.</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Track</span></strong><span> – Represents a long audio stream (e.g., background music). Supports play/pause/stop, volume, seeking, and disposal.</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Sample</span></strong><span> – Represents short sound effects (e.g., hit sounds). Optimised for low‑latency playback with multiple concurrent instances.</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>IAudioPlayable</span></strong><span> – Common interface implemented by </span><code>Track</code><span> and </span><code>Sample</code><span> (Play, Pause, Stop, Volume).</span></p></li></ul><hr><h2><span>Getting Started</span></h2><h3><span>Installation (Project References)</span></h3><p class="ds-markdown-paragraph"><span>The </span><code>Line.Framework</code><span> solution consists of three projects:</span></p><ul><li><p class="ds-markdown-paragraph"><code>Line.Framework</code><span> – core game framework (contains </span><code>Audio</code><span>, </span><code>Graphics</code><span>, etc.)</span></p></li><li><p class="ds-markdown-paragraph"><code>Line.Framework.NativeLibs</code><span> – platform‑specific native BASS libraries (copied to output)</span></p></li><li><p class="ds-markdown-paragraph"><code>SimpleGame</code><span> – example game project</span></p></li></ul><p class="ds-markdown-paragraph"><span>To use the audio system, add a project reference to </span><code>Line.Framework</code><span> (which includes the </span><code>Audio</code><span> module) and ensure </span><code>Line.Framework.NativeLibs</code><span> is referenced by your game project.</span></p><h3><span>Basic Usage Example</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token keyword">using</span> <span class="token namespace">Line<span class="token punctuation">.</span>Framework<span class="token punctuation">.</span>Audio</span><span class="token punctuation">;</span></span>
<span></span>
<span><span class="token keyword">class</span> <span class="token class-name">MyGame</span></span>
<span><span class="token punctuation">{</span></span>
<span>    <span class="token keyword">static</span> <span class="token return-type class-name"><span class="token keyword">void</span></span> <span class="token function">Main</span><span class="token punctuation">(</span><span class="token punctuation">)</span></span>
<span>    <span class="token punctuation">{</span></span>
<span>        <span class="token keyword">using</span> <span class="token punctuation">(</span><span class="token class-name"><span class="token keyword">var</span></span> audio <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token constructor-invocation class-name">AudioManager</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span></span>
<span>        <span class="token punctuation">{</span></span>
<span>            <span class="token comment">// Load a track</span></span>
<span>            <span class="token class-name"><span class="token keyword">var</span></span> bgm <span class="token operator">=</span> audio<span class="token punctuation">.</span><span class="token function">LoadTrack</span><span class="token punctuation">(</span><span class="token string">"menu"</span><span class="token punctuation">,</span> <span class="token string">"menu_music.ogg"</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>            bgm<span class="token punctuation">.</span><span class="token function">Play</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span></span>
<span>            <span class="token comment">// Load and play a hit sound</span></span>
<span>            <span class="token class-name"><span class="token keyword">var</span></span> hitSound <span class="token operator">=</span> audio<span class="token punctuation">.</span><span class="token function">LoadSample</span><span class="token punctuation">(</span><span class="token string">"hit"</span><span class="token punctuation">,</span> <span class="token string">"hit.wav"</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>            hitSound<span class="token punctuation">.</span><span class="token function">Play</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span></span>
<span>            Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span><span class="token string">"Press Enter to stop..."</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>            Console<span class="token punctuation">.</span><span class="token function">ReadLine</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span></span>
<span>            <span class="token comment">// AudioManager.Dispose() automatically stops and releases all resources</span></span>
<span>        <span class="token punctuation">}</span></span>
<span>    <span class="token punctuation">}</span></span>
<span><span class="token punctuation">}</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><h3><span>Platform‑Specific Native Libraries</span></h3><p class="ds-markdown-paragraph"><code>Line.Framework.NativeLibs</code><span> contains the BASS native libraries in the following structure:</span></p><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">text</span></div></div></div></div><pre><span>runtimes/</span>
<span>  win/x86_64/bass.dll</span>
<span>  linux/x86_64/libbass.so</span>
<span>  osx/libbass.dylib</span>
<span>  android/...   (for mobile)</span>
<span>  ios/...</span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><p class="ds-markdown-paragraph"><span>The </span><code>AudioThread</code><span> uses a custom </span><code>DllImportResolver</code><span> to locate the correct library at runtime based on the current OS and architecture (</span><code>runtimes/{os}/{arch}/{lib}</code><span>). No manual copying is needed.</span></p><hr><h2><span>API Reference</span></h2><h3><code>AudioManager</code><span> (public)</span></h3><div class="ds-scroll-area ds-scroll-area--show-on-focus-within _1210dd7 c03cafe9"><div class="ds-scroll-area__gutters" style="--container-height: 654px; position: sticky; top: 0px; left: 0px; right: 0px; width: 100%; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; display: block; top: calc(var(--container-height) - 14px); height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 8px; bottom: calc(0px - var(--container-height) + 8px); width: 10px;"></div></div>
Member | Description
-- | --
AudioManager() | Constructor. Starts the audio thread.
Track LoadTrack(string name, string filePath) | Loads a new Track from a file and stores it under name.
Sample LoadSample(string name, string filePath) | Loads a new Sample from a file (short audio).
Track GetTrack(string name) | Retrieves a previously loaded track.
void UnloadTrack(string name) | Unloads and disposes a track.
List<DeviceInfo> GetAudioDevices() | Returns a list of available audio output devices.
bool SwitchDevice(int deviceIndex) | Sets the current output device by index (0‑based).
int CurrentDevice { get; } | Returns the index of the currently active device.
void SwitchToDefaultDevice() | Forces switching to the system default output device. Useful when device hot‑plug is detected.
void Shutdown() | Stops the audio thread, releases all tracks/samples, and frees BASS resources.
void Dispose() | Same as Shutdown().

</div><hr><h2><span>Common Patterns</span></h2><h3><span>Loading and playing a background music track</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token class-name"><span class="token keyword">var</span></span> bgm <span class="token operator">=</span> audio<span class="token punctuation">.</span><span class="token function">LoadTrack</span><span class="token punctuation">(</span><span class="token string">"bgm"</span><span class="token punctuation">,</span> <span class="token string">"song.mp3"</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>bgm<span class="token punctuation">.</span>Volume <span class="token operator">=</span> <span class="token number">0.8f</span><span class="token punctuation">;</span></span>
<span>bgm<span class="token punctuation">.</span><span class="token function">Play</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><h3><span>Looping a track (optional)</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token comment">// No built‑in loop; you can set up an event when the track finishes.</span></span>
<span>bgm<span class="token punctuation">.</span><span class="token function">Play</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span><span class="token comment">// In your game update, check if IsPlaying == false, then bgm.Play() again.</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><h3><span>Playing a hit sound with variable volume and pan</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token class-name"><span class="token keyword">var</span></span> sample <span class="token operator">=</span> audio<span class="token punctuation">.</span><span class="token function">LoadSample</span><span class="token punctuation">(</span><span class="token string">"tap"</span><span class="token punctuation">,</span> <span class="token string">"tap.wav"</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>sample<span class="token punctuation">.</span><span class="token function">Play</span><span class="token punctuation">(</span><span class="token number">0.5f</span><span class="token punctuation">,</span> <span class="token operator">-</span><span class="token number">0.3f</span><span class="token punctuation">)</span><span class="token punctuation">;</span>   <span class="token comment">// left‑leaning, half volume</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><h3><span>Enumerating and switching output devices</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token class-name"><span class="token keyword">var</span></span> devices <span class="token operator">=</span> audio<span class="token punctuation">.</span><span class="token function">GetAudioDevices</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span><span class="token keyword">for</span> <span class="token punctuation">(</span><span class="token class-name"><span class="token keyword">int</span></span> i <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span> i <span class="token operator">&lt;</span> devices<span class="token punctuation">.</span>Count<span class="token punctuation">;</span> i<span class="token operator">++</span><span class="token punctuation">)</span></span>
<span><span class="token punctuation">{</span></span>
<span>    Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span><span class="token interpolation-string"><span class="token string">$"</span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">i</span><span class="token punctuation">}</span></span><span class="token string">: </span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">devices<span class="token punctuation">[</span>i<span class="token punctuation">]</span><span class="token punctuation">.</span>Name</span><span class="token punctuation">}</span></span><span class="token string"> (Default: </span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">devices<span class="token punctuation">[</span>i<span class="token punctuation">]</span><span class="token punctuation">.</span>IsDefault</span><span class="token punctuation">}</span></span><span class="token string">)"</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span>    <span class="token keyword">if</span> <span class="token punctuation">(</span>devices<span class="token punctuation">[</span>i<span class="token punctuation">]</span><span class="token punctuation">.</span>Name <span class="token operator">==</span> <span class="token string">"PipeWire Sound Server"</span><span class="token punctuation">)</span></span>
<span>        audio<span class="token punctuation">.</span><span class="token function">SwitchDevice</span><span class="token punctuation">(</span>i<span class="token punctuation">)</span><span class="token punctuation">;</span></span>
<span><span class="token punctuation">}</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><h3><span>Reacting to device loss (e.g., unplugging headphones)</span></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">csharp</span></div></div></div></div><pre><span><span class="token comment">// AudioThread automatically detects BASS_ERROR_DEVICE and triggers a switch to default device.</span></span>
<span><span class="token comment">// All active tracks are paused and marked for rebuild. When you call Play() again, they are re‑created on the new device.</span></span>
<span><span class="token comment">// You can manually monitor the event by accessing AudioThread.DeviceLost (advanced).</span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><hr><h2><span>Thread Safety Notes</span></h2><ul><li><p class="ds-markdown-paragraph"><span>All audio operations are thread‑safe – you can call </span><code>Play()</code><span>, </span><code>Pause()</code><span>, </span><code>Volume</code><span>, etc. from any thread.</span></p></li><li><p class="ds-markdown-paragraph"><span>Internally, commands are marshaled to the dedicated </span><code>AudioThread</code><span> via a </span><code>BlockingCollection&lt;Action&gt;</code><span>.</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Do not</span></strong><span> call </span><code>Dispose()</code><span> or </span><code>Shutdown()</code><span> from inside a BASS callback; this may cause deadlocks.</span></p></li></ul><hr><h2><span>Project Structure (for GitHub Wiki)</span></h2><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">text</span></div></div></div></div><pre><span>Line.Framework/</span>
<span>├── Line.Framework/</span>
<span>│   ├── Audio/</span>
<span>│   │   ├── AudioManager.cs       // public API</span>
<span>│   │   ├── AudioThread.cs        // internal worker</span>
<span>│   │   ├── Track.cs</span>
<span>│   │   ├── Sample.cs</span>
<span>│   │   └── IAudioPlayable.cs</span>
<span>│   ├── Graphics/                 // (planned) Veldrid renderer</span>
<span>│   └── ...</span>
<span>├── Line.Framework.NativeLibs/</span>
<span>│   └── runtimes/                 // native BASS DLLs</span>
<span>├── SimpleGame/                   // example usage</span>
<span>└── LineFrame.sln</span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><hr><h2><span>Building and Running on Linux</span></h2><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">bash</span></div></div></div></div><pre><span><span class="token function">git</span> clone https://github.com/your-repo/LineFramework.git</span>
<span><span class="token builtin class-name">cd</span> LineFramework</span>
<span>dotnet restore</span>
<span>dotnet build LineFrame.sln</span>
<span><span class="token comment"># Run the sample game</span></span>
<span>dotnet run <span class="token parameter variable">--project</span> SimpleGame/SimpleGame.csproj</span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg></div><p class="ds-markdown-paragraph"><span>Make sure </span><code>alsa-lib</code><span> is installed (Arch: </span><code>sudo pacman -S alsa-lib</code><span>). The native library will be copied automatically from </span><code>Line.Framework.NativeLibs</code><span>.</span></p><hr><h2><span>License</span></h2><p class="ds-markdown-paragraph"><span>Line.Framework is licensed under the MIT License.</span><br><span>ManagedBass is MIT‑licensed, but BASS itself is proprietary – see </span><a href="https://www.un4seen.com/" target="_blank" rel="noreferrer"><span>Un4seen BASS License</span></a><span> for commercial use.</span></p>Overview

Line.Framework is a cross-platform game framework written in C#, with a focus on rhythm game development. Its architecture is heavily inspired by osu!framework, providing a modular, thread‑safe audio subsystem, a custom game loop, and cross‑platform support using Veldrid (graphics) and SDL2 (windowing/input).

The Audio module is a standalone, low‑latency audio engine built on top of [ManagedBass](https://github.com/ManagedBass/ManagedBass) (a .NET wrapper for the BASS audio library). It runs on a dedicated audio thread, supports high‑precision playback, automatic device switching on hot‑plug, and seamless resource management.
Core Concepts

    AudioThread – Dedicated background thread that initializes/manages BASS, processes all audio commands, and provides cross‑platform native library resolution.

    AudioManager – Main entry point used by game code. Handles loading/unloading of tracks, device enumeration/switching, and global shutdown.

    Track – Represents a long audio stream (e.g., background music). Supports play/pause/stop, volume, seeking, and disposal.

    Sample – Represents short sound effects (e.g., hit sounds). Optimised for low‑latency playback with multiple concurrent instances.

    IAudioPlayable – Common interface implemented by Track and Sample (Play, Pause, Stop, Volume).

Getting Started
Installation (Project References)

The Line.Framework solution consists of three projects:

    Line.Framework – core game framework (contains Audio, Graphics, etc.)

    Line.Framework.NativeLibs – platform‑specific native BASS libraries (copied to output)

    SimpleGame – example game project

To use the audio system, add a project reference to Line.Framework (which includes the Audio module) and ensure Line.Framework.NativeLibs is referenced by your game project.
Basic Usage Example
csharp

using Line.Framework.Audio;

class MyGame
{
    static void Main()
    {
        using (var audio = new AudioManager())
        {
            // Load a track
            var bgm = audio.LoadTrack("menu", "menu_music.ogg");
            bgm.Play();

            // Load and play a hit sound
            var hitSound = audio.LoadSample("hit", "hit.wav");
            hitSound.Play();

            Console.WriteLine("Press Enter to stop...");
            Console.ReadLine();

            // AudioManager.Dispose() automatically stops and releases all resources
        }
    }
}

Platform‑Specific Native Libraries

Line.Framework.NativeLibs contains the BASS native libraries in the following structure:
text

runtimes/
  win/x86_64/bass.dll
  linux/x86_64/libbass.so
  osx/libbass.dylib
  android/...   (for mobile)
  ios/...

The AudioThread uses a custom DllImportResolver to locate the correct library at runtime based on the current OS and architecture (runtimes/{os}/{arch}/{lib}). No manual copying is needed.
API Reference
AudioManager (public)
Member	Description
AudioManager()	Constructor. Starts the audio thread.
Track LoadTrack(string name, string filePath)	Loads a new Track from a file and stores it under name.
Sample LoadSample(string name, string filePath)	Loads a new Sample from a file (short audio).
Track GetTrack(string name)	Retrieves a previously loaded track.
void UnloadTrack(string name)	Unloads and disposes a track.
List<DeviceInfo> GetAudioDevices()	Returns a list of available audio output devices.
bool SwitchDevice(int deviceIndex)	Sets the current output device by index (0‑based).
int CurrentDevice { get; }	Returns the index of the currently active device.
void SwitchToDefaultDevice()	Forces switching to the system default output device. Useful when device hot‑plug is detected.
void Shutdown()	Stops the audio thread, releases all tracks/samples, and frees BASS resources.
void Dispose()	Same as Shutdown().
Track (implements IAudioPlayable, IDisposable)
Member	Description
void Play()	Starts or resumes playback.
void Pause()	Pauses playback.
void Stop()	Stops and resets position to the beginning.
float Volume { get; set; }	Volume level (0.0 – 1.0).
double CurrentTime { get; }	Current playback position in seconds.
void Seek(double seconds)	Jumps to a specific position.
bool IsPlaying { get; }	Returns true if the track is currently playing.
void Dispose()	Frees the underlying BASS stream.
Sample (implements IAudioPlayable, IDisposable)
Member	Description
void Play()	Plays the sample (one‑shot).
void Play(float volume, float pan = 0f)	Plays with volume (0‑1) and pan (-1 left, +1 right).
void Pause() – not applicable (throws NotSupportedException).	
void Stop() – stops playback of the most recent channel (limited).	
float Volume { get; set; }	Sets the volume for future plays (not for currently playing instances).
void Dispose()	Unloads the sample from memory.
IAudioPlayable (interface)
csharp

public interface IAudioPlayable
{
    void Play();
    void Pause();
    void Stop();
    float Volume { get; set; }
}

DeviceInfo (from ManagedBass)
Property	Description
string Name	Friendly name of the device (e.g., "PipeWire Sound Server").
bool IsEnabled	true if the device is available.
bool IsDefault	true if it is the system default output.
int Index	Device index (may be missing in older ManagedBass versions; use loop index instead).
Common Patterns
Loading and playing a background music track
csharp

var bgm = audio.LoadTrack("bgm", "song.mp3");
bgm.Volume = 0.8f;
bgm.Play();

Looping a track (optional)
csharp

// No built‑in loop; you can set up an event when the track finishes.
bgm.Play();
// In your game update, check if IsPlaying == false, then bgm.Play() again.

Playing a hit sound with variable volume and pan
csharp

var sample = audio.LoadSample("tap", "tap.wav");
sample.Play(0.5f, -0.3f);   // left‑leaning, half volume

Enumerating and switching output devices
csharp

var devices = audio.GetAudioDevices();
for (int i = 0; i < devices.Count; i++)
{
    Console.WriteLine($"{i}: {devices[i].Name} (Default: {devices[i].IsDefault})");
    if (devices[i].Name == "PipeWire Sound Server")
        audio.SwitchDevice(i);
}

Reacting to device loss (e.g., unplugging headphones)
csharp

// AudioThread automatically detects BASS_ERROR_DEVICE and triggers a switch to default device.
// All active tracks are paused and marked for rebuild. When you call Play() again, they are re‑created on the new device.
// You can manually monitor the event by accessing AudioThread.DeviceLost (advanced).

Thread Safety Notes

    All audio operations are thread‑safe – you can call Play(), Pause(), Volume, etc. from any thread.

    Internally, commands are marshaled to the dedicated AudioThread via a BlockingCollection<Action>.

    Do not call Dispose() or Shutdown() from inside a BASS callback; this may cause deadlocks.

Project Structure (for GitHub Wiki)
text

Line.Framework/
├── Line.Framework/
│   ├── Audio/
│   │   ├── AudioManager.cs       // public API
│   │   ├── AudioThread.cs        // internal worker
│   │   ├── Track.cs
│   │   ├── Sample.cs
│   │   └── IAudioPlayable.cs
│   ├── Graphics/                 // (planned) Veldrid renderer
│   └── ...
├── Line.Framework.NativeLibs/
│   └── runtimes/                 // native BASS DLLs
├── SimpleGame/                   // example usage
└── LineFrame.sln

Building and Running on Linux
bash

git clone https://github.com/your-repo/LineFramework.git
cd LineFramework
dotnet restore
dotnet build LineFrame.sln
# Run the sample game
dotnet run --project SimpleGame/SimpleGame.csproj

Make sure alsa-lib is installed (Arch: sudo pacman -S alsa-lib). The native library will be copied automatically from Line.Framework.NativeLibs.
License

Line.Framework is licensed under the MIT License.
ManagedBass is MIT‑licensed, but BASS itself is proprietary – see [Un4seen BASS License](https://www.un4seen.com/) for commercial use.