---
title: Working with Tasks
sidebar_position: 3
---

A `Task` represents work that will finish later. This lesson covers running several at once, handling their failures, and choosing between `Task` and `ValueTask`.

## One after another, or together

```csharp
public static class Loading
{
    /// <summary>Each call waits for the one before it: about 3 × the time.</summary>
    public static async Task<int[]> OneByOneAsync(Func<int, Task<int>> load)
    {
        int first = await load(1);
        int second = await load(2);
        int third = await load(3);
        return [first, second, third];
    }

    /// <summary>All calls start first: about as long as the slowest one.</summary>
    public static Task<int[]> TogetherAsync(Func<int, Task<int>> load) =>
        Task.WhenAll(load(1), load(2), load(3));
}
```

**The work starts when you call the method, not when you await the task.** That is the whole difference.

Run calls together only when they are independent. Also check that what they use allows it. An Entity Framework Core `DbContext`, for example, supports only **one operation at a time**.

For a long list, do not start everything at once. See [Limiting Work and Channels](./channels.md).

## Which method to use

| Need | Use |
|---|---|
| Wait for all | `Task.WhenAll` |
| Handle each result as soon as it is ready | `Task.WhenEach` (.NET 9 and later) |
| Continue when the first one finishes | `Task.WhenAny` |
| Move heavy **calculation** off the current thread | `Task.Run` |
| Turn a callback or event into a task | `TaskCompletionSource` |

Two warnings:

- **`Task.WhenAny` does not stop the others.** Cancel them, and still await them, so that their errors are not lost. A task that **failed** also counts as finished first.
- **Do not wrap async calls in `Task.Run`** on a server. It uses an extra thread and gains nothing.

## When several tasks fail

`Task.WhenAll` waits for **every** task, even if one fails early. Then `await` throws only **one** exception. The others are in the task's `Exception` property:

```csharp
public static class Failures
{
    public static async Task<IReadOnlyList<Exception>> CollectAsync(params Task[] tasks)
    {
        Task all = Task.WhenAll(tasks);
        try
        {
            await all;
            return [];
        }
        catch when (all.Exception is not null)
        {
            return all.Exception.InnerExceptions; // every failure, not only one
        }
    }
}
```

If tasks were only cancelled, `all.Exception` is null, so the filter lets the cancellation continue to the caller.

## Worked problem: a page from three services

**Question:** a dashboard needs a profile, orders and recommendations from three services. Show the page quickly, even if recommendations are unavailable.

**First, ask which parts are required.** Here the profile and orders are, and recommendations are not.

```csharp
public record Dashboard(string Profile, IReadOnlyList<string> Orders, IReadOnlyList<string> Recommendations);

public class DashboardLoader(
    Func<CancellationToken, Task<string>> loadProfile,
    Func<CancellationToken, Task<IReadOnlyList<string>>> loadOrders,
    Func<CancellationToken, Task<IReadOnlyList<string>>> loadRecommendations,
    TimeSpan optionalLimit)
{
    public async Task<Dashboard> LoadAsync(CancellationToken stop)
    {
        // Start all three before waiting for any.
        Task<string> profile = loadProfile(stop);
        Task<IReadOnlyList<string>> orders = loadOrders(stop);
        Task<IReadOnlyList<string>> recommendations = OptionalAsync(loadRecommendations, stop);

        await Task.WhenAll(profile, orders, recommendations);
        return new Dashboard(await profile, await orders, await recommendations);
    }

    private async Task<IReadOnlyList<string>> OptionalAsync(
        Func<CancellationToken, Task<IReadOnlyList<string>>> load, CancellationToken stop)
    {
        using var limit = CancellationTokenSource.CreateLinkedTokenSource(stop);
        limit.CancelAfter(optionalLimit);
        try
        {
            return await load(limit.Token);
        }
        catch (Exception) when (!stop.IsCancellationRequested)
        {
            return []; // too slow or broken: in real code, also write a log entry
        }
    }
}
```

**Why it works**

- All three run at the same time, so the page takes as long as the slowest **required** call, or the time limit for the optional one.
- The optional call has its own time limit and handles its own errors.
- If the user leaves, `stop` is cancelled and everything ends. The filter makes sure that this is not hidden as an empty list.
- Awaiting a finished task again simply returns its result. This is safe for `Task`, but not for `ValueTask`.

**Follow-up: what if the profile fails after 10 ms, and orders take 5 seconds?** `WhenAll` still waits for the orders. To fail sooner, cancel a shared token when a required call fails.

## Task or ValueTask?

Each `Task` is an object in memory. When a method usually has its answer ready, for example from a cache, `ValueTask` avoids creating one:

