# 图形与虚拟设备

## 抽象层

`IGraphicsDevice` 只描述**一个后端实例**：

- `ResourceFactory`：创建纹理、缓冲、管线、交换链；
- `SubmitCommands` / `WaitForIdle`；
- `DisposeWhenIdle`：释放仍可能被 GPU 引用的资源；
- `Capabilities`。

命令列表、资源、管线都由抽象接口表达，Veldrid 与 SDL3 各有一套实现。

## 后端差异

| 能力 | Veldrid | SDL3 |
| --- | --- | --- |
| 交换链 | 独立对象 | 提交时从窗口取得 |
| 提交 | `SubmitCommands` | 提交同时呈现 |
| fence | 先建 fence 再提交 | 提交时取得 fence |
| 资源延迟释放 | 等设备空闲 | 驱动内部延迟回收 |

`IGraphicsDeviceFences` 是可选能力接口：

```csharp
IGraphicsFence? fence = fences.SubmitCommandsAndAcquireFence(commandList);
if (fence != null && fence.IsSignaled) { /* 该次提交已完成 */ }
```

`Wait()` 只等待这一次提交，不会打空整条管线。

## VirtualGPUDevice

一个真实设备可以被多个使用方共享，但“谁创建、谁释放”需要对象边界：

```csharp
var virtualDevice = new VirtualGPUDevice(realDevice, "UIWindow/Demo");
```

- 通过 `virtualDevice.ResourceFactory` 创建的资源都登记在虚拟设备名下；
- `Dispose` 时逆序释放自己名下的资源，**不释放父设备**；
- 父设备实现 `IGraphicsDeviceLifetime` 时，父设备销毁前会自动先释放虚拟设备；
- 嵌套虚拟设备按“内层先释放”的顺序回收。

### 延迟释放

`DisposeWhenIdle(resource)`：

- 父设备支持 fence：资源挂在覆盖它最后一次使用的提交上，fence 完成后立即释放；
- 否则退回父设备的 `DisposeWhenIdle`（可能等待设备空闲）。

诊断属性：`TrackedResourceCount`、`PendingSubmissionCount`、`SupportsFences`。

## 窗口与线程

SDL 的窗口操作应发生在创建窗口的线程上，而渲染线程每帧读取尺寸：

- `SDL3Window` 用缓存暴露 `Size` / `PixelSize` / `Position` / `Title` / `Visible` / `FullScreen` / 焦点状态；
- setter 立即更新缓存，再把 SDL 调用排到窗口线程；
- `WindowResized` / `WindowMoved` / `WindowPixelSizeChanged` 等事件刷新缓存；
- `SetIcon` 的 surface 创建与 `SetWindowIcon` 也在窗口线程执行。

`PixelSize` 与逻辑尺寸不同，HiDPI 下必须用像素尺寸创建交换链。
