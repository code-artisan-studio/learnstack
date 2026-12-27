---
title: Design a Cache with Expiry
sidebar_label: Cache with Expiry
sidebar_position: 5
---

This extends the [LRU cache](../dsa/linked-lists/cache-design.md) from a coding question into a design question. The data structure stays the same. The new work is expiry, thread safety and a clean way to test time.

## Agree on the scope

**Ask:**

- Is the expiry time the same for all items, or set for each one?
- Does reading an item extend its life?
- What should happen when it is full?
- How many threads will use it?

**Assume for this solution:**

- A fixed capacity. When full, remove the item unused for the longest time.
- Each item can have its own lifetime, counted from when it was written.
- Reading does not extend the lifetime.
- Many threads.

## Two kinds of expiry

| Kind | Meaning | Good for |
|---|---|---|
| **Absolute** | Ends a fixed time after writing | Data that must not be too old |
| **Sliding** | Ends after a time with no reads | Sessions |

Sliding expiry has a trap: an item that is read constantly **never** expires, so it can stay wrong forever. If you use it, add an absolute limit too.

## When are expired items removed?

| Approach | Strength | Weakness |
|---|---|---|
| **When read** | Simple, with no background work | Items never read again stay in memory |
| **Regular cleanup** | Frees memory | Needs a timer, and holds the lock while scanning |
| **Heap ordered by expiry** | Finds expired items quickly | More code, and old entries to ignore |

This solution removes them when read and offers a `RemoveExpired` method that a timer can call. The fixed capacity already limits memory, so this is enough for most uses.

## The code

```csharp
public class ExpiringLruCache<TKey, TValue> where TKey : notnull
{
    private record Entry(TKey Key, TValue Value, DateTimeOffset ExpiresAt);

    private readonly Lock _gate = new();
    private readonly Dictionary<TKey, LinkedListNode<Entry>> _map = [];
    private readonly LinkedList<Entry> _byUse = new(); // most recently used first
    private readonly int _capacity;
    private readonly TimeProvider _clock;

    public ExpiringLruCache(int capacity, TimeProvider clock)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        _capacity = capacity;
        _clock = clock;
    }

    public int Count
    {
        get { lock (_gate) return _map.Count; }
    }

    public bool TryGet(TKey key, [MaybeNullWhen(false)] out TValue value)
    {
        lock (_gate)
        {
            value = default;
            if (!_map.TryGetValue(key, out var node)) return false;

            if (node.Value.ExpiresAt <= _clock.GetUtcNow())
            {
                Remove(node);
                return false;
            }

            _byUse.Remove(node);
            _byUse.AddFirst(node);
            value = node.Value.Value;
            return true;
        }
    }

    public void Set(TKey key, TValue value, TimeSpan lifetime)
    {
        ArgumentOutOfRangeException.ThrowIfLessThanOrEqual(lifetime, TimeSpan.Zero);

        lock (_gate)
        {
            if (_map.TryGetValue(key, out var existing)) Remove(existing);
            else if (_map.Count == _capacity) Remove(_byUse.Last!);

            var entry = new Entry(key, value, _clock.GetUtcNow() + lifetime);
            _map[key] = _byUse.AddFirst(entry);
        }
    }

    /// <summary>Removes all expired items. Meant to be called now and then by a timer.</summary>
    public int RemoveExpired()
    {
        lock (_gate)
        {
            DateTimeOffset now = _clock.GetUtcNow();
            int removed = 0;

            for (var node = _byUse.First; node != null;)
            {
                var next = node.Next; // save it, because removing clears the link
                if (node.Value.ExpiresAt <= now)
                {
                    Remove(node);
                    removed++;
                }
                node = next;
            }

            return removed;
        }
    }

    private void Remove(LinkedListNode<Entry> node)
    {
        _byUse.Remove(node);
        _map.Remove(node.Value.Key);
    }
}
```

### Decisions to explain

- **One lock around everything.** Even a read changes the order, so readers cannot run side by side.
- **`TryGet` instead of returning null.** The caller can tell "not in the cache" from "the stored value is null".
- **An item expires exactly at its expiry time.** Using `<=` makes that rule clear, and a test checks it.
- **A full cache may remove a valid item** while an expired one is still present. That is a fair trade for O(1) speed. Say so before the interviewer does.

**Cost:** O(1) on average to read and write. `RemoveExpired` is O(n) and holds the lock, so for a large cache, clean a small part at a time.

## The tests

