---
title: Stack and Queue Fundamentals
sidebar_position: 2
---

A stack returns the newest item first. A queue returns the oldest item first. Both are simple on purpose: limiting what you can do makes the code easier to reason about.

## The basics

| | Stack | Queue |
|---|---|---|
| Order | Last in, first out | First in, first out |
| C# type | `Stack<T>` | `Queue<T>` |
| Add | `Push` | `Enqueue` |
| Remove | `Pop` | `Dequeue` |
| Look without removing | `Peek` | `Peek` |
| Typical use | Undo, nesting, depth-first search | Task lines, breadth-first search |

All of these cost O(1), or O(1) amortized when adding makes the internal array grow.

A **deque** (double-ended queue) can add and remove at both ends. C# has no built-in deque, but `LinkedList<T>` can do the job.

The **call stack** is a stack too. That is why any recursive solution can be rewritten with an explicit one.

## Building a queue with a circular buffer

**Question:** build a queue with a fixed capacity on top of an array.

Removing from the front of an array normally means shifting everything. Instead, move the starting position and let the positions wrap around to the beginning.

```csharp
public class CircularQueue(int capacity)
{
    private readonly int[] _items = new int[capacity];
    private int _head;

    public int Count { get; private set; }

    public bool TryEnqueue(int value)
    {
        if (Count == _items.Length) return false;

        _items[(_head + Count) % _items.Length] = value;
        Count++;
        return true;
    }

    public bool TryDequeue(out int value)
    {
        value = 0;
        if (Count == 0) return false;

        value = _items[_head];
        _head = (_head + 1) % _items.Length;
        Count--;
        return true;
    }
}
```

Storing `Count` avoids a classic problem. If you store only a head and a tail position, they are equal both when the queue is empty and when it is full.

Circular buffers are common in drivers, audio and networking, because they never allocate memory after they are created.

**Cost:** O(1) for each operation, O(capacity) space.

## Building a queue from two stacks

**Question:** build a queue using only stacks.

Put new items on an `incoming` stack. When you need the oldest item, pour everything into an `outgoing` stack, which reverses the order.

```csharp
public class QueueFromStacks
{
    private readonly Stack<int> _incoming = new();
    private readonly Stack<int> _outgoing = new();

    public bool IsEmpty => _incoming.Count == 0 && _outgoing.Count == 0;

    public void Enqueue(int value) => _incoming.Push(value);

    public int Dequeue()
    {
        Refill();
        return _outgoing.Pop();
    }

    public int Peek()
    {
        Refill();
        return _outgoing.Peek();
    }

    private void Refill()
    {
        if (_outgoing.Count > 0) return; // refilling now would break the order

        while (_incoming.Count > 0)
            _outgoing.Push(_incoming.Pop());
    }
}
```

**Why this is O(1) amortized:** a single `Dequeue` may move n items. But each item is moved only once in its life, so n operations do O(n) work in total.

## Stack with a minimum

**Question:** build a stack that can also return its smallest value in O(1) time.

One variable is not enough. When the smallest value is removed, you need to know the one before it. Store the minimum so far next to each item.

```csharp
public class MinStack
{
    private readonly Stack<(int Value, int Min)> _items = new();

    public void Push(int value)
    {
        int min = _items.Count == 0 ? value : Math.Min(value, _items.Peek().Min);
        _items.Push((value, min));
    }

    public int Pop() => _items.Pop().Value;

    public int Top() => _items.Peek().Value;

    public int Min() => _items.Peek().Min;
}
```

| Action | Stack, as value and minimum | `Min()` |
|---|---|---|
| Push 5 | (5, 5) | 5 |
| Push 2 | (5, 5) (2, 2) | 2 |
| Push 7 | (5, 5) (2, 2) (7, 2) | 2 |
| Pop, pop | (5, 5) | 5 |

The idea is useful elsewhere: **save the state with each item**, and removing the item restores the earlier state for free.

**Cost:** O(1) for every operation, O(n) space.

## Replacing recursion with a stack

Recursion is limited by the size of the call stack. An explicit stack uses ordinary memory, so it can go much deeper.

1. Push the starting item.
2. While the stack is not empty, pop an item and process it.
3. Push the items it leads to, **in reverse order** if the order matters.

This matters when the input may be deeply nested, or when someone could send such input to crash your service.

## Common mistakes

- **Reading an empty stack or queue.** In C#, `Pop`, `Peek` and `Dequeue` throw an exception. Check `Count`, or use `TryPop` and `TryDequeue`.
- **Using `List<T>.RemoveAt(0)` as a queue.** It shifts every item and costs O(n).
- **Refilling too early** in the two-stack queue.
- **Sharing them between threads.** `Stack<T>` and `Queue<T>` are not thread-safe. Use `ConcurrentQueue<T>`, or `Channel<T>` when consumers must wait for work.

## What to say in an interview

1. "I need the most recent item first, so a stack fits."
2. "One call can be O(n), but each item moves only once, so it is O(1) amortized."
3. Ask what should happen on an empty read: throw, return a default, or wait.
4. Test an empty structure, one item, a full buffer, and wrapping around.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Implement Queue using Stacks | Easy | Amortized cost |
| Implement Stack using Queues | Easy | The reverse exercise |
| Min Stack | Medium | Saving state with each item |
| Design Circular Queue | Medium | Wrapping around |
| Binary Search Tree Iterator | Medium | Replacing recursion |

Next: [Parsing and Simulation](./parsing-and-simulation.md)
