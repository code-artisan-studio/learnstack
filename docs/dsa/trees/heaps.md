---
title: Heaps and Priority Queues
sidebar_position: 5
---

A heap gives you the smallest (or largest) item instantly, even as items are added and removed. A **priority queue** is the idea, and a heap is the usual way to build one.

## When to use it

Look for these signs in the question:

- "Top k", "kth largest" or "k closest".
- Repeatedly taking the smallest or largest item while new ones arrive.
- Merging several sorted inputs.
- Scheduling by priority or time.

## How it works

In a **min-heap**, every parent is less than or equal to its children. The smallest item is therefore always at the top. Items on the same level have no particular order.

A heap is a complete tree, so it fits in an array with no pointers:

| Relation | Index |
|---|---|
| Parent of i | `(i - 1) / 2` |
| Left child of i | `2 * i + 1` |
| Right child of i | `2 * i + 2` |

| Operation | Cost | How |
|---|---|---|
| Look at the top | O(1) | Read index 0 |
| Add | O(log n) | Put it at the end, then move it **up** |
| Remove the top | O(log n) | Move the last item to the top, then move it **down** |
| Build from n items | O(n) | Move down each parent, starting from the last |
| Find any other item | O(n) | A heap is not made for searching |

**Why is building O(n), not O(n log n)?** Most nodes are near the bottom and can move only a step or two. Very few can move the full height.

## Building a min-heap

```csharp
public class MinHeap
{
    private readonly List<int> _items = [];

    public int Count => _items.Count;

    public int Peek() => _items[0];

    public void Add(int value)
    {
        _items.Add(value);
        int i = _items.Count - 1;

        while (i > 0 && _items[i] < _items[(i - 1) / 2])
        {
            Swap(i, (i - 1) / 2);
            i = (i - 1) / 2;
        }
    }

    public int RemoveMin()
    {
        int min = _items[0];
        _items[0] = _items[^1];
        _items.RemoveAt(_items.Count - 1);

        int i = 0;
        while (2 * i + 1 < _items.Count)
        {
            int child = 2 * i + 1;
            if (child + 1 < _items.Count && _items[child + 1] < _items[child]) child++;
            if (_items[i] <= _items[child]) break;

            Swap(i, child);
            i = child;
        }

        return min;
    }

    private void Swap(int a, int b) => (_items[a], _items[b]) = (_items[b], _items[a]);
}
```

When moving down, swap with the **smaller** child. Swapping with the larger one would put it above its smaller sibling and break the rule.

## Using it in C#

`PriorityQueue<TElement, TPriority>` is a min-heap: the **lowest** priority value comes out first.

- **For a max-heap**, pass a reversed comparer: `Comparer<int>.Create((a, b) => b.CompareTo(a))`. Avoid using `-value`, which overflows for the smallest `int`.
- **Equal priorities** come out in no guaranteed order. If you need first in, first out, add a sequence number to the priority.
- **Changing a priority** is not supported directly. Add the item again and ignore the old entry when it comes out.

## Top k: use the opposite heap

**Question:** find the kth largest item in a stream.

Keep a **min-heap** with the `k` largest items seen so far. Its top is the smallest of those, which is exactly the kth largest. When a new item arrives, add it and remove the smallest.

```csharp
public class KthLargestStream
{
    private readonly int _k;
    private readonly PriorityQueue<int, int> _largest = new();

    public KthLargestStream(int k, IEnumerable<int> initial)
    {
        _k = k;
        foreach (int value in initial) Add(value);
    }

    public int Add(int value)
    {
        _largest.Enqueue(value, value);
        if (_largest.Count > _k) _largest.Dequeue();
        return _largest.Peek(); // valid once k items have arrived
    }
}
```

It feels backward at first. Remember: to keep the largest items, you must quickly find the **weakest** one to throw away.

**Cost:** O(log k) for each item, O(k) space. It does not matter how long the stream is.

### K Closest Points to Origin

Here you want the smallest distances, so use a **max-heap** of size `k`.

