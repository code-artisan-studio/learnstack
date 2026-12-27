---
title: How Async and Await Work
sidebar_position: 2
---

`async` and `await` let a program wait for slow work, such as a database call, **without keeping a thread busy**. That is how one server can handle thousands of requests with only a few threads.

## The core idea

Compare two ways of making a phone call to a company:

- **Blocking:** you hold the line until someone answers. You can do nothing else.
- **Asynchronous:** they call you back. You are free until then.

A thread that calls `Thread.Sleep` or `.Result` holds the line. A thread that reaches `await` goes off to do other work.

**Does `async` create a new thread?** No. The keyword only allows `await` inside the method. For network and disk work, **no thread at all** is waiting. The operating system tells .NET when the data has arrived.

## What happens, step by step

```csharp
public class Trace
{
    public List<string> Steps { get; } = [];

    public async Task<int> LoadAsync(Task<int> slowWork)
    {
        Steps.Add("2: runs at once, on the caller's thread");
        int value = await slowWork;
        Steps.Add("4: continues when the work is finished");
        return value;
    }
}
```

| Step | What happens |
|---|---|
| 1 | The caller calls `LoadAsync`. It runs like any other method |
| 2 | At `await`, the work is not finished. The method saves its place and returns an unfinished `Task` |
| 3 | The caller has the task and can continue. The thread is free |
| 4 | When the work finishes, the rest of the method runs, usually on a thread from the pool |
| 5 | The returned task is completed with the result |

Two details that interviewers like:

- **The code before the first unfinished `await` runs synchronously.** A slow calculation there blocks the caller, even in an `async` method.
- **If the work is already finished, `await` simply continues.** Nothing is saved, and no thread is switched.

The compiler does this by turning the method into a **state machine**: an object that holds the local variables and remembers which `await` it stopped at.

## Asynchronous or parallel?

| | Asynchronous | Parallel |
|---|---|---|
| Purpose | Do not block while **waiting** | Use several cores to **calculate** faster |
| Good for | Databases, web calls, files | Image processing, large calculations |
| Tools | `async`, `await` | `Parallel.For`, `Task.Run` |

Async code does not make one request faster. It lets the server handle **more requests at once**.

## Common mistake 1: blocking on async code

```csharp
// Wrong: the thread waits, and does nothing else.
int value = LoadAsync().Result;
```

This has two dangers:

1. **Deadlock**, in applications with a synchronization context (see below).
2. **Thread starvation**, everywhere else. Under load, all threads are waiting, and none is left to finish the work. See [Threads and Locks](./threads-and-locks.md).

**The fix is to use `await` all the way up**, from the lowest method to the controller or `Main`.

## Common mistake 2: async void

```csharp
// Wrong: nobody can await this, and nobody can catch its exception.
public async void SaveAsync() => await _store.WriteAsync();
```

The caller cannot know when it finishes. If it throws, the exception usually **ends the process**. Return `Task` instead. The only good use of `async void` is an event handler in a user interface.

A lambda can become `async void` without you noticing. `list.ForEach(async item => ...)` does this, because `ForEach` expects an `Action`.

## Common mistake 3: a forgotten await

```csharp
// Wrong: the file may be closed before the copy has finished.
public Task CopyAsync(string path, Stream target)
{
    using var source = File.OpenRead(path);
    return source.CopyToAsync(target);
}
```

The method returns at once, and `using` closes the file. Add `async` and `await`, so that the file stays open until the copy is done:

```csharp
public static class FileCopy
{
    public static async Task CopyAsync(string path, Stream target)
    {
        await using var source = File.OpenRead(path);
        await source.CopyToAsync(target);
    }
}
```

Returning a task directly is fine for a simple call that passes it on. **Do not do it inside `using` or `try`.**

## Synchronization context and ConfigureAwait

Some applications need code to continue in a special place. In a desktop application, only the main thread may change the screen. A **synchronization context** brings the code back there after `await`.

This is what makes blocking so dangerous:

1. The main thread calls `.Result` and waits.
2. The work finishes, and wants to continue on the main thread.
3. The main thread is waiting for the work. **Neither can move.**

`ConfigureAwait(false)` says "I do not need to go back", so the code can continue on any thread:

```csharp
public static class Library
{
    public static async Task<int> GoesBackAsync()
    {
        await Task.Delay(10);
        return 1;
    }

    public static async Task<int> StaysAnywhereAsync()
    {
        await Task.Delay(10).ConfigureAwait(false);
        return 1;
    }
}
```

| Where | Use `ConfigureAwait(false)`? |
|---|---|
| ASP.NET Core application | Not needed. It has no synchronization context |
| General-purpose library | Yes, because you do not know who will call it |
| User interface code | No, if the next lines touch the screen |

It is **not** a real fix for blocking. It must be on every `await` in every method below, including code you do not own.

## The tests

The deadlock test uses a small context with one thread, like a desktop application:

```csharp
public class SingleThreadContext : SynchronizationContext
{
    private readonly BlockingCollection<(SendOrPostCallback Work, object? State)> _queue = [];

    public override void Post(SendOrPostCallback work, object? state) => _queue.Add((work, state));

    /// <summary>Runs the action on a thread that has this context.</summary>
    public static T Run<T>(Func<T> action)
    {
        T result = default!;
        var thread = new Thread(() =>
        {
            SetSynchronizationContext(new SingleThreadContext());
            result = action();
        });
        thread.Start();
        thread.Join();
        return result;
    }
}

public class AsyncAwaitTests
{
    [Fact]
    public async Task The_caller_continues_before_the_work_is_finished()
    {
        var trace = new Trace();
        var slowWork = new TaskCompletionSource<int>();

        trace.Steps.Add("1: call");
        Task<int> task = trace.LoadAsync(slowWork.Task);
        trace.Steps.Add("3: the caller has the task");
        Assert.False(task.IsCompleted);

        slowWork.SetResult(42);

        Assert.Equal(42, await task);
        Assert.Equal(["1", "2", "3", "4"], trace.Steps.Select(step => step[..1]));
    }

    [Fact]
    public void Blocking_on_the_only_thread_is_a_deadlock()
    {
        var limit = TimeSpan.FromMilliseconds(500);

        // Wait returns false when the time is up and the task has not finished.
        Assert.False(SingleThreadContext.Run(() => Library.GoesBackAsync().Wait(limit)));
        Assert.True(SingleThreadContext.Run(() => Library.StaysAnywhereAsync().Wait(limit)));
    }

    [Fact]
    public async Task The_file_stays_open_until_the_copy_is_done()
    {
        string path = Path.GetTempFileName();
        try
        {
            await File.WriteAllTextAsync(path, "hello");
            using var target = new MemoryStream();
            await FileCopy.CopyAsync(path, target);
            Assert.Equal(5, target.Length);
        }
        finally
        {
            File.Delete(path);
        }
    }
}
```

## Exceptions

An exception in an `async` method is stored in the task and thrown again at `await`. So `try` and `catch` work as usual, **as long as you await inside the `try`**.

If nobody awaits the task, the exception is silently lost. In a service, that means failures you never see.

## What to say in an interview

1. "At `await`, the method returns an unfinished task, and the thread goes back to the pool. No thread is waiting."
2. "Async improves how many requests we can handle, not the speed of one request."
3. "I would not use `.Result`. It can deadlock in some applications and cause thread starvation in the others."

## Practice

- Explain why this loop is slow: `foreach (var id in ids) await LoadAsync(id);` Then say when that is still the right choice.
- Find every place in a project of yours that uses `.Result` or `.Wait()`, and trace who calls it.

Next: [Working with Tasks](./tasks.md)
