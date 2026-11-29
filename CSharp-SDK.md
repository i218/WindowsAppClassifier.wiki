# C# SDK

## Capture one snapshot from main

`CaptureAsync` and `ObserveAsync` are available from the current source branch. They are newer than release 1.0.0.

```csharp
using WindowsAppClassifier;

var monitor = new AppMonitor();
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));
var snapshot = await monitor.CaptureAsync(timeout.Token);

bool gameIsRunning = snapshot.Apps.Any(app => app.Category == AppCategories.Game);
```

`CaptureAsync` waits for the first successful scan and stops before returning. Use a timeout when the caller needs a bounded wait. A monitor can be used again after a capture finishes.

## Observe changes from main

```csharp
using WindowsAppClassifier;

var monitor = new AppMonitor(interval: TimeSpan.FromSeconds(2));

await foreach (var update in monitor.ObserveAsync(stoppingToken))
{
    ApplyLiveState(update.Snapshot, update.Changes);
}
```

Cancelling or leaving the loop stops the scan. Call only one owning method on each monitor at a time. Additional consumers can use `WatchAsync` with their own cancellation tokens while the scan is active.

## Host-managed lifetime and release 1.0.0

Use `RunAsync` once to own the scan separately from subscriptions. Each caller of `WatchAsync` controls only its subscription. This pattern also works with release 1.0.0.

```csharp
using WindowsAppClassifier;

var monitor = new AppMonitor();
using var lifetime = CancellationTokenSource.CreateLinkedTokenSource(stoppingToken);
var scan = monitor.RunAsync(lifetime.Token);
try
{
    await foreach (var update in monitor.WatchAsync(lifetime.Token))
    {
        ApplyLiveState(update.Snapshot, update.Changes);
    }
}
catch (OperationCanceledException) when (lifetime.IsCancellationRequested)
{
}
finally
{
    await lifetime.CancelAsync();
    await scan;
}
```

In both examples, `ApplyLiveState` belongs to the host. Dispatch UI state changes to the UI thread if needed.

## Snapshot and event behavior

- `Current` is null before the first successful scan and after shutdown. A failed scan preserves the previous successful snapshot.
- The scan delay defaults to one second and supports values between 100 milliseconds and one minute. Processes that start and stop between scans can be missed.
- The first update has `IsInitial=true` and an empty change list. Subsequent updates report `Started`, `Stopped`, and `Updated` relative to the last snapshot that subscriber received.
- Slow subscribers can miss intermediate states. Use each snapshot as the complete current state. Create a new subscription after a monitor restart.
- A record contains an opaque ID, display name, category, and optional local provider metadata. Its ID is stable until the record disappears from a successful scan or the monitor stops.

The [console example](https://github.com/i218/WindowsAppClassifier/tree/main/examples/DirectIntegration) includes Ctrl+C shutdown. See [Rules and Providers](https://github.com/i218/WindowsAppClassifier/wiki/Rules-and-Providers) for custom categories.
