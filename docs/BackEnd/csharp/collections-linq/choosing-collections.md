---
title: Choosing a Collection
sidebar_position: 2
---

The collection you choose decides how fast your solution is. In a coding round, replacing a `List` with a `HashSet` is often the whole answer.

## Quick guide

| You need | Use | Main costs |
|---|---|---|
| Items in order, by position | `List<T>` | Index O(1), add at the end O(1) on average, insert at the front O(n) |
| Find a value by key | `Dictionary<TKey, TValue>` | O(1) on average |
| "Have I seen this?" | `HashSet<T>` | O(1) on average |
| First in, first out | `Queue<T>` | O(1) at both ends |
| Last in, first out | `Stack<T>` | O(1) |
| Always the smallest next | `PriorityQueue<T, TPriority>` | Add and remove O(log n), look O(1) |
| Keys kept in sorted order | `SortedDictionary<TKey, TValue>` | O(log n) |
| Sorted set, with smallest, largest and ranges | `SortedSet<T>` | O(log n) |
| A fixed number of items | An array | Index O(1), no extra memory |

**Two questions usually decide it:** how will I **find** items, and does **order** matter?

Things that surprise people:

- `list.Contains(x)` checks every item. Inside a loop, that makes O(n²).
- A `Dictionary` does **not** promise any order when you loop over it.
- `PriorityQueue` gives the **smallest** priority first, and items with equal priority come out in no fixed order.
- `LinkedList<T>` is rarely faster in practice. Its items are spread out in memory, and finding a position is O(n).

## How List works

A `List<T>` holds an array. When the array is full, the list creates one **twice as large** and copies everything.

| Items added | 1 | 5 | 9 | 17 |
|---|---|---|---|---|
| Size of the array | 4 | 8 | 16 | 32 |

Copying is rare enough that `Add` is O(1) **on average**. If you know the size, pass it: `new List<int>(10_000)` avoids all the copying.

## How Dictionary works

1. `GetHashCode` turns the key into a number.
2. That number chooses a **bucket**.
3. `Equals` compares the key with the entries in that bucket.

When it is full, the dictionary grows and puts every entry in its new bucket. See [Hash Table Internals](../../../dsa/hashing/hash-table-internals.md) for building one yourself.

**So a key needs a correct `Equals` and `GetHashCode`.** A class without them compares by reference, and two equal-looking keys are different. A `record` creates both for you.

```csharp
public class PlainKey(string city, int year)
{
    public string City { get; } = city;
    public int Year { get; } = year;
}

public record RecordKey(string City, int Year);
```

**Never change a key after adding it.** Its hash code changes, but it stays in the old bucket, so nobody can find it.

### Look up once

```csharp
public static class Lookup
{
    public static Dictionary<string, int> CountWords(IEnumerable<string> words)
    {
        // The comparer decides which keys are equal.
        var counts = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
        foreach (string word in words)
            counts[word] = counts.GetValueOrDefault(word) + 1;
        return counts;
    }

    public static string NameOf(Dictionary<int, string> names, int id) =>
        names.TryGetValue(id, out string? name) ? name : "unknown";
}
```

Prefer `TryGetValue` to `ContainsKey` followed by reading, which searches twice. Pass a comparer instead of calling `ToLower` on every key, because `ToLower` creates new strings.

## Worked problem: recent items

**Question:** show the last N products that a user viewed, newest first. Viewing a product again moves it to the front.

**Think about the operations.** We need order, a check for duplicates, and removal from the middle. No single collection does all three quickly. For a small N, a simple list is the best answer:

```csharp
public class RecentItems<T>(int limit)
{
    private readonly List<T> _items = new(limit + 1); // newest at the end

    public IEnumerable<T> NewestFirst => _items.AsEnumerable().Reverse();

    public void Add(T item)
    {
        _items.Remove(item);                          // O(n), but n is small
        _items.Add(item);
        if (_items.Count > limit) _items.RemoveAt(0); // also O(n)
    }
}
```

**Cost:** O(N) for each view. With N = 20, that is a few steps in one block of memory, and faster than anything complicated.

**Follow-up: what if N is 100,000?** Combine a dictionary with a linked list, so every step is O(1). This is the [LRU cache](../../../dsa/linked-lists/cache-design.md).

**The lesson:** Big O matters when n is large. When it is small, choose the simple version, **and say why**.

## Collection expressions

From C# 12, square brackets create most collections, and `..` adds the items of another one:

```csharp
public static class Expressions
{
    public static int[] Join(int[] first, List<int> second) => [.. first, 0, .. second];

    public static HashSet<string> Tags() => ["new", "sale", "new"]; // two items
}
```

The compiler picks an efficient way to build the target type. For an interface such as `IReadOnlyList<int>`, it chooses a suitable type for you. C# 15 also lets you pass arguments, such as a comparer: `[with(StringComparer.OrdinalIgnoreCase), "a", "A"]`.

## The tests

```csharp
public class CollectionTests
{
    [Fact]
    public void List_doubles_its_array()
    {
        var list = new List<int>();
        var sizes = new List<int>();
        for (int i = 0; i < 17; i++)
        {
            list.Add(i);
            if (!sizes.Contains(list.Capacity)) sizes.Add(list.Capacity);
        }
        Assert.Equal([4, 8, 16, 32], sizes);
    }

    [Fact]
    public void Keys_need_value_equality()
    {
        var plain = new Dictionary<PlainKey, int> { [new PlainKey("Oslo", 2026)] = 1 };
        var record = new Dictionary<RecordKey, int> { [new RecordKey("Oslo", 2026)] = 1 };

        Assert.False(plain.ContainsKey(new PlainKey("Oslo", 2026)));
        Assert.True(record.ContainsKey(new RecordKey("Oslo", 2026)));
    }

    [Fact]
    public void Words_are_counted_without_looking_at_case()
    {
        Dictionary<string, int> counts = Lookup.CountWords(["To", "be", "or", "not", "to", "BE"]);
        Assert.Equal(2, counts["to"]);
        Assert.Equal(2, counts["be"]);
        Assert.Equal(4, counts.Count);
        Assert.Equal("unknown", Lookup.NameOf(new() { [1] = "Sam" }, 2));
    }

    [Fact]
    public void Recent_items_are_unique_and_limited()
    {
        var recent = new RecentItems<string>(3);
        foreach (string item in new[] { "a", "b", "c", "a", "a", "d" }) recent.Add(item);
        Assert.Equal(["d", "a", "c"], recent.NewestFirst);
    }

    [Fact]
    public void Expressions_join_and_remove_duplicates()
    {
        Assert.Equal([1, 2, 0, 3], Expressions.Join([1, 2], [3]));
        Assert.Equal(2, Expressions.Tags().Count);
    }
}
```

## Common mistakes

- **`List.Contains` inside a loop.** Use a `HashSet`.
- **Changing a list while looping over it with `foreach`.** It throws. Use `RemoveAll`, or loop backward by index.
- **Reading a missing key with `[key]`.** It throws `KeyNotFoundException`.
- **Changing a struct inside a list.** `list[0].X = 5` does not compile, because you would change a copy. Replace the whole item.
- **Relying on the order of a dictionary** because it looked right in a test.

## What to say in an interview

1. "I look items up by ID many times, so I will build a dictionary first. That is O(n) once, then O(1) for each lookup."
2. "These costs are averages. Many equal hash codes would make a lookup O(n)."
3. "With only 20 items, a list is simpler and just as fast."

Next: [Iterators and Async Streams](./iterators.md)
