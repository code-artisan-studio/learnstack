---
title: Sharing Collections Safely
sidebar_position: 6
---

When a class gives its list to other code, who may change it? And what if two threads use it at once? This lesson compares read-only, immutable, frozen and concurrent collections, whose names are easy to confuse.

## Four different promises

| Type | Promise | Can the content change? |
|---|---|---|
| `IReadOnlyList<T>` | **You** cannot change it through this variable | **Yes**, the owner still can |
| `ImmutableList<T>` | Nobody can change it. "Adding" returns a **new** list | No |
| `FrozenDictionary<TKey, TValue>` | Built once, then very fast to read | No |
| `ConcurrentDictionary<TKey, TValue>` | Many threads can read and write | Yes, safely |

## Read-only is a view

```csharp
public class Team
{
    private readonly List<string> _members = [];

    /// <summary>A list in disguise: a caller can cast it back and change it.</summary>
    public IReadOnlyList<string> Unsafe => _members;

    /// <summary>A real wrapper: no casting back, but it still shows later changes.</summary>
    public IReadOnlyList<string> View => _members.AsReadOnly();

    /// <summary>A copy: never changes.</summary>
    public IReadOnlyList<string> Snapshot() => [.. _members];

    public void Add(string name)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(name); // the rule that must be protected
        _members.Add(name);
    }
}
```

**Never return the `List` itself.** Callers could add an empty name, and skip your check.

Usually, `IReadOnlyList` over the private list is good enough inside one team's code. Use `AsReadOnly` or a copy at the edge of a library, or when the caller keeps it for a long time.

Remember that all of these protect the **list**, not the **items**. If the items are mutable objects, callers can still change them.

## Immutable collections

"Changing" an immutable collection gives you a new one, which shares most of its memory with the old one.

**Question:** many threads read a list of rules, and an administrator updates it now and then. Readers must never see half an update.

```csharp
public class RuleSet
{
    private ImmutableList<string> _rules = [];

    /// <summary>Readers get a version that never changes, with no lock.</summary>
    public ImmutableList<string> Current => Volatile.Read(ref _rules);

    public void Add(string rule) =>
        ImmutableInterlocked.Update(ref _rules, static (rules, added) => rules.Add(added), rule);
}
```

`ImmutableInterlocked.Update` tries again if another thread was faster, so no update is lost. A plain `_rules = _rules.Add(rule)` **can** lose one. The function may run several times, so it must not have side effects.

**The cost:** `ImmutableList<T>` is a tree, so reading by index is O(log n), not O(1). If you read often and change rarely, `ImmutableArray<T>` is faster to read, but each change copies everything.

## Frozen collections

`FrozenDictionary` and `FrozenSet` spend extra time when created, to make every later read faster. Use them for data loaded once at startup, such as country codes or settings:

```csharp
public static class Countries
{
    private static readonly FrozenDictionary<string, string> Names =
        new Dictionary<string, string> { ["NO"] = "Norway", ["IN"] = "India", ["CA"] = "Canada" }
            .ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);

    public static string? Find(string code) => Names.GetValueOrDefault(code);
}
```

Do not use them for data that changes often, because creating one is slow.

## Concurrent collections

A normal `Dictionary` is safe for many readers, but **not if even one thread writes**. It can lose data, throw or break internally.

`ConcurrentDictionary` makes each **single call** safe. Two calls together are not:

```csharp
public class Votes
{
    private readonly ConcurrentDictionary<string, int> _counts = new();

    /// <summary>Wrong: another thread can write between the read and the write.</summary>
    public void AddUnsafe(string name) => _counts[name] = _counts.GetValueOrDefault(name) + 1;

    /// <summary>Right: one combined operation.</summary>
    public void Add(string name) => _counts.AddOrUpdate(name, 1, (_, count) => count + 1);

    public int For(string name) => _counts.GetValueOrDefault(name);
}
```

### Does GetOrAdd run the function once?

**No.** If several threads miss at the same moment, each may run the function. Only one result is stored, and all of them receive that one. Usually this is harmless.

When creating the value is expensive, or must happen once, store a `Lazy<T>`:

