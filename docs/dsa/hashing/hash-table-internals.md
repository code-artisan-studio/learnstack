---
title: Hash Table Internals
sidebar_position: 2
---

A hash table finds a value by calculating where it should be, instead of searching for it. You use one in many coding questions, so expect follow-ups about how it works.

## How it works

1. A **hash function** turns the key into a number.
2. That number, modulo the number of **buckets**, picks a bucket.
3. The table compares keys inside that bucket to find the exact match.

With 8 buckets, a key whose hash is 42 goes to bucket `42 % 8 = 2`.

| Operation | Average | Worst case |
|---|---|---|
| Look up, insert, delete | O(1) | O(n) |
| Visit every item | O(n) | O(n) |
| Find the smallest key | O(n) | O(n) |

Hashing the key also has a cost. For a string of length m, it is O(m).

## Collisions

Two different keys can land in the same bucket. This is unavoidable, because there are far more possible keys than buckets.

| Approach | How it works | Strength | Weakness |
|---|---|---|---|
| **Separate chaining** | Each bucket holds a list of entries | Simple, and deleting is easy | Extra memory for links |
| **Open addressing** | Look for another free slot in the same array | Uses the processor cache well | Slows sharply when nearly full, and deleting needs care |

**Why deleting is harder with open addressing:** clearing a slot can break the search path to a later key. Tables usually leave a marker, called a tombstone, to say "keep looking".

## Load factor and resizing

The **load factor** is the number of items divided by the number of buckets. As it rises, buckets get fuller and lookups slow down.

When it passes a limit, the table creates more buckets and places every item again. That step costs O(n), but doubling the size makes it rare, so inserts stay O(1) amortized. It is the same argument as for a [dynamic array](../arrays/fundamentals.md).

## Worked problem: Design HashMap

**Question:** build a map from `int` to `int` without using a built-in hash table.

```csharp
public class IntHashMap
{
    private class Entry(int key, int value, Entry? next)
    {
        public int Key { get; } = key;
        public int Value { get; set; } = value;
        public Entry? Next { get; set; } = next;
    }

    private Entry?[] _buckets = new Entry?[8];

    public int Count { get; private set; }

    public void Put(int key, int value)
    {
        Entry? existing = Find(key);
        if (existing != null)
        {
            existing.Value = value;
            return;
        }

        if (Count >= _buckets.Length * 3 / 4) Resize();

        int index = IndexOf(key, _buckets.Length);
        _buckets[index] = new Entry(key, value, _buckets[index]);
        Count++;
    }

    public bool TryGet(int key, out int value)
    {
        Entry? entry = Find(key);
        value = entry?.Value ?? 0;
        return entry != null;
    }

    public bool Remove(int key)
    {
        int index = IndexOf(key, _buckets.Length);
        Entry? previous = null;

        for (Entry? e = _buckets[index]; e != null; previous = e, e = e.Next)
        {
            if (e.Key != key) continue;

            if (previous == null) _buckets[index] = e.Next;
            else previous.Next = e.Next;
            Count--;
            return true;
        }

        return false;
    }

    private Entry? Find(int key)
    {
        Entry? e = _buckets[IndexOf(key, _buckets.Length)];
        while (e != null && e.Key != key) e = e.Next;
        return e;
    }

    private void Resize()
    {
        var larger = new Entry?[_buckets.Length * 2];

        foreach (Entry? head in _buckets)
            for (Entry? e = head; e != null; e = e.Next)
            {
                int index = IndexOf(e.Key, larger.Length);
                larger[index] = new Entry(e.Key, e.Value, larger[index]);
            }

        _buckets = larger;
    }

    // Clearing the sign bit keeps the index from being negative.
    private static int IndexOf(int key, int size) => (key & int.MaxValue) % size;
}
```

Items must be placed again during a resize because their bucket depends on the table size. With 8 buckets, 42 belongs in bucket 2. With 16, it belongs in bucket 10.

## What causes the worst case

If every key lands in one bucket, the table becomes a linked list and each lookup costs O(n). There are two usual causes:

- **A poor hash function**, such as using only the length of a string.
- **An attack.** Someone who can predict the hash function can send many colliding keys to slow down a server. This is called hash flooding. .NET reduces the risk by using a different random seed for string hashes each time a program runs.

That is also why you should never save the result of `GetHashCode()` to a file or database. It can change the next time the program runs.

## Custom keys

To use your own type as a key, follow two rules:

1. **Equal keys must have equal hash codes.** Otherwise the table looks in the wrong bucket.
2. **A key must not change while it is in the table.** If its hash code changes, the item is still stored but can no longer be found.

The simplest correct key in C# is a `readonly record struct`, which generates equality and hashing from its fields:

```csharp
public readonly record struct Cell(int Row, int Col);
```

Avoid using an array or a `List<T>` as a key. C# compares them by reference, so two lists with the same items count as different keys.

## Hash table or something else?

| Need | Use |
|---|---|
| Fast lookup, order does not matter | Hash table |
| Sorted keys, or the nearest key | Balanced tree, such as `SortedDictionary` or `SortedSet` |
| Keys from a small known range, such as `a` to `z` | A plain array |
| Repeatedly removing the smallest item | [Heap](../trees/index.md) |

## Common mistakes

- **Calling it O(1) without "on average".** Say both the average and the worst case.
- **Relying on the order of items.** `Dictionary` does not guarantee one.
- **Looking up twice.** Use `TryGetValue` instead of `ContainsKey` followed by a read.
- **Sharing a `Dictionary` between threads** when at least one writes. Use a lock or `ConcurrentDictionary`.

## What to say in an interview

1. "Lookups are O(1) on average, and O(n) if many keys collide."
2. "I am trading O(n) memory for speed."
3. "The keys are only lowercase letters, so an array of 26 is simpler and faster."

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Design HashSet | Easy | Buckets and collisions |
| Design HashMap | Easy | Updating, deleting and resizing |
| Insert Delete GetRandom O(1) | Medium | Combining a map with an array |

Next: [Counting and Grouping](./counting-and-grouping.md)
