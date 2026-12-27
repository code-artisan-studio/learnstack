---
title: Concurrency Basics for Design Rounds
sidebar_label: Concurrency Basics
sidebar_position: 3
---

"What if two threads call this at the same time?" is one of the most common follow-ups in a design round. You need a clear way to find the problem, fix it simply and explain the cost.

## Race conditions

A **race condition** happens when the result depends on the timing of threads. The usual cause is **check, then act**:

```csharp
// Wrong: another thread can act between the check and the change.
if (_count < _capacity)
{
    _count++;
    Admit();
}
```

Two threads can both see one free place, and both take it. Even `_count++` alone is unsafe, because it is really three steps: read, add and write.

**To find races, look for shared data that at least one thread changes.** Data that never changes is always safe, and so is data used by only one thread.

## Choosing a tool

| Need | Use in C# |
|---|---|
| Update one number | `Interlocked.Increment` |
| Protect several related fields | `lock` |
| A shared dictionary with independent keys | `ConcurrentDictionary` |
| Pass work between threads | `Channel<T>` or `BlockingCollection<T>` |
| Limit how many run at once, or wait with `await` | `SemaphoreSlim` |
| Many readers, rare writers, slow reads | `ReaderWriterLockSlim`, after measuring |

**Start with one lock.** It is easy to get right and easy to explain. Improve it only if you can show that it is a bottleneck.

### Rules for locks

1. Lock on a **private** object that nothing else can use.
2. Use the **same lock** for every read and write of the same data.
3. Keep the locked part short. Never call a network, a database or unknown code inside it.
4. You cannot use `await` inside a `lock`. Use `SemaphoreSlim` instead.

From .NET 9, `System.Threading.Lock` is a dedicated type for this. In older versions, use a private `object`.

### Thread-safe parts are not enough

Each call on a `ConcurrentDictionary` is safe, but two calls together are not:

```csharp
// Wrong: two threads can both find the key missing.
if (!_users.ContainsKey(id)) _users[id] = Load(id);
```

Use one combined operation, such as `GetOrAdd`. Note that `GetOrAdd` may run its function more than once under load, although only one result is stored. Store a `Lazy<T>` if it must run only once.

## Deadlock

A **deadlock** is when threads wait for each other forever. It needs two locks taken in different orders:

| Time | Thread 1: move money from A to B | Thread 2: move money from B to A |
|---|---|---|
| 1 | Locks A | Locks B |
| 2 | Waits for B | Waits for A |

**The standard fix is to always take locks in the same order.** Here, the account with the lower ID goes first:

```csharp
public class Account(int id, decimal balance)
{
    internal readonly Lock Gate = new();

    public int Id { get; } = id;
    public decimal Balance { get; internal set; } = balance;
}

public static class Bank
{
    public static bool TryTransfer(Account from, Account to, decimal amount)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        if (from.Id == to.Id) throw new ArgumentException("Accounts must be different.");

        var (first, second) = from.Id < to.Id ? (from, to) : (to, from);

        lock (first.Gate)
        lock (second.Gate)
        {
            if (from.Balance < amount) return false;

            from.Balance -= amount;
            to.Balance += amount;
            return true;
        }
    }
}
```

Other ways to avoid deadlock are to use a single lock, to give up after a time limit, or to avoid holding two locks at all.

## Worked problem: bounded blocking queue

**Question:** build a queue with a fixed capacity. Adding waits while it is full, and taking waits while it is empty.

This is the **producer-consumer** problem. `Monitor.Wait` releases the lock and sleeps until another thread signals. `Monitor.PulseAll` wakes the waiting threads.

```csharp
public class BoundedBlockingQueue<T>
{
    private readonly Queue<T> _items = new();
    private readonly int _capacity;
    private readonly object _gate = new(); // Monitor.Wait needs a plain object

    public BoundedBlockingQueue(int capacity)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        _capacity = capacity;
    }

    public int Count
    {
        get { lock (_gate) return _items.Count; }
    }

    public void Add(T item)
    {
        lock (_gate)
        {
            while (_items.Count == _capacity) Monitor.Wait(_gate);

            _items.Enqueue(item);
            Monitor.PulseAll(_gate);
        }
    }

    public T Take()
    {
        lock (_gate)
        {
            while (_items.Count == 0) Monitor.Wait(_gate);

            T item = _items.Dequeue();
            Monitor.PulseAll(_gate);
            return item;
        }
    }
}
```

