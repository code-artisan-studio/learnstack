---
title: Threads and Locks
sidebar_position: 5
---

Tasks run on threads. This lesson explains where those threads come from, why a service can be slow while the processor is idle, and how to share data safely.

[Concurrency Basics for Design Rounds](../../../low-level-design/concurrency.md) covers race conditions, deadlock and the blocking queue. This lesson adds what is specific to C#.

## The thread pool

Creating a thread is slow, and each one needs its own stack memory. So .NET keeps a **pool** of threads and uses them again. `Task.Run`, the code after an `await`, and ASP.NET Core requests all use it.

The pool starts with about as many threads as there are processor cores. If work is waiting, it adds more, **but slowly**.

### Thread starvation

| What you see | What is happening |
|---|---|
| Responses take seconds | Requests wait for a free thread |
| **Processor use is low** | The threads are blocked, not working |
| The number of threads keeps growing | The pool is trying to catch up |
| Restarting helps for a while | The queue is emptied |

The usual cause is **blocking on async code**. Each request holds one thread while it waits for work that needs **another** thread to finish.

**How to investigate:**

1. `dotnet-counters` shows the number of pool threads and the length of the queue.
2. `dotnet-stack` or a memory dump shows what the threads are doing. Many will be stopped at `.Result`, `.Wait()` or a lock.
3. Replace the blocking call with `await`. Raising the minimum number of threads only gives you time.

## Choosing how to protect data

| Situation | Use |
|---|---|
| One number | `Interlocked` |
| Several fields that must agree | `lock` |
| The protected code needs `await` | `SemaphoreSlim(1, 1)` |
| Create something once | `Lazy<T>` |
| Data that is replaced as a whole | An immutable object, swapped in one step |
| No sharing is needed | **Nothing.** Keep data inside one task and combine at the end |

The last row is the best option when it is possible.

## Interlocked

`count++` reads, adds and writes. Two threads can read the same value, and one update is lost. `Interlocked` does it as one step.

For anything beyond adding, use a **compare and swap** loop: calculate a new value, and store it only if nobody has changed the old one.

```csharp
public class Statistics
{
    private long _count;
    private long _max = long.MinValue;

    public long Count => Interlocked.Read(ref _count);
    public long Max => Interlocked.Read(ref _max);

    public void Add(long value)
    {
        Interlocked.Increment(ref _count);

        long seen = Interlocked.Read(ref _max);
        while (value > seen)
        {
            // Returns the value that was there. If it is what we saw, we have won.
            long before = Interlocked.CompareExchange(ref _max, value, seen);
            if (before == seen) break;
            seen = before; // another thread was faster: compare again
        }
    }
}
```

Each number is correct, but the **two together** are not one step. A reader may see the new count with the old maximum. If they must agree, use a lock.

## Lock

From .NET 9, use the `Lock` type. `lock` works with it in the same way, and it cannot be confused with another object:

```csharp
public class Averages
{
    private readonly Lock _gate = new();
    private long _count;
    private double _sum;

    public void Add(double value)
    {
        lock (_gate)
        {
            _count++;
            _sum += value;
        }
    }

    public (long Count, double Average) Read()
    {
        lock (_gate) return (_count, _count == 0 ? 0 : _sum / _count); // always a matching pair
    }
}
```

A thread that already holds a lock can enter it again. This is safe within one class, but it can hide a design where methods call each other in unclear ways.

**You cannot use `await` inside `lock`.** The compiler stops you, because the method might continue on another thread, and a lock belongs to the thread that took it.

## Worked problem: load once, for many callers

**Question:** settings are loaded from a slow service on first use. A hundred requests may arrive before they are ready. Load only once. If loading fails, the next caller should try again.

`Lazy<Task<T>>` is the short answer, but it has a trap: it **remembers a failure forever**. Use a semaphore as an async lock instead:

```csharp
public class AsyncOnce<T>(Func<Task<T>> load) where T : class
{
    private readonly SemaphoreSlim _gate = new(1, 1);
    private volatile T? _value;

    public async Task<T> GetAsync(CancellationToken stop = default)
    {
        if (_value is { } ready) return ready; // fast path, with no lock

        await _gate.WaitAsync(stop);
        try
        {
            // Another caller may have loaded it while we were waiting.
            return _value ??= await load();
        }
        finally
        {
            _gate.Release();
        }
    }
}
```

