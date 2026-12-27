---
title: Cancellation and Timeouts
sidebar_position: 4
---

A user closes the page, or another service stops answering. Without cancellation, your server continues to work on something nobody needs. Under load, that wasted work can turn a slow service into one that is down.

## The core idea

Cancellation in .NET is a **request, not a force**. Nothing is stopped from outside. The code must check, and stop itself.

| Type | Role |
|---|---|
| `CancellationTokenSource` | **Sends** the request, with `Cancel` or `CancelAfter` |
| `CancellationToken` | **Receives** it. You pass this to other methods |
| `OperationCanceledException` | Says "I stopped because I was asked to" |

This separation is useful. A method that receives a token can see the request, but cannot cancel its caller's work.

## Pass the token everywhere

The token helps only if it reaches the slow call at the bottom:

```csharp
public class ReportBuilder(Func<int, CancellationToken, Task<string>> loadPage)
{
    public async Task<string> BuildAsync(int pages, CancellationToken stop)
    {
        var report = new StringBuilder();
        for (int page = 1; page <= pages; page++)
            report.AppendLine(await loadPage(page, stop)); // the call itself can stop
        return report.ToString();
    }

    /// <summary>A calculation has no await, so it must check by itself.</summary>
    public static long SumOfSquares(int count, CancellationToken stop)
    {
        long sum = 0;
        for (int i = 0; i < count; i++)
        {
            if (i % 10_000 == 0) stop.ThrowIfCancellationRequested();
            sum += (long)i * i;
        }
        return sum;
    }
}
```

**Where does the token come from?**

| Application | Source |
|---|---|
| ASP.NET Core | Add a `CancellationToken` parameter to the action. It is cancelled when the client disconnects |
| Background service | `stoppingToken` in `ExecuteAsync`, cancelled when the application shuts down |
| Console application | Your own source, cancelled on Ctrl+C |

## Worked problem: a timeout with a clear error

**Question:** limit a call to two seconds. The caller must be able to tell a timeout from a cancellation.

Both cases produce `OperationCanceledException`, but they mean different things. A **timeout** is a problem with the other service, so you may retry and should raise an alert. A **cancellation** means that nobody wants the answer, so you should just stop.

```csharp
public static class TimeLimit
{
    public static async Task<T> RunAsync<T>(
        Func<CancellationToken, Task<T>> work, TimeSpan limit, CancellationToken stop)
    {
        // Cancelled by the caller OR by the time limit.
        using var linked = CancellationTokenSource.CreateLinkedTokenSource(stop);
        linked.CancelAfter(limit);

        try
        {
            return await work(linked.Token);
        }
        catch (OperationCanceledException error)
            when (linked.IsCancellationRequested && !stop.IsCancellationRequested)
        {
            throw new TimeoutException($"No answer within {limit.TotalSeconds} seconds.", error);
        }
    }
}
```

**Dispose the source.** The linked source stays registered with the caller's token until then. With a token that lives as long as the application, forgetting this is a **memory leak**.

### WaitAsync is different

`task.WaitAsync(limit)` stops **waiting**, but the work continues in the background. Use it only when the work does not accept a token.

## Worked problem: retry

**Question:** retry a failed call up to three times, with a growing delay, and stop at once when the caller cancels.

```csharp
public class Retry(int maxAttempts, TimeSpan firstDelay, Func<TimeSpan, CancellationToken, Task> wait)
{
    public async Task<T> RunAsync<T>(
        Func<CancellationToken, Task<T>> work, Func<Exception, bool> isTemporary, CancellationToken stop)
    {
        for (int attempt = 1; ; attempt++)
        {
            stop.ThrowIfCancellationRequested();
            try
            {
                return await work(stop);
            }
            catch (Exception error) when (attempt < maxAttempts
                && !stop.IsCancellationRequested && isTemporary(error))
            {
                // 1x, 2x, 4x the first delay, with a random part added.
                TimeSpan delay = firstDelay * Math.Pow(2, attempt - 1);
                await wait(delay * (1 + Random.Shared.NextDouble() * 0.2), stop);
            }
        }
    }
}
```

- **Only temporary errors are retried.** Trying again will not fix a wrong password.
- **The random part** stops many clients from retrying at the same moment.
- **The wait is passed in**, so that tests do not have to sleep. In production, pass `Task.Delay`.
- **Only retry what is safe to repeat.** If a payment call times out, the payment may still have gone through. Send an idempotency key.

**Combining the two:** put the time limit **inside** the retry for a limit on each attempt, or **outside** it for a total limit. Often you want both. In production, prefer a tested library such as Polly.

## When not to pass the token

Some work should finish even if the user leaves. Suppose you have charged a card and must now save the order. If the request is cancelled between the two, the customer has paid for nothing.

```csharp
public class Checkout(
    Func<CancellationToken, Task> checkStock,
    Func<CancellationToken, Task> charge,
    Func<CancellationToken, Task> saveOrder)
{
    public async Task PlaceAsync(CancellationToken stop)
    {
        await checkStock(stop); // safe to stop here

        // From this point on, finish the work even if the user has gone.
        await charge(CancellationToken.None);
        await saveOrder(CancellationToken.None);
    }
}
```