**Why `while` and not `if`?** Between being woken and getting the lock back, another thread may have taken the item. Always check again.

**Why `PulseAll` and not `Pulse`?** Producers and consumers wait on the same lock. `Pulse` wakes only one thread, and it may be the wrong kind, which can leave everyone waiting.

**Why does a limit matter?** Without one, a fast producer fills the memory. The limit makes it slow down, which is [backpressure](/docs/system-design/Backpressure).

### What to use in real code

In modern C#, use a bounded channel. Waiting does not block a thread:

```csharp
public static class ChannelExample
{
    public static async Task<int> SumAsync(IEnumerable<int> numbers, CancellationToken stop = default)
    {
        var channel = Channel.CreateBounded<int>(capacity: 10);

        Task producer = Task.Run(async () =>
        {
            foreach (int number in numbers)
                await channel.Writer.WriteAsync(number, stop);
            channel.Writer.Complete(); // tells the reader that no more will come
        }, stop);

        int sum = 0;
        await foreach (int number in channel.Reader.ReadAllAsync(stop))
            sum += number;

        await producer;
        return sum;
    }
}
```

This is a simplified example. In production code, also complete the channel when the producer **fails**, by passing the error to `Complete`. Otherwise the reader waits forever.

## Testing with threads

A passing test cannot prove that code is thread-safe, but a good one finds many mistakes. Run many operations at once, then check a rule that must always hold.

```csharp
public class ConcurrencyTests
{
    [Fact]
    public void Transfers_in_both_directions_never_lose_money()
    {
        var a = new Account(1, 1000);
        var b = new Account(2, 1000);

        Parallel.For(0, 10_000, i =>
        {
            if (i % 2 == 0) Bank.TryTransfer(a, b, 7);
            else Bank.TryTransfer(b, a, 5);
        });

        Assert.Equal(2000, a.Balance + b.Balance);
        Assert.True(a.Balance >= 0 && b.Balance >= 0);
    }

    [Fact]
    public async Task Queue_delivers_every_item_once()
    {
        var queue = new BoundedBlockingQueue<int>(5);
        var received = new ConcurrentBag<int>();

        Task[] producers = Enumerable.Range(0, 4)
            .Select(p => Task.Run(() =>
            {
                for (int i = 0; i < 250; i++) queue.Add(p * 250 + i);
            })).ToArray();

        Task[] consumers = Enumerable.Range(0, 4)
            .Select(_ => Task.Run(() =>
            {
                for (int i = 0; i < 250; i++) received.Add(queue.Take());
            })).ToArray();

        await Task.WhenAll([.. producers, .. consumers]).WaitAsync(TimeSpan.FromSeconds(10));

        Assert.Equal(Enumerable.Range(0, 1000), received.Order());
        Assert.Equal(0, queue.Count);
    }

    [Fact]
    public async Task Channel_passes_every_number() =>
        Assert.Equal(5050, await ChannelExample.SumAsync(Enumerable.Range(1, 100)));
}
```

The time limit matters. Without it, a deadlock makes the test hang instead of fail.

**Check that the test can fail.** Remove the lock, run the test, and make sure it breaks. With only a few hundred operations, a test often passes even with no lock at all, because the threads rarely meet. Raise the number until the broken version fails every time.

## Common mistakes

- **Locking writes but not reads.**
- **Locking on `this`, a string or a type.** Other code may lock on the same object.
- **Blocking on async code** with `.Result` or `.Wait()`. This can cause a deadlock or use up all the threads.
- **Using a lock in one server** to protect data shared by many servers. It has no effect on the others. Use the database or a shared store.
- **Adding locks everywhere** without saying which data each one protects.

## What to say in an interview

1. "The shared data here is the count and the map. They must change together, so one lock protects both."
2. "I will start with a single lock. If it becomes a bottleneck, I would split it by key."
3. "Both locks are always taken in ID order, so a deadlock is not possible."
4. "This works within one process. Across servers, I would need a shared store."

Previous: [Approach and Principles](./approach.md) · Next: [Parking Lot](./parking-lot.md)
