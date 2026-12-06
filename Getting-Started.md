# 快速开始

## 环境

- .NET 10 SDK
- Linux 需要 SDL3 运行库（NuGet 的 `SDL3-CS.Linux` 会带原生库）

## 构建

```bash
dotnet build LineFramework.sln
```

## 运行示例

```bash
dotnet run --project SimpleGame.Desktop
```

`SimpleGame.Desktop` 的参数会原样传给 `SimpleGame`：

| 参数 | 作用 |
| --- | --- |
| `--virtualGpu` | 用 `VirtualGPUDevice` 包裹真实设备（Veldrid） |
| `--sdl3gpu` | 使用 SDL3 GPU 后端（默认是 Veldrid） |
| `--shaderContainer` | SpinnerBox 改为 `ShaderContainer` 离屏渲染 |
| `--shaderBuffers=N` | 材质交换链槽位数（默认 2） |
| `--shaderImmediate` | ShaderContainer 即时模式（同步等待渲染完成） |
| `--shaderClip` | 容器自身裁剪 + 3×3 高斯模糊 shader 演示 |
| `--uiWindow` | 嵌套 `UIWindow` 演示 |
| `--vsync` | UIWindow 按模拟刷新率节流 |
| `--noRelativeMouse` | 关闭相对鼠标（测试 / 录屏用） |
| `--syntheticInput` | 注入合成鼠标/触摸事件做自动化验证 |
| `--uiDiagnostics` | 打开 UIRenderer 诊断日志（默认关闭） |
| `--exitAfter=<ms>` | 到点自动关窗，走完整 Dispose 路径 |

常见组合：

```bash
# 虚拟 GPU + 离屏材质 + 嵌套窗口
dotnet run --project SimpleGame.Desktop -- --virtualGpu --shaderContainer --uiWindow

# 模糊 shader + 旋转裁剪框
dotnet run --project SimpleGame.Desktop -- --virtualGpu --shaderContainer --shaderClip

# SDL3 后端 + 虚拟 GPU（验证 SDL3 fence 路径）
dotnet run --project SimpleGame.Desktop -- --sdl3gpu --virtualGpu
```
