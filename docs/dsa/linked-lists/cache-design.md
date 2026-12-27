---
title: Cache Design with LRU
sidebar_position: 5
---

A least recently used (LRU) cache keeps a limited number of items. When it is full, it removes the one that has gone unused the longest. This is a very common interview question because it combines two data structures and leads naturally to design follow-ups.

## The question

Build a cache with a fixed capacity where both operations take O(1) time:

- `TryGet(key)` returns the value and marks the item as recently used.
- `Put(key, value)` adds or updates an item, and removes the least recently used one if the cache is full.

## Choosing the data structures

No single structure is enough:

| Structure | Find by key | Move to "most recent" | Find the oldest |
|---|---|---|---|
| Hash map | O(1) | No order | No order |
| Array or list | O(n) | O(n) | O(1) |
| Doubly linked list | O(n) | O(1), given the node | O(1) |
| **Hash map and doubly linked list** | **O(1)** | **O(1)** | **O(1)** |

The map goes from a key to its **node**. The list keeps nodes in order of use, newest at the front.

**Why doubly linked?** To remove a node, you must update the one before it. With a singly linked list, finding that node takes O(n).

**Why store the key in the node?** When you remove the oldest node, you must also delete its entry from the map, and for that you need its key.

## Implementation from scratch

Interviewers often ask you not to use a built-in linked list. Two permanent placeholder nodes, `head` and `tail`, mean that every real node always has a neighbor on both sides. That removes all the null checks.

```csharp
public class LruCache<TKey, TValue> where TKey : notnull
{
    private class Node
    {
        public TKey Key = default!;
        public TValue Value = default!;
        public Node Previous = null!;
        public Node Next = null!;
    }

    private readonly int _capacity;
    private readonly Dictionary<TKey, Node> _map = [];
    private readonly Node _head = new(); // the node after this is the newest
    private readonly Node _tail = new(); // the node before this is the oldest

    public LruCache(int capacity)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(capacity);
        _capacity = capacity;
        _head.Next = _tail;
        _tail.Previous = _head;
    }

    public int Count => _map.Count;

    public bool TryGet(TKey key, out TValue value)
    {
        if (!_map.TryGetValue(key, out Node? node))
        {
            value = default!;
            return false;
        }

        Remove(node);
        AddToFront(node);
        value = node.Value;
        return true;
    }

    public void Put(TKey key, TValue value)
    {
        if (_map.TryGetValue(key, out Node? existing))
        {
            existing.Value = value;
            Remove(existing);
            AddToFront(existing);
            return;
        }

        if (_map.Count == _capacity)
        {
            Node oldest = _tail.Previous;
            Remove(oldest);
            _map.Remove(oldest.Key);
        }

        var node = new Node { Key = key, Value = value };
        _map[key] = node;
        AddToFront(node);
    }

    private static void Remove(Node node)
    {
        node.Previous.Next = node.Next;
        node.Next.Previous = node.Previous;
    }

    private void AddToFront(Node node)
    {
        node.Previous = _head;
        node.Next = _head.Next;
        _head.Next.Previous = node;
        _head.Next = node;
    }
}
```

Trace with a capacity of 2:

| Call | Newest to oldest | Result |
|---|---|---|
| `Put(1, A)` | 1 | |
| `Put(2, B)` | 2, 1 | |
| `TryGet(1)` | 1, 2 | A |
| `Put(3, C)` | 3, 1 | 2 is removed |
| `TryGet(2)` | 3, 1 | Not found |

**Cost:** O(1) on average for both operations. O(capacity) space.

If built-in types are allowed, a `LinkedList<T>` with a `Dictionary<TKey, LinkedListNode<T>>` is shorter and works the same way.

## Follow-up: make it thread-safe

Even a read changes the list order, so two reads at once can damage it. This surprises many candidates.

- **Start with one lock** around both methods. It is correct and easy to explain.
- **A reader-writer lock does not help**, because every read also writes.
- **`ConcurrentDictionary` alone is not enough.** It protects the map but not the list, and both must change together.
- **If the lock becomes a bottleneck,** split the cache into several smaller ones and choose one by the key's hash. Each has its own lock. The removal order is then only approximately LRU, which is usually fine.

## Follow-up: add an expiry time

Store an expiry time in each node and check it when reading. If the item has expired, remove it and report a miss.

Items that are never read again stay until they are pushed out. If that wastes too much memory, run a cleanup now and then, or keep a heap ordered by expiry time.

Pass the clock in as a dependency, such as .NET's `TimeProvider`. Tests can then move time forward instead of waiting.

## Follow-up: LRU or LFU?

| Policy | Removes | Good for | Weakness |
|---|---|---|---|
| **LRU** | The item unused for the longest time | Recent items are likely to be needed again | One large scan can push out all the useful items |
| **LFU** | The item used least often | Popularity is stable | Old favorites stay too long |

An O(1) LFU cache keeps a separate linked list for each use count and remembers the smallest count. When an item is used, it moves to the list for the next count. When the cache is full, remove the oldest item from the list with the smallest count.

## Follow-up: many servers

A cache inside one server is fast, but each server has its own copy, and copies can disagree. A shared cache such as Redis fixes that at the cost of a network call. See [Caching Strategies](/docs/system-design/Caching%20Strategies) for the design discussion.

## Common mistakes

- **Not moving an item when it is updated.** `Put` on an existing key counts as a use.
- **Removing an item when only updating.** Check for the existing key before checking capacity.
- **Forgetting to delete from the map** when removing a node from the list. The map then grows forever.
- **Connecting pointers in the wrong order.** In `AddToFront`, change `_head.Next` last.

## What to say in an interview

1. "I need fast lookup and fast reordering, so I will combine a hash map with a doubly linked list."
2. "Placeholder nodes at both ends remove the edge cases."
3. Write `Remove` and `AddToFront` first. The rest is then short.
4. Test a capacity of 1, updating an existing key, and reading an item just before the cache is full.
5. Offer the next steps yourself: thread safety, expiry and measuring the hit rate.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| LRU Cache | Medium | Write it from scratch in under 25 minutes |
| Insert Delete GetRandom O(1) | Medium | Combining a map with an array |
| Design Browser History | Medium | Moving back and forward |
| LFU Cache | Hard | A list for each use count |
| All O(1) Data Structure | Hard | Ordered groups of counts |

Previous: [Merging, Reordering and Copying](./merging-and-reordering.md) · Back to [Linked Lists](./index.md)
