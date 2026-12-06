# UIWindow（嵌套窗口）

`UIWindow` 同时是 `UIWidget`、`IWindow`、`IGraphicsDevice` 和 `IHost`，用来在 UI 里再开一层“窗口”。

```csharp
var window = new UIWindow(
    parentDevice: gpuModule.Device,
    sampleLayout: rendererModule.ResourceLayout,
    name: "NestedDemo"
)
{
    Position = new Coord2(Vector2.Zero, new Vector2(0.72f, 0.5f)),
    Origin = new Vector2(0.5f, 0.5f),
};

((IWindow)window).Size = new Vector2(300, 220); // 逻辑尺寸

window.Root.AddChild(new UIInput(fontManager) { /* ... */ });
root.AddChild(window);
```

## 三层身份

- **Widget**：父 UI 树里的一个叶子，把交换链材质合成成一个 quad；
- **Window**：向嵌套 Root 暴露尺寸、焦点、事件、resize/close；
- **Device**：从父设备派生 `VirtualGPUDevice`，嵌套层创建的资源归窗口所有，窗口释放时回收。

## 嵌套 Root

- `Root` 不属于父 UI 树，由窗口自己按逻辑尺寸排版、渲染进交换链；
- 输入事件由父级路由转发，坐标自动换算到窗口逻辑坐标；
- 焦点、鼠标悬停、触摸都会转发，触摸按鼠标事件处理但保留 `IsTouch` 标记。

## 渲染与节流

- `BufferCount`：交换链槽位（默认 2），首次渲染前设置；
- `ResolutionScale`：材质渲染倍率（0 = 自动跟随父级缩放）；
- `SyncToVerticalBlank` / `RefreshRate`：按模拟刷新率节流；
- 窗口不可见（自身或祖先隐藏）时降到 1fps，由 `UIWindow.TickHiddenWindows()` 驱动。

## 事件

- 事件队列上限 `MaxQueuedEvents = 65536`，溢出时丢弃最旧一条；
- `PollEvent(out evt, filter)` 支持按条件轮转取出；
- 关闭、resize、焦点事件通过 `IWindow` 事件通知。

## 嵌套应用生命周期

```csharp
await window.RunNested(async (handle, args) =>
{
    Entry.AddFunc(ct => { /* 每个主线程 tick */ }, 60);
    await Task.Delay(Timeout.Infinite, handle.Token);
});
```

- 句柄由 `Entry.Run` 创建；在已有应用上下文里是子句柄；
- 窗口 `Dispose` 时取消该句柄，只停内层应用；
- 必须在 `EntryHandle.Current != null` 的上下文里调用。
