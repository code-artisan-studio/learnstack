---
title: Limiting Work and Channels
sidebar_position: 6
---

Starting 10,000 web calls at once will exhaust connections, or get you blocked by the other service. This lesson shows how to process a lot of work with a fixed limit, and how to pass work safely between parts of a program.

## Choosing a tool

| Situation | Use |
|---|---|
| A known list, no results needed | `Parallel.ForEachAsync` |
| A known list, with results | `SemaphoreSlim` and `Task.WhenAll` |
| Work keeps arriving | A **channel** with workers |
| Heavy calculation on a list | `Parallel.For` or `Parallel.ForEach` |
| Work must survive a restart | A real [message queue](../../../system-design/Messaging/Message%20Queues%20and%20Delivery.md), not memory |

**Limiting how many run at once is not the same as limiting the rate.** Twenty at a time, each taking 10 ms, is 2,000 a second. If a service allows 100 a second, you need a [rate limiter](../../../low-level-design/rate-limiter.md).

## Worked problem: 10,000 items, 20 at a time

If you do not need results, one call is enough:

```csharp
public static class Bulk
{
    public static Task SendAllAsync(
        IEnumerable<int> ids, Func<int, CancellationToken, ValueTask> send, CancellationToken stop) =>
        Parallel.ForEachAsync(ids,
            new ParallelOptions { MaxDegreeOfParallelism = 20, CancellationToken = stop }, send);
```

If you need the results in the original order, use a semaphore. It has a fixed number of places, and each task takes one before it works:

```csharp
    public static async Task<TResult[]> LoadAllAsync<TItem, TResult>(
        IEnumerable<TItem> items, int limit,
        Func<TItem, CancellationToken, Task<TResult>> load, CancellationToken stop)
    {
        using var places = new SemaphoreSlim(limit);

        async Task<TResult> LoadOneAsync(TItem item)
        {
            await places.WaitAsync(stop);
            try
            {
                return await load(item, stop);
            }
            finally
            {
                places.Release();
            }
        }

        // WhenAll keeps the results in the order of the tasks.
        return await Task.WhenAll(items.Select(LoadOneAsync));
    }
}
```

**The two behave differently when an item fails:**

| | `Parallel.ForEachAsync` | Semaphore with `WhenAll` |
|---|---|---|
| Remaining items | **Not started** | All still run |
| Memory | Only the active items | One small task for each item |

For bulk work, one bad item should often not stop the rest. Catch the error for each item and return it as part of the result.

**How do you choose the limit?** Start small, and measure. Increase it while the total speed improves and errors do not. The right number depends on the other service, not on your number of cores.

## Channels

A **channel** is a queue made for async code. Producers write to it, and consumers read from it.

- **Reading** waits without blocking a thread until something arrives.
- **Writing** to a full, bounded channel waits until there is space. This slows down the producer, which is [backpressure](/docs/system-design/Backpressure).

```text
Requests --> [ channel, at most 100 items ] --> Worker 1
                                            --> Worker 2
```

**Always choose a bounded channel**, unless you know that the producer cannot be faster than the consumers. An unbounded one hides the problem until the memory is full.

| When full | Result |
|---|---|
| `Wait` (the default) | The writer waits |
| `DropOldest`, `DropNewest`, `DropWrite` | Items are lost. Good for data where only the latest matters |

## Worked problem: a background worker

**Question:** a web request should answer quickly, and send an email in the background. Limit the queue, handle failures, and finish the remaining work at shutdown.

```csharp
public class BackgroundWorker<T>
{
    private readonly Channel<T> _channel;
    private readonly Task _workers;

    public BackgroundWorker(int capacity, int workers, Func<T, Task> handle, Action<T, Exception> onError)
    {
        _channel = Channel.CreateBounded<T>(capacity);
        _workers = Task.WhenAll(Enumerable.Range(0, workers).Select(_ => Task.Run(async () =>
        {
            // Ends when the channel is completed and empty.
            await foreach (T item in _channel.Reader.ReadAllAsync())
            {
                try
                {
                    await handle(item);
                }
                catch (Exception error)
                {
                    onError(item, error); // one bad item must not stop the worker
                }
            }
        })));
    }

    /// <summary>Returns false when the queue is full or closed. Never waits.</summary>
    public bool TryAdd(T item) => _channel.Writer.TryWrite(item);

    /// <summary>Accepts nothing new, and waits until the remaining work is done.</summary>
    public async Task StopAsync(CancellationToken giveUp = default)
    {
        _channel.Writer.TryComplete();
        await _workers.WaitAsync(giveUp);
    }
}
```

### Decisions to explain

