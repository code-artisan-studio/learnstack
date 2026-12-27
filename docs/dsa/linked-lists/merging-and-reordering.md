---
title: Merging, Reordering and Copying
sidebar_position: 4
---

Harder linked list questions are usually two or three easy ones joined together. Once you can split, reverse and merge, you can build most of them from those parts.

These examples use the `ListNode` class from [Linked List Fundamentals](./fundamentals-and-reversal.md).

## Merging two sorted lists

**Question:** combine two sorted lists into one sorted list.

Keep a `tail` pointer at the end of the result. Attach the smaller of the two front nodes each time.

```csharp
public static ListNode? Merge(ListNode? a, ListNode? b)
{
    var dummy = new ListNode();
    ListNode tail = dummy;

    while (a != null && b != null)
    {
        if (a.Val <= b.Val)
        {
            tail.Next = a;
            a = a.Next;
        }
        else
        {
            tail.Next = b;
            b = b.Next;
        }
        tail = tail.Next;
    }

    tail.Next = a ?? b; // attach whatever is left
    return dummy.Next;
}
```

Using `<=` keeps equal values in their original order, which makes the merge **stable**.

**Cost:** O(n + m) time, O(1) space, because existing nodes are reused.

## Sorting a list

**Question:** sort a linked list in O(n log n) time.

Merge sort suits linked lists because merging needs no extra array. Quicksort and heapsort lose their main advantage without fast access by index.

Split at the **first** middle, sort each half, then merge.

```csharp
public static ListNode? SortList(ListNode? head)
{
    if (head?.Next == null) return head;

    ListNode slow = head;
    ListNode? fast = head.Next; // gives the first middle
    while (fast?.Next != null)
    {
        slow = slow.Next!;
        fast = fast.Next.Next;
    }

    ListNode? second = slow.Next;
    slow.Next = null; // cut the list in two

    return Merge(SortList(head), SortList(second));
}
```

Without the cut, the first half still contains the second, and the recursion never ends.

**Cost:** O(n log n) time. O(log n) space for the call stack. A bottom-up version, which merges runs of 1, 2, 4 and so on, reaches O(1) space.

## Merging k sorted lists

**Question:** combine `k` sorted lists that hold n nodes in total.

| Method | Time | Extra space |
|---|---|---|
| Merge them one after another | O(n × k) | O(1) |
| Merge in pairs, like a tournament | O(n log k) | O(1) with a loop |
| Heap holding the front of each list | O(n log k) | O(k) |

Merging one at a time is slow because early nodes are visited again in every later merge. Merging in pairs gives each node only about log k visits.

```csharp
public static ListNode? MergeKLists(ListNode?[] lists)
{
    var heap = new PriorityQueue<ListNode, int>();
    foreach (ListNode? list in lists)
        if (list != null) heap.Enqueue(list, list.Val);

    var dummy = new ListNode();
    ListNode tail = dummy;

    while (heap.TryDequeue(out ListNode? smallest, out _))
    {
        tail.Next = smallest;
        tail = smallest;
        if (smallest.Next != null) heap.Enqueue(smallest.Next, smallest.Next.Val);
    }

    return dummy.Next;
}
```

The heap version is easy to explain. It also works when each list is a stream or a file too large for memory.

## Reordering: first, last, second, second last

**Question:** change `1 → 2 → 3 → 4 → 5` into `1 → 5 → 2 → 4 → 3`.

This needs the end of the list, which a singly linked list cannot reach easily. Combine three steps you already know:

1. Split the list at the middle.
2. Reverse the second half.
3. Join the halves by taking one node from each in turn.

```csharp
public static void Reorder(ListNode? head)
{
    if (head?.Next == null) return;

    // 1. Split
    ListNode slow = head;
    ListNode? fast = head.Next;
    while (fast?.Next != null)
    {
        slow = slow.Next!;
        fast = fast.Next.Next;
    }
    ListNode? second = Reverse(slow.Next);
    slow.Next = null;

    // 3. Take one from each half in turn
    ListNode? first = head;
    while (second != null)
    {
        ListNode? firstNext = first!.Next;
        ListNode? secondNext = second.Next;

        first.Next = second;
        second.Next = firstNext;

        first = firstNext;
        second = secondNext;
    }
}
```

`Reverse` is the function from the [first lesson](./fundamentals-and-reversal.md). In an interview, name the three steps first, then write each as a small function.

The same split and reverse also check whether a list is a palindrome in O(1) space.

**Cost:** O(n) time, O(1) space.

## Adding two numbers

**Question:** each list holds a number with its lowest digit first. Return their sum in the same form.

```csharp
public static ListNode? AddTwoNumbers(ListNode? a, ListNode? b)
{
    var dummy = new ListNode();
    ListNode tail = dummy;
    int carry = 0;

    while (a != null || b != null || carry > 0)
    {
        int sum = carry + (a?.Val ?? 0) + (b?.Val ?? 0);
        carry = sum / 10;

        tail.Next = new ListNode(sum % 10);
        tail = tail.Next;

        a = a?.Next;
        b = b?.Next;
    }

    return dummy.Next;
}
```

Including `carry > 0` in the loop handles cases such as 99 + 1, where the answer has an extra digit.

**Cost:** O(max(n, m)) time. The result uses the same amount of space.

## Copying a list with random pointers

**Question:** each node also has a `Random` pointer to any node, or to null. Make a full copy that shares nothing with the original.

A `Random` pointer may lead to a node you have not copied yet. Create all the copies first, then connect them using a map from old nodes to new ones.

```csharp
public class RandomNode(int val)
{
    public int Val = val;
    public RandomNode? Next, Random;
}

public static RandomNode? CopyRandomList(RandomNode? head)
{
    var copies = new Dictionary<RandomNode, RandomNode>();

    for (RandomNode? node = head; node != null; node = node.Next)
        copies[node] = new RandomNode(node.Val);

    foreach (var (original, copy) in copies)
    {
        if (original.Next != null) copy.Next = copies[original.Next];
        if (original.Random != null) copy.Random = copies[original.Random];
    }

    return head == null ? null : copies[head];
}
```

**Cost:** O(n) time, O(n) space.

**Follow-up: can you avoid the map?** Yes. Insert each copy directly after its original, so the copy of any node is always `node.Next`. Set the random pointers, then separate the two lists. It uses O(1) extra space but changes the original for a while, so it is unsafe if another thread is reading it.

The same map idea copies any linked structure, including a [graph](../graphs/index.md).

## Common mistakes

- **Not cutting the list** after finding the middle.
- **Splitting at the second middle**, which never shrinks a list of two nodes.
- **Dropping the final carry** when adding numbers.
- **Pointing a copy at an original node.** Every pointer in the copy must lead to another copy.

## What to say in an interview

1. "This breaks into three steps I can test separately: split, reverse and join."
2. "I am reusing the nodes, so extra space is O(1)."
3. For k lists: "Merging in pairs or using a heap brings the cost from n × k down to n log k."
4. Test empty lists, lists of different lengths, and odd and even sizes.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Merge Two Sorted Lists | Easy | Tail pointer |
| Palindrome Linked List | Easy | Split and reverse |
| Add Two Numbers | Medium | Carrying |
| Reorder List | Medium | Three steps combined |
| Sort List | Medium | Merge sort |
| Copy List with Random Pointer | Medium | Map from old to new |
| Merge k Sorted Lists | Hard | Heap or pairs |

Previous: [Fast and Slow Pointers](./fast-and-slow-pointers.md) · Next: [Cache Design](./cache-design.md)