**Why it works**

- `WaitAsync` waits **without blocking a thread**.
- The value is checked again inside the lock. Without this, all hundred callers would load it, one after another.
- `Release` is in `finally`, so an error does not lock everyone out.
- If loading fails, nothing is stored, and the next caller tries again.

**Unlike `lock`, a semaphore cannot be entered twice by the same code.** If `load` calls `GetAsync`, it waits for itself forever.

**Follow-up: what if the service is down?** The hundred callers now try one after another, each waiting for a timeout. Remember the failure for a few seconds, or let all of them share one attempt, as in the [SingleFlight class](../../../low-level-design/cache-with-expiry.md).

## The memory model, briefly

For speed, the compiler and the processor may change the order of reads and writes. One thread never notices. **Another thread can.**

This is why `_value` is `volatile` above. It guarantees that a thread that sees the object also sees its fields fully set.

| Tool | Guarantee |
|---|---|
| `lock` | Everything written before the lock is released is seen by the next thread that takes it |
| `volatile` | Reads and writes of this field are not moved in unsafe ways. **`count++` is still not safe** |
| `Interlocked` | One complete step, with full ordering |
| `Lazy<T>` | Correct creation, done for you |

**In an interview, it is enough to say:** "Without a lock or `volatile`, another thread may not see my changes in the order I wrote them. I use `lock` or `Lazy<T>` unless I have a measured reason not to."

## The tests

```csharp
public class ThreadTests
{
    [Fact]
    public void Statistics_are_exact_under_load()
    {
        var statistics = new Statistics();
        Parallel.For(0, 1_000_000, i => statistics.Add(i));

        Assert.Equal(1_000_000, statistics.Count);
        Assert.Equal(999_999, statistics.Max);

        // Many short rounds, because the race for the maximum happens only at the end of each.
        for (int round = 0; round < 20_000; round++)
        {
            var small = new Statistics();
            Parallel.For(0, 16, i => small.Add(i));
            Assert.Equal(15, small.Max);
        }
    }

    [Fact]
    public void Count_and_sum_always_match()
    {
        var averages = new Averages();
        Parallel.For(0, 1_000_000, i =>
        {
            averages.Add(2);
            if (i % 10 == 0) Assert.Equal(2, averages.Read().Average);
        });
        Assert.Equal(1_000_000, averages.Read().Count);
    }

    [Fact]
    public async Task A_hundred_callers_cause_one_load()
    {
        int loads = 0;
        var settings = new AsyncOnce<string>(async () =>
        {
            Interlocked.Increment(ref loads);
            await Task.Delay(20);
            return "settings";
        });

        string[] results = await Task.WhenAll(
            Enumerable.Range(0, 100).Select(_ => Task.Run(() => settings.GetAsync())));

        Assert.All(results, result => Assert.Equal("settings", result));
        Assert.Equal(1, loads);
    }

    [Fact]
    public async Task A_failed_load_is_tried_again()
    {
        int loads = 0;
        var settings = new AsyncOnce<string>(() => ++loads == 1
            ? Task.FromException<string>(new TimeoutException())
            : Task.FromResult("settings"));

        await Assert.ThrowsAsync<TimeoutException>(() => settings.GetAsync());
        Assert.Equal("settings", await settings.GetAsync());
    }
}
```

As in the design lesson, remove a lock and check that a test fails. A test that passes without the lock proves nothing.

## Common mistakes

- **Using `volatile` to make `count++` safe.**
- **Calling other people's code while holding a lock**, such as raising an event. It may try to take the same lock from another thread.
- **Forgetting `Release`** after an exception.
- **Storing request data in a static field.** All requests share it.
- **`ThreadLocal` in async code.** The code may continue on another thread. Use `AsyncLocal` for data that should follow the call.

## What to say in an interview

1. "Low processor use with slow responses makes me think of blocked threads, so I would look at the pool queue and the thread stacks."
2. "These two fields must agree, so I need a lock, not two atomic operations."
3. "The protected code awaits, so I would use `SemaphoreSlim` with `finally`."

Previous: [Cancellation and Timeouts](./cancellation.md) · Next: [Limiting Work and Channels](./channels.md)
