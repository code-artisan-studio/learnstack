---
title: Async and Concurrency
sidebar_position: 1
---

How to wait without blocking, and share data between threads safely. This is one of the most important areas for senior roles, and one where wrong code often appears to work.

**Before you start:** [Generics, Delegates and Pattern Matching](../generics-functions/index.md) and [Errors and Resources](../errors-resources/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **[How async and await work](./async-await.md)** | What happens at `await`, and why no thread is waiting | Does `async` create a new thread? |
| **[Tasks](./tasks.md)** | Starting, combining, and running work in sequence or together | Call three services at once and handle a failure |
| **[Cancellation and timeouts](./cancellation.md)** | Passing a `CancellationToken` through every layer | How do you stop work when the caller has gone? |
| **[Common async mistakes](./async-await.md)** | `async void`, `.Result`, forgotten tasks and blocking | Why does this code hang? |
| **[Threads and the thread pool](./threads-and-locks.md)** | How the pool grows, and what thread starvation looks like | Why is the service slow when CPU use is low? |
| **[Locks and race conditions](./threads-and-locks.md)** | `lock`, `Lock`, `Interlocked` and deadlock | Make this counter safe for many threads |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **[Limiting concurrency](./channels.md)** | `SemaphoreSlim` and `Parallel.ForEachAsync` | Process 10,000 items, 20 at a time |
| **[Channels](./channels.md)** | Passing work between producers and consumers, with a limit | Build a background worker with a bounded queue |
| **[ValueTask](./tasks.md)** | When it saves memory, and the rules for using it | When would you return a `ValueTask`? |
| **[SynchronizationContext and ConfigureAwait](./async-await.md)** | Where code continues after `await` | Do you need `ConfigureAwait(false)` in ASP.NET Core? |
| **[Memory model](./threads-and-locks.md)** | Reordering, `volatile` and safe publishing | Why is a double-checked lock hard to write? |

## Related notes

- [Concurrency basics for design rounds](../../../low-level-design/concurrency.md)
- [Rate limiter](../../../low-level-design/rate-limiter.md)

## You are ready when you can

- Explain what a thread does during an `await`
- Find a deadlock or a race condition in a code sample
- Limit, cancel and time out a group of tasks