```csharp
public class Connections<T>(Func<string, T> open)
{
    private readonly ConcurrentDictionary<string, Lazy<T>> _open = new();

    // Several Lazy objects may be created, but only the stored one is ever used.
    public T Get(string server) =>
        _open.GetOrAdd(server, name => new Lazy<T>(() => open(name))).Value;
}
```

A `Lazy` created like this **remembers an exception**, so a failed attempt fails forever. Remove the entry on failure if you want to try again.

### Which one for threads?

| Need | Use |
|---|---|
| Shared lookup, independent keys | `ConcurrentDictionary` |
| Several collections that must agree | A normal collection and one `lock` |
| Pass work between threads | A [channel](../async-concurrency/channels.md) |
| Read often, replace rarely | An immutable collection |
| Load once, then only read | A frozen collection |

`ConcurrentBag` is rarely the right choice. It is best when the same threads both add and take items.

## The tests

```csharp
public class SharingTests
{
    [Fact]
    public void Read_only_types_make_different_promises()
    {
        var team = new Team();
        team.Add("Sam");
        IReadOnlyList<string> view = team.View, snapshot = team.Snapshot();

        ((List<string>)team.Unsafe).Add(""); // breaks the rule about empty names

        Assert.Equal(2, view.Count);    // the view shows later changes
        Assert.Single(snapshot);        // the copy does not
        Assert.IsNotType<List<string>>(view);
        Assert.Throws<NotSupportedException>(() => ((IList<string>)view).Add("Kim"));
    }

    [Fact]
    public void No_rule_is_lost_and_old_versions_do_not_change()
    {
        var rules = new RuleSet();
        rules.Add("first");
        ImmutableList<string> before = rules.Current;

        Parallel.For(0, 20_000, i => rules.Add($"rule {i}"));

        Assert.Single(before);
        Assert.Equal(20_001, rules.Current.Count);
    }

    [Fact]
    public void Frozen_lookup_ignores_case()
    {
        Assert.Equal("Norway", Countries.Find("no"));
        Assert.Null(Countries.Find("XX"));
    }

    [Fact]
    public void Combined_operations_count_every_vote()
    {
        var votes = new Votes();
        Parallel.For(0, 1_000_000, _ =>
        {
            votes.Add("safe");
            votes.AddUnsafe("unsafe");
        });

        Assert.Equal(1_000_000, votes.For("safe"));
        Assert.True(votes.For("unsafe") < 1_000_000); // some votes were lost
    }

    [Fact]
    public async Task GetOrAdd_can_run_twice_but_Lazy_runs_once()
    {
        // Both threads wait inside the function until the other one has arrived.
        using var both = new Barrier(2);
        var plain = new ConcurrentDictionary<string, object>();
        object Create(string _)
        {
            Assert.True(both.SignalAndWait(TimeSpan.FromSeconds(10)));
            return new object();
        }

        object[] results = await Task.WhenAll(
            Task.Run(() => plain.GetOrAdd("key", Create)), Task.Run(() => plain.GetOrAdd("key", Create)));
        Assert.Same(results[0], results[1]); // the function ran twice, but one result won

        int opened = 0;
        var connections = new Connections<object>(_ =>
        {
            Interlocked.Increment(ref opened);
            Thread.Sleep(20);
            return new object();
        });
        Parallel.For(0, 100, _ => connections.Get("server"));
        Assert.Equal(1, opened);
    }
}
```

## Common mistakes

- **Thinking `IReadOnlyList` means that nothing can change.**
- **Ignoring the result of `Add` on an immutable list.** `rules.Add(x);` alone does nothing.
- **Building a large immutable list one item at a time.** Use `CreateBuilder` or `ToImmutableList`.
- **Checking `ContainsKey` and then adding** on a concurrent dictionary. Use `TryAdd` or `GetOrAdd`.
- **Locking a dictionary only when writing.** Readers need the same lock.

## What to say in an interview

1. "`IReadOnlyList` limits the caller, not the owner. For a list that never changes, I would return a copy or an immutable list."
2. "Each call on `ConcurrentDictionary` is safe, but read-then-write is two calls, so I use `AddOrUpdate`."
3. "This data is loaded once and read all the time, so a frozen dictionary fits."

Previous: [How LINQ Runs](./linq-execution.md) · Back to [Collections and LINQ](./index.md)