```csharp
public static int[][] KClosest(int[][] points, int k)
{
    var farthestFirst = Comparer<long>.Create((a, b) => b.CompareTo(a));
    var closest = new PriorityQueue<int[], long>(farthestFirst);

    foreach (int[] p in points)
    {
        long distance = (long)p[0] * p[0] + (long)p[1] * p[1];
        closest.Enqueue(p, distance);
        if (closest.Count > k) closest.Dequeue();
    }

    return closest.UnorderedItems.Select(item => item.Element).ToArray();
}
```

There is no need for a square root, because comparing squared distances gives the same order.

[Quickselect](../sorting/sorting-patterns.md) is O(n) on average when all the points are in memory. Mention both.

## Two heaps: median of a stream

**Question:** support adding numbers and reading the median at any time.

Split the numbers into two halves:

- `low` holds the smaller half in a **max-heap**, so its largest is on top.
- `high` holds the larger half in a **min-heap**, so its smallest is on top.

The median is always at one or both tops.

```csharp
public class MedianFinder
{
    private readonly PriorityQueue<int, int> _low =
        new(Comparer<int>.Create((a, b) => b.CompareTo(a)));
    private readonly PriorityQueue<int, int> _high = new();

    public void Add(int value)
    {
        // Pass the value through low, so high always receives low's largest.
        _low.Enqueue(value, value);
        int moved = _low.Dequeue();
        _high.Enqueue(moved, moved);

        if (_high.Count > _low.Count)
        {
            moved = _high.Dequeue();
            _low.Enqueue(moved, moved);
        }
    }

    public double Median() => _low.Count > _high.Count
        ? _low.Peek()
        : (_low.Peek() + (double)_high.Peek()) / 2;
}
```

Two rules hold after every `Add`:

1. Nothing in `low` is larger than anything in `high`.
2. `low` has the same number of items as `high`, or one more.

**Cost:** O(log n) to add, O(1) to read, O(n) space.

**Follow-up: what if there are far too many numbers to store?** If all values fall in a small range, count each one. Otherwise, use an approximate method, such as a histogram or a t-digest. Monitoring systems estimate percentiles this way.

## Scheduling: Task Scheduler

**Question:** each task type needs `n` time slots between two runs. What is the least time to finish all tasks?

Always run the type with the most tasks left. A max-heap picks it, and a queue holds the types that are cooling down.

```csharp
public static int LeastInterval(char[] tasks, int n)
{
    var ready = new PriorityQueue<int, int>(Comparer<int>.Create((a, b) => b.CompareTo(a)));
    foreach (var group in tasks.GroupBy(t => t))
        ready.Enqueue(group.Count(), group.Count());

    var cooling = new Queue<(int Remaining, int ReadyAt)>();
    int time = 0;

    while (ready.Count > 0 || cooling.Count > 0)
    {
        time++;

        if (cooling.Count > 0 && cooling.Peek().ReadyAt == time)
        {
            int back = cooling.Dequeue().Remaining;
            ready.Enqueue(back, back);
        }

        if (ready.TryDequeue(out int remaining, out _) && remaining > 1)
            cooling.Enqueue((remaining - 1, time + n + 1));
    }

    return time;
}
```

**Cost:** O(t) time, where t is the final length, because there are at most 26 task types in the original question.

## Common mistakes

- **Choosing the wrong heap for top k.** For the k largest, use a min-heap.
- **Assuming the heap's array is sorted.** Only the top is guaranteed.
- **Removing before checking the size** when fewer than `k` items have arrived.
- **Using a heap when one pass is enough.** For only the single largest item, use a variable.

## What to say in an interview

1. "I repeatedly need the smallest item, so a heap fits."
2. "I only keep k items, so memory stays at O(k) even for an endless stream."
3. For top k: compare sorting, a heap and quickselect.
4. Test `k` equal to 1, `k` equal to n, and repeated values.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Kth Largest Element in a Stream | Easy | The opposite heap |
| Last Stone Weight | Easy | Max-heap |
| K Closest Points to Origin | Medium | Max-heap of size k |
| Task Scheduler | Medium | Heap with a cooling queue |
| Find Median from Data Stream | Hard | Two heaps |
| Merge k Sorted Lists | Hard | [Merging](../linked-lists/merging-and-reordering.md) |

Previous: [Binary Search Trees](./binary-search-trees.md) · Next: [Tries](./tries.md)
