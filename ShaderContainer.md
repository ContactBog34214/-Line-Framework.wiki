# ShaderContainer

`ShaderContainer` renders its subtree into an offscreen material with custom
vertex / fragment shaders, then composites that material as a single quad.

## Creating one

```csharp
var box = new ShaderContainer(
    device: gpuModule.Device,              // device of the render thread
    quadLayout: renderer.ResourceLayout,   // layout used by the main renderer
    whiteResourceSet: renderer.DefaultResourceSet,
    vertexShaderSource: vertexGlsl,
    fragmentShaderSource: fragmentGlsl,
    uiSizeProvider: () => ui.RootSize,     // material follows the window size
    materialUniformBytes: 32,              // optional material UBO
    materialBufferCount: 2,                // swapchain slots, default 2
    immediateMode: false
)
{
    Position = new Coord2(Vector2.Zero, new Vector2(0.5f, 0.5f)),
    Origin = new Vector2(0.5f, 0.5f),
    Size = new Coord2(new Vector2(400), Vector2.Zero),
    Children = [ /* ordinary widgets */ ],
};
```

## Shader contract

Vertex layout is fixed at 32 bytes:

```glsl
layout(location = 0) in vec2 Position; // already in NDC
layout(location = 1) in vec4 Color;
layout(location = 2) in vec2 UV;
```

Texture and material parameters:

```glsl
layout(set = 0, binding = 0) uniform sampler2D _texture;

layout(set = 1, binding = 0, std140) uniform Material
{
    vec4 Tint;   // 16 bytes
    float Time;  // 4 bytes + 12 bytes padding = 32
} material;
```

Update from C# with `SetUniforms(ReadOnlySpan<byte>)`. The length must equal
`MaterialUniformSizeInBytes`. Writes only mark the material dirty; the GPU upload
happens on the next material render.

## Swapchain and presentation

- `materialBufferCount = 1`: waits for the material to complete before presenting.
- `> 1`: renders into the next slot and promotes it once that submission's fence
  signals.
- `immediateMode = true`: skips deferred presentation and presents the new
  material in the same frame.

When the device implements `IGraphicsDeviceFences` the real completion signal is
used. The GPU queue is still serialized; fences decide *when* to present, not
whether work runs in parallel.

## Clipping

- The material pass uses the container's own `UIClipItem` (local space, rotates
  with the container, no per-frame re-clipping).
- Ancestor clipping is applied to the composited quad in screen space.
- When the container is entirely outside the clip region the material pass is
  skipped.

## Material size

By default the material canvas follows `uiSizeProvider()` (usually the window
size). The content is drawn at the current pixel size in the top-left corner and
sampled through a UV sub-rect. Zooming therefore does not recreate the texture
every frame.

## Demos

- `SimpleGame --shaderContainer` — scanline + warm tint shader.
- `SimpleGame --shaderClip` — 3×3 Gaussian blur with a rotating container-local
  clip rectangle.