- **`TryAdd` does not wait.** A web request should not hang because the queue is full. Return 503, so that the client can try again later.
- **Errors are handled inside the loop.** If an exception left the loop, that worker would stop. After a few errors, no workers would be left, and the queue would fill up with no clear reason.
- **Shutdown has two parts.** First stop accepting work, then finish what is left. `giveUp` limits the wait, because the platform will end the process anyway after some time.
- **`onError` must not throw**, or it stops the worker too.

**What if the process crashes?** Everything in the channel is lost. That may be fine for a cache refresh, but not for an order confirmation. For important work, save it first, or use a real queue. **Say this before the interviewer asks.**

In ASP.NET Core, put the reading loop in a `BackgroundService`. It is a singleton, so create a **new dependency injection scope for each item** when you need something like a `DbContext`.

## Order

With one worker, items are handled in order. With several, they are not. If order matters for each customer, use one channel for each group of customers, chosen by a hash of the customer ID.

## The tests

```csharp
/// <summary>Records the highest number of calls that were active at the same time.</summary>
public class ActiveCounter
{
    private int _active, _highest;
    public int Highest => _highest;

    public async Task RunAsync()
    {
        int now = Interlocked.Increment(ref _active);
        int seen;
        while (now > (seen = _highest) && Interlocked.CompareExchange(ref _highest, now, seen) != seen) { }
        await Task.Delay(5);
        Interlocked.Decrement(ref _active);
    }
}

public class ChannelTests
{
    [Fact]
    public async Task Never_runs_more_than_the_limit()
    {
        var sending = new ActiveCounter();
        int sent = 0;
        await Bulk.SendAllAsync(Enumerable.Range(0, 200), async (_, _) =>
        {
            await sending.RunAsync();
            Interlocked.Increment(ref sent);
        }, default);
        Assert.Equal(200, sent);
        Assert.InRange(sending.Highest, 2, 20);

        var loading = new ActiveCounter();
        int[] results = await Bulk.LoadAllAsync(Enumerable.Range(0, 200), 7, async (id, _) =>
        {
            await loading.RunAsync();
            return id * 2;
        }, default);
        Assert.Equal(Enumerable.Range(0, 200).Select(id => id * 2), results); // original order
        Assert.InRange(loading.Highest, 2, 7);
    }

    [Fact]
    public async Task A_bad_item_does_not_stop_the_worker()
    {
        var done = new ConcurrentBag<int>();
        var failed = new ConcurrentBag<int>();
        var worker = new BackgroundWorker<int>(100, workers: 2, async item =>
        {
            await Task.Yield();
            if (item % 10 == 0) throw new InvalidOperationException();
            done.Add(item);
        }, (item, _) => failed.Add(item));

        for (int i = 0; i < 100; i++) Assert.True(worker.TryAdd(i));
        await worker.StopAsync().WaitAsync(TimeSpan.FromSeconds(10));

        Assert.Equal(90, done.Count); // everything was finished before stopping
        Assert.Equal(10, failed.Count);
        Assert.False(worker.TryAdd(1)); // closed
    }

    [Fact]
    public async Task A_full_queue_refuses_new_work()
    {
        var started = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);
        var release = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);
        var worker = new BackgroundWorker<int>(2, workers: 1, _ =>
        {
            started.TrySetResult();
            return release.Task;
        }, (_, _) => { });

        Assert.True(worker.TryAdd(1));
        await started.Task; // the worker has taken item 1 and is busy
        Assert.True(worker.TryAdd(2));
        Assert.True(worker.TryAdd(3));
        Assert.False(worker.TryAdd(4));

        using var giveUp = new CancellationTokenSource(50);
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => worker.StopAsync(giveUp.Token));

        release.SetResult();
        await worker.StopAsync().WaitAsync(TimeSpan.FromSeconds(10));
    }
}
```

## Common mistakes

- **`Task.WhenAll` over thousands of calls** with no limit.
- **An unbounded channel** in front of a slow consumer.
- **Forgetting to complete the writer.** Readers then wait forever.
- **`Parallel.ForEach` with an async lambda.** It becomes `async void`, and the loop ends before the work does. Use `Parallel.ForEachAsync`.
- **Starting background work with `_ = Task.Run(...)`** in a web request. Errors are lost, and nothing waits for it at shutdown.

## What to say in an interview

1. "I would run 20 at a time, and choose that number by measuring the other service."
2. "The channel is bounded, so a slow consumer slows the producer instead of filling the memory."
3. "This queue is in memory, so a crash loses it. If that is not acceptable, I would use a durable queue."

Previous: [Threads and Locks](./threads-and-locks.md) · Back to [Async and Concurrency](./index.md)