```csharp
public class PriceCache(Func<string, Task<decimal>> load)
{
    private readonly ConcurrentDictionary<string, decimal> _prices = new();

    public ValueTask<decimal> GetAsync(string product) =>
        _prices.TryGetValue(product, out decimal price)
            ? ValueTask.FromResult(price)          // no Task is created
            : new ValueTask<decimal>(LoadAsync(product));

    private async Task<decimal> LoadAsync(string product) => _prices[product] = await load(product);
}
```

`ValueTask` has strict rules:

- Await it **only once**.
- Do not read its result before it has finished.
- To store it or use it with `WhenAll`, call `AsTask()` first.

**Use `Task` by default.** Choose `ValueTask` for methods that are called very often and usually finish at once, after measuring.

## The tests

```csharp
public class TaskTests
{
    [Fact]
    public async Task Together_starts_everything_before_waiting()
    {
        var gate = new TaskCompletionSource<int>();
        int started = 0;
        Task<int> Load(int id) { started++; return gate.Task; }

        Task<int[]> oneByOne = Loading.OneByOneAsync(Load);
        Assert.Equal(1, started); // still waiting for the first

        started = 0;
        Task<int[]> together = Loading.TogetherAsync(Load);
        Assert.Equal(3, started);

        gate.SetResult(7);
        int[] expected = [7, 7, 7];
        Assert.Equal(expected, await oneByOne);
        Assert.Equal(expected, await together);
    }

    [Fact]
    public async Task Every_failure_is_collected()
    {
        var failures = await Failures.CollectAsync(
            Task.FromException(new InvalidOperationException()),
            Task.CompletedTask,
            Task.FromException(new TimeoutException()));

        Assert.Equal(2, failures.Count);
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() =>
            Failures.CollectAsync(Task.FromCanceled(new CancellationToken(true))));
    }

    [Fact]
    public async Task A_price_is_loaded_once_and_then_comes_from_memory()
    {
        int loads = 0;
        var cache = new PriceCache(async _ => { loads++; await Task.Yield(); return 9.5m; });

        Assert.Equal(9.5m, await cache.GetAsync("book"));
        ValueTask<decimal> second = cache.GetAsync("book");
        Assert.True(second.IsCompleted);
        Assert.Equal(9.5m, await second);
        Assert.Equal(1, loads);
    }
}

public class DashboardTests
{
    private static Task<IReadOnlyList<string>> Items(params string[] items) =>
        Task.FromResult<IReadOnlyList<string>>(items);

    private static async Task<IReadOnlyList<string>> Never(CancellationToken stop)
    {
        await Task.Delay(Timeout.Infinite, stop);
        return [];
    }

    private static DashboardLoader Create(
        Func<CancellationToken, Task<IReadOnlyList<string>>> recommendations,
        Func<CancellationToken, Task<string>>? profile = null) =>
        new(profile ?? (_ => Task.FromResult("Sam")), _ => Items("order-1"), recommendations,
            TimeSpan.FromMilliseconds(50));

    [Fact]
    public async Task Shows_everything_when_all_calls_work() =>
        Assert.Equal(["book"], (await Create(_ => Items("book")).LoadAsync(default)).Recommendations);

    [Fact]
    public async Task Still_loads_when_recommendations_are_slow_or_broken()
    {
        Dashboard slow = await Create(Never).LoadAsync(default).WaitAsync(TimeSpan.FromSeconds(2));
        Assert.Empty(slow.Recommendations);

        Dashboard page = await Create(_ => throw new HttpRequestException()).LoadAsync(default);
        Assert.Equal("Sam", page.Profile);
        Assert.Empty(page.Recommendations);
    }

    [Fact]
    public async Task Fails_when_a_required_call_fails() =>
        await Assert.ThrowsAsync<HttpRequestException>(() => Create(_ => Items(),
            profile: _ => Task.FromException<string>(new HttpRequestException())).LoadAsync(default));

    [Fact]
    public async Task Stops_when_the_user_leaves()
    {
        using var user = new CancellationTokenSource();
        Task<Dashboard> loading = Create(Never).LoadAsync(user.Token);
        user.Cancel();
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => loading);
    }
}
```

## Common mistakes

- **Awaiting inside a loop** when the calls could run together.
- **Starting tasks and never awaiting them.** Their errors are lost.
- **Starting thousands of calls with `WhenAll`**, which can overload the other service.
- **Changing a shared list from several tasks.** Return values instead, and combine them at the end.
- **Setting a `TaskCompletionSource` while holding a lock.** Code that is waiting may run at once, on your thread. Create it with `TaskCreationOptions.RunContinuationsAsynchronously`.

## What to say in an interview

1. "These calls are independent, so I will start them all and then use `WhenAll`."
2. "Recommendations are optional, so they get a short time limit and an empty default."
3. "`await` on `WhenAll` shows one exception. I would log all of them from the task."

Previous: [How Async and Await Work](./async-await.md) · Next: [Cancellation and Timeouts](./cancellation.md)
