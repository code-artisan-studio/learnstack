---
title: Fast and Slow Pointers
sidebar_position: 3
---

You cannot jump to the middle of a linked list or count backward from its end. Two pointers that move at different speeds, or start at different times, solve both problems in one pass.

## When to use it

Look for these signs in the question:

- Find the middle, or a position counted from the end.
- Detect a cycle.
- Solve it in one pass, or with O(1) extra space.

These examples use the `ListNode` class from [Linked List Fundamentals](./fundamentals-and-reversal.md).

## Finding the middle

Move one pointer a single step and the other two steps. When the fast one reaches the end, the slow one is in the middle.

```csharp
public static ListNode? Middle(ListNode? head)
{
    ListNode? slow = head, fast = head;

    while (fast?.Next != null)
    {
        slow = slow!.Next;
        fast = fast.Next.Next;
    }

    return slow;
}
```

With an even number of nodes there are two middles, and the starting point decides which one you get:

| Start | Result for `1 → 2 → 3 → 4` | Use it for |
|---|---|---|
| `fast = head` | 3, the second middle | Returning the middle |
| `fast = head.Next` | 2, the first middle | Splitting the list in two |

This difference causes many bugs. Decide which middle you need before writing the loop.

**Cost:** O(n) time, O(1) space.

## Detecting a cycle

**Question:** does following the pointers ever lead back to an earlier node?

A hash set of visited nodes works but uses O(n) space. With two speeds, you need no extra memory.

```csharp
public static bool HasCycle(ListNode? head)
{
    ListNode? slow = head, fast = head;

    while (fast?.Next != null)
    {
        slow = slow!.Next;
        fast = fast.Next.Next;
        if (slow == fast) return true;
    }

    return false;
}
```

**Why they must meet:** once both are inside the cycle, the fast pointer gets one node closer to the slow one at each step. The gap shrinks by exactly one, so it always reaches zero and can never be jumped over.

Compare the **nodes**, not their values. Different nodes can hold the same value.

## Finding where the cycle starts

**Question:** return the first node of the cycle, or null if there is none.

After the pointers meet, start a new pointer at the head. Move both one step at a time. They meet at the start of the cycle.

```csharp
public static ListNode? CycleStart(ListNode? head)
{
    ListNode? slow = head, fast = head;

    while (fast?.Next != null)
    {
        slow = slow!.Next;
        fast = fast.Next.Next;
        if (slow != fast) continue;

        ListNode? start = head;
        while (start != slow)
        {
            start = start!.Next;
            slow = slow!.Next;
        }
        return start;
    }

    return null;
}
```

### Why this works

Learn this proof, because "why?" is the usual follow-up. Name three distances:

- **a**: from the head to the start of the cycle
- **b**: from the start of the cycle to the meeting point
- **c**: the length of the cycle

1. When they meet, the slow pointer has moved `a + b` steps and the fast one `2(a + b)`.
2. The difference, `a + b`, must be a whole number of laps, so it is a multiple of `c`.
3. The slow pointer is `b` steps past the start of the cycle. After `a` more steps it will be `a + b` past, which is a whole number of laps. That puts it exactly at the start.
4. A pointer from the head also reaches the start after `a` steps. So they meet there.

**Cost:** O(n) time, O(1) space.

## Fixed gap: nth node from the end

**Question:** remove the nth node from the end in one pass.

Move one pointer `n` steps ahead. Then move both together. When the first one reaches the last node, the other is just **before** the node to remove.

```csharp
public static ListNode? RemoveNthFromEnd(ListNode? head, int n)
{
    var dummy = new ListNode(0, head);
    ListNode ahead = dummy, behind = dummy;

    for (int i = 0; i < n; i++) ahead = ahead.Next!;

    while (ahead.Next != null)
    {
        ahead = ahead.Next;
        behind = behind.Next!;
    }

    behind.Next = behind.Next!.Next;
    return dummy.Next;
}
```

Starting both at the dummy node handles removing the head without a special case. The code assumes that `n` is between 1 and the length of the list.

**Cost:** O(n) time, O(1) space.

## Where two lists join

**Question:** two lists may share the same final nodes. Return the first shared node.

The lists can have different lengths. Let each pointer walk its own list and then the other one. Both then travel the same total distance, so they reach the shared node together.

```csharp
public static ListNode? Intersection(ListNode? headA, ListNode? headB)
{
    ListNode? a = headA, b = headB;

    while (a != b)
    {
        a = a == null ? headB : a.Next;
        b = b == null ? headA : b.Next;
    }

    return a;
}
```

If the lists never join, both pointers become null at the same time and the loop ends.

**Cost:** O(n + m) time, O(1) space.

## The same idea without a list

Any rule that turns one value into exactly one next value behaves like a linked list. Two well-known examples:

- **Happy Number:** replace a number with the sum of the squares of its digits. If it never reaches 1, it enters a cycle.
- **Find the Duplicate Number:** treat each value as a pointer to an index. The duplicate is the start of the cycle.

## Common mistakes

- **Checking only `fast != null`.** You also need `fast.Next != null` before moving two steps.
- **Comparing before moving.** Both pointers start at the head, so the first check would always report a cycle.
- **Using the wrong middle** when splitting. For two nodes, starting `fast` at `head` returns the second node, so cutting after it leaves the list unsplit.
- **Stopping on the node to remove** instead of the one before it.

## What to say in an interview

1. "A set of visited nodes is the simple version, with O(n) space."
2. "Two speeds remove the need for that memory."
3. Explain why the pointers must meet, without being asked.
4. Test an empty list, one node, a node that points to itself, and odd and even lengths.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Middle of the Linked List | Easy | Two speeds |
| Linked List Cycle | Easy | Detecting a cycle |
| Intersection of Two Linked Lists | Easy | Equal distances |
| Happy Number | Easy | A cycle without a list |
| Linked List Cycle II | Medium | The proof |
| Remove Nth Node From End of List | Medium | Fixed gap |
| Find the Duplicate Number | Medium | Array as a linked list |

Previous: [Fundamentals and Reversal](./fundamentals-and-reversal.md) · Next: [Merging, Reordering and Copying](./merging-and-reordering.md)