This does not protect against a crash of the server. For that, save the intent first, and use an [outbox](../../../system-design/Messaging/Message%20Queues%20and%20Delivery.md) or a [saga](../../../system-design/Architecture%20Patterns/saga.md).

## The tests

```csharp
public class CancellationTests
{
    private static async Task<int> Forever(CancellationToken stop)
    {
        await Task.Delay(Timeout.Infinite, stop);
        return 0;
    }

    [Fact]
    public async Task A_report_stops_in_the_middle()
    {
        using var user = new CancellationTokenSource();
        var loaded = new List<int>();
        var builder = new ReportBuilder((page, stop) =>
        {
            stop.ThrowIfCancellationRequested();
            loaded.Add(page);
            if (page == 2) user.Cancel();
            return Task.FromResult("text");
        });

        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => builder.BuildAsync(100, user.Token));
        Assert.Equal([1, 2], loaded);
        Assert.Throws<OperationCanceledException>(() => ReportBuilder.SumOfSquares(10, user.Token));
    }

    [Fact]
    public async Task Timeout_and_cancellation_are_different_errors()
    {
        var shortTime = TimeSpan.FromMilliseconds(20);
        await Assert.ThrowsAsync<TimeoutException>(() => TimeLimit.RunAsync(Forever, shortTime, default));

        using var user = new CancellationTokenSource();
        Task<int> call = TimeLimit.RunAsync(Forever, TimeSpan.FromMinutes(1), user.Token);
        user.Cancel();
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => call);

        Assert.Equal(5, await TimeLimit.RunAsync(_ => Task.FromResult(5), TimeSpan.FromMinutes(1), default));
    }

    [Fact]
    public async Task Order_is_saved_even_if_the_user_leaves_during_payment()
    {
        using var user = new CancellationTokenSource();
        var steps = new List<string>();
        Func<CancellationToken, Task> Step(string name, Action? then = null) => stop =>
        {
            stop.ThrowIfCancellationRequested();
            steps.Add(name);
            then?.Invoke();
            return Task.CompletedTask;
        };

        await new Checkout(Step("stock"), Step("charge", user.Cancel), Step("save")).PlaceAsync(user.Token);
        Assert.Equal(["stock", "charge", "save"], steps);

        steps.Clear();
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() =>
            new Checkout(Step("stock"), Step("charge"), Step("save")).PlaceAsync(user.Token));
        Assert.Empty(steps);
    }
}

public class RetryTests
{
    private readonly List<double> _waits = [];
    private int _calls;

    private Retry Create() => new(3, TimeSpan.FromSeconds(1), (delay, _) =>
    {
        _waits.Add(delay.TotalSeconds);
        return Task.CompletedTask;
    });

    private Func<CancellationToken, Task<string>> FailsTimes(int failures) => _ =>
        ++_calls <= failures ? throw new HttpRequestException() : Task.FromResult("ok");

    [Fact]
    public async Task Waits_longer_each_time_and_then_works()
    {
        Assert.Equal("ok", await Create().RunAsync(FailsTimes(2), e => e is HttpRequestException, default));
        Assert.Equal(3, _calls);
        Assert.InRange(_waits[0], 1, 1.2);
        Assert.InRange(_waits[1], 2, 2.4);
    }

    [Fact]
    public async Task Gives_up_after_the_last_attempt()
    {
        await Assert.ThrowsAsync<HttpRequestException>(() => Create().RunAsync(FailsTimes(9), _ => true, default));
        Assert.Equal(3, _calls);
        Assert.Equal(2, _waits.Count);
    }

    [Fact]
    public async Task Does_not_retry_permanent_errors_or_after_cancellation()
    {
        await Assert.ThrowsAsync<HttpRequestException>(() => Create().RunAsync(FailsTimes(9), _ => false, default));
        Assert.Equal(1, _calls);

        using var user = new CancellationTokenSource();
        await Assert.ThrowsAnyAsync<Exception>(() => Create().RunAsync<string>(_ =>
        {
            _calls++;
            user.Cancel();
            throw new HttpRequestException();
        }, _ => true, user.Token));
        Assert.Equal(2, _calls);
        Assert.Empty(_waits); // it did not even wait
    }
}
```

## Common mistakes

- **Accepting a token and not passing it on.** The .NET analyzer rule CA2016 can find this.
- **Logging every cancellation as an error.** A user closing a page is normal.
- **Catching `Exception` and hiding the cancellation** inside a loop, so the loop never stops.
- **Having no timeout at all.** Every call to another system needs a limit.
- **Retrying at several levels.** Three layers with three attempts each can make 27 calls to a service that is already struggling.

## What to say in an interview

1. "Cancellation is a request. I pass the token down to the slowest call."
2. "I separate a timeout from a cancellation, because only one of them is a problem to fix."
3. "After the payment I stop honoring the request's token, because leaving halfway would be worse."

Previous: [Working with Tasks](./tasks.md) · Next: [Threads and Locks](./threads-and-locks.md)
