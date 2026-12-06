# Entry and Cancellation

`Entry` is a façade; the actual thread scheduling and cancellation state live in
`EntryHandle`.

## Running an application

```csharp
await Entry.Run(async (handle, args) =>
{
    Entry.AddFunc(ct => { /* main-thread tick */ }, 60);
    await Task.Delay(Timeout.Infinite, handle.Token);
}, args);
```

- The root call drives the shared main-thread pump.
- When called in a context that already has `EntryHandle.Current`, it creates a
  child handle that only awaits its own main task and does not start a second
  pump.
- `Entry.DoOnMainThread` / `AddFunc` / `RemoveFunc` / `UpdateFunc` all post to the
  *current* handle.

## Cancellation semantics

| Operation | Behaviour |
| --- | --- |
| `handle.Cancel()` | Cancels this handle and all descendants; leaves the parent alone |
| `handle.CancelOther()` | Cancels live handles outside this handle's subtree; authority only |
| `handle.CancelAll()` | Cancels every live handle, including itself; authority only |
| `Entry.Cancel()` | Cancels the current handle |
| `Entry.ForceStop()` | Cancels and removes the handle from the registry |

- The authority handle is the outermost live handle.
- A non-authority handle calling the above enters `Trap`; refusal throws
  `EntryAccessViolationException`.
- Cancelling a parent cascades to descendants; `CancelOther` always protects the
  caller's own subtree.

## Nested applications

`UIWindow.RunNested` hosts the inner application on a child handle:

- Disposing the window calls `Cancel()` on it.
- Stopping the inner task never affects the outer application.
- Must be called while `EntryHandle.Current != null`; otherwise it would create a
  new root handle and synchronously drive the main-thread pump.

## Diagnostics

- `EntryHandle.ActiveHandles` — currently live handles.
- `EntryHandle.Authority` — the authority handle.
- `handle.Parent` / `handle.Children` — hierarchy.
- `handle.IsRunning` / `IsStopped`.
