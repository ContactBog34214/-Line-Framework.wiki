# Entry 与取消

`Entry` 是**门面**，真正的线程调度与取消状态在 `EntryHandle`。

## 运行应用

```csharp
await Entry.Run(async (handle, args) =>
{
    Entry.AddFunc(ct => { /* 主线程 tick */ }, 60);
    await Task.Delay(Timeout.Infinite, handle.Token);
}, args);
```

- 根调用负责驱动共享的主线程泵；
- 在已有 `EntryHandle.Current` 的上下文里调用时创建子句柄，只等待自己的主任务，不再启动第二条泵；
- `Entry.DoOnMainThread` / `AddFunc` / `RemoveFunc` / `UpdateFunc` 都投递到“当前句柄”。

## 取消语义

| 操作 | 行为 |
| --- | --- |
| `handle.Cancel()` | 取消本句柄及全部后代，不影响父级 |
| `handle.CancelOther()` | 取消本句柄子树之外的存活句柄，仅权威句柄可用 |
| `handle.CancelAll()` | 取消全部存活句柄（含自己），仅权威句柄可用 |
| `Entry.Cancel()` | 取消当前句柄 |
| `Entry.ForceStop()` | 取消并从句柄表移除 |

- 权威句柄是存活表里最外层的那个；
- 非权威句柄越权调用会进入 `Trap`；拒绝时抛 `EntryAccessViolationException`；
- 取消某个父句柄会级联到后代，`CancelOther` 会保护调用方自己的子树。

## 嵌套应用

`UIWindow.RunNested` 用子句柄承载内层应用：

- 窗口释放时 `Cancel()` 该句柄；
- 内层任务停止不会波及外层应用；
- 必须在 `EntryHandle.Current != null` 的上下文里调用（否则会创建新的根句柄并同步驱动主线程泵）。

## 诊断

- `EntryHandle.ActiveHandles`：当前存活句柄；
- `EntryHandle.Authority`：权威句柄；
- `handle.Parent` / `handle.Children`：层级关系；
- `handle.IsRunning` / `IsStopped`。
