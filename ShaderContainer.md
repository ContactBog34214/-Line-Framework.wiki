# ShaderContainer

把子树的顶点先渲染到一张离屏材质，再用自定义顶点 / 片元着色器处理，最后作为一个 quad 合成回父容器。

## 创建

```csharp
var box = new ShaderContainer(
    device: gpuModule.Device,              // 渲染线程所属设备
    quadLayout: renderer.ResourceLayout,   // 主渲染器的资源布局
    whiteResourceSet: renderer.DefaultResourceSet,
    vertexShaderSource: vertexGlsl,
    fragmentShaderSource: fragmentGlsl,
    uiSizeProvider: () => ui.RootSize,     // 材质按窗口大小分配
    materialUniformBytes: 32,              // 可选：材质参数 UBO
    materialBufferCount: 2,                // 交换链槽位，默认 2
    immediateMode: false
)
{
    Position = new Coord2(Vector2.Zero, new Vector2(0.5f, 0.5f)),
    Origin = new Vector2(0.5f, 0.5f),
    Size = new Coord2(new Vector2(400), Vector2.Zero),
    Children = [ /* 普通控件 */ ],
};
```

## 着色器约定

顶点布局固定为 32 字节：

```glsl
layout(location = 0) in vec2 Position; // 已是 NDC
layout(location = 1) in vec4 Color;
layout(location = 2) in vec2 UV;
```

纹理与材质参数：

```glsl
layout(set = 0, binding = 0) uniform sampler2D _texture;

layout(set = 1, binding = 0, std140) uniform Material
{
    vec4 Tint;   // 16
    float Time;  // 4 + 12 补齐，共 32 字节
} material;
```

C# 侧用 `SetUniforms(ReadOnlySpan<byte>)` 整块更新，长度必须等于 `MaterialUniformSizeInBytes`。
写入只标脏，真正的 GPU 上传发生在下一次材质渲染。

## 交换链与呈现

- `materialBufferCount = 1`：本帧同步等待材质完成再呈现；
- `> 1`：渲染写入下一个槽位，槽位的 fence 完成后才提升为呈现目标；
- `immediateMode = true`：跳过延迟呈现，本帧渲完本帧用。

后端支持 `IGraphicsDeviceFences` 时会取得真实的完成信号；不支持时退回“下一帧”假设。GPU 仍是单队列串行，fence 解决的是呈现时机，不是并行渲染。

## 裁剪

- 材质 pass 使用**容器自己的 `UIClipItem`**（局部空间，随容器旋转，不重裁）；
- 祖级裁剪由合成 quad 在屏幕空间完成；
- 容器完全在裁剪区外时跳过材质渲染。

## 材质尺寸

默认按 `uiSizeProvider()`（通常是窗口尺寸）分配一张只增不减的画布，内容按当前像素大小画在左上角并在合成时按 UV 子区域采样。缩放动画不会每帧重建纹理。

## 演示

`SimpleGame --shaderContainer` 使用扫描线 + 暖色偏移 shader；
`--shaderClip` 改用 3×3 高斯模糊，并展示随容器旋转的自身裁剪框。