```csharp
public class ManualClock : TimeProvider
{
    private DateTimeOffset _now = new(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
    public override DateTimeOffset GetUtcNow() => _now;
    public void Advance(TimeSpan time) => _now += time;
}

public class ExpiringLruCacheTests
{
    private static readonly TimeSpan Minute = TimeSpan.FromMinutes(1);
    private readonly ManualClock _clock = new();

    [Fact]
    public void Returns_an_item_until_it_expires()
    {
        var cache = new ExpiringLruCache<string, int>(2, _clock);
        cache.Set("a", 1, Minute);

        _clock.Advance(Minute - TimeSpan.FromTicks(1));
        Assert.True(cache.TryGet("a", out int value));
        Assert.Equal(1, value);

        _clock.Advance(TimeSpan.FromTicks(1));
        Assert.False(cache.TryGet("a", out _));
        Assert.Equal(0, cache.Count);
    }

    [Fact]
    public void Removes_the_least_recently_used_item_when_full()
    {
        var cache = new ExpiringLruCache<string, int>(2, _clock);
        cache.Set("a", 1, Minute);
        cache.Set("b", 2, Minute);
        cache.TryGet("a", out _); // now b is the oldest

        cache.Set("c", 3, Minute);

        Assert.True(cache.TryGet("a", out _));
        Assert.False(cache.TryGet("b", out _));
    }

    [Fact]
    public void Updating_a_key_replaces_the_value_and_lifetime()
    {
        var cache = new ExpiringLruCache<string, int>(1, _clock);
        cache.Set("a", 1, Minute);
        _clock.Advance(Minute / 2);
        cache.Set("a", 2, Minute);
        _clock.Advance(Minute * 0.75);

        Assert.True(cache.TryGet("a", out int value));
        Assert.Equal(2, value);
        Assert.Equal(1, cache.Count);
    }

    [Fact]
    public void Cleanup_removes_only_expired_items()
    {
        var cache = new ExpiringLruCache<string, int>(3, _clock);
        cache.Set("short", 1, Minute);
        cache.Set("long", 2, Minute * 10);
        cache.Set("short2", 3, Minute);
        _clock.Advance(Minute * 2);

        Assert.Equal(2, cache.RemoveExpired());
        Assert.True(cache.TryGet("long", out _));
    }

    [Fact]
    public void Stays_within_capacity_under_load()
    {
        var cache = new ExpiringLruCache<int, int>(100, _clock);

        Parallel.For(0, 50_000, i =>
        {
            cache.Set(i % 500, i % 500, Minute);
            if (cache.TryGet(i % 300, out int value)) Assert.Equal(i % 300, value);
        });

        Assert.Equal(100, cache.Count);
    }
}
```

No test sleeps. They run in milliseconds and give the same result every time.

## Follow-up: stop many callers loading the same item

A popular item expires, and 1,000 requests all find it missing and all query the database. This is a **cache stampede**.

Let the first caller load it while the others wait for the same result:

```csharp
public class SingleFlight<TKey, TValue> where TKey : notnull
{
    private readonly ConcurrentDictionary<TKey, Lazy<Task<TValue>>> _running = new();

    public async Task<TValue> RunAsync(TKey key, Func<Task<TValue>> load)
    {
        // Lazy makes sure that load starts only once for each stored entry.
        var mine = new Lazy<Task<TValue>>(load);
        var shared = _running.GetOrAdd(key, mine);

        try
        {
            return await shared.Value;
        }
        finally
        {
            // Remove only this entry, not a newer one for the same key.
            _running.TryRemove(new KeyValuePair<TKey, Lazy<Task<TValue>>>(key, shared));
        }
    }
}

public class SingleFlightTests
{
    [Fact]
    public async Task Many_callers_share_one_load()
    {
        var flight = new SingleFlight<string, int>();
        var release = new TaskCompletionSource<int>();
        int loads = 0;

        Task<int>[] callers = Enumerable.Range(0, 100)
            .Select(_ => flight.RunAsync("key", () =>
            {
                Interlocked.Increment(ref loads);
                return release.Task;
            })).ToArray();

        release.SetResult(42);

        Assert.All(await Task.WhenAll(callers), result => Assert.Equal(42, result));
        Assert.Equal(1, loads);
    }

    [Fact]
    public async Task A_failure_is_not_remembered()
    {
        var flight = new SingleFlight<string, int>();

        await Assert.ThrowsAsync<InvalidOperationException>(() =>
            flight.RunAsync("key", () => Task.FromException<int>(new InvalidOperationException())));

        Assert.Equal(7, await flight.RunAsync("key", () => Task.FromResult(7)));
    }
}
```

A related problem is many items expiring at the same moment. Add a small random amount to each lifetime to spread them out.

.NET's `HybridCache` includes stampede protection, so prefer it in production.

## Other follow-ups

| Question | Answer |
|---|---|
| The single lock is too slow | Split into several caches by key hash, each with its own lock |
| Limit by memory, not count | Give each item a size, and remove items until the new one fits |
| Different removal rules | Put the ordering behind an `IEvictionPolicy` interface, once a second rule is really needed |
| Several servers | Use a shared cache. See [Caching Strategies](/docs/system-design/Caching%20Strategies) |
| Is it working well? | Measure the hit rate, removals and load time |

## A security point

Cached data must respect permissions. If a result depends on the user or tenant, **include that in the key**. Leaving out the tenant ID can show one customer's data to another, and it is a real and serious kind of bug.

## Common mistakes

- **Using a reader-writer lock**, although reads change the order.
- **Calling the database while holding the lock.** Every other caller then waits.
- **Testing with `Thread.Sleep`.** It is slow and unreliable.
- **Forgetting that updating a key** must not remove another item.

Previous: [Parking Lot](./parking-lot.md) · Next: [Rate Limiter](./rate-limiter.md)
