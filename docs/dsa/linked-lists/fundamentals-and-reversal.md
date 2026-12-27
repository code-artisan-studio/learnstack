---
title: Linked List Fundamentals and Reversal
sidebar_position: 2
---

A linked list stores each value in its own node, and each node points to the next one. The algorithms are usually simple. The challenge is changing pointers in the right order without losing part of the list.

## How linked lists work

All the linked list lessons use this node:

```csharp
public class ListNode(int val = 0, ListNode? next = null)
{
    public int Val = val;
    public ListNode? Next = next;
}
```

A **doubly linked list** also keeps a pointer to the previous node. That uses more memory, but it lets you remove a node without searching for the one before it.

| Operation | Array | Linked list |
|---|---|---|
| Read the item at position i | O(1) | O(n) |
| Insert or delete at the front | O(n) | O(1) |
| Insert or delete at a known node | O(n) | O(1), if you also have the node before it |
| Search | O(n) | O(n) |

In practice, arrays are often faster even when the table suggests otherwise. Their items sit together in memory, while nodes can be scattered. Linked lists are the right choice when you hold a direct reference to a node and need to move or remove it, as in an [LRU cache](./cache-design.md).

## Three habits that prevent bugs

1. **Save before you overwrite.** Before changing `node.Next`, store the old value if you still need it.
2. **Use a dummy head** when the first node might change.
3. **Draw three nodes** and trace the pointers before you write code.

## Dummy head: Remove Linked List Elements

**Question:** remove every node with a given value.

Removing a node means changing the node before it. The first node has none, which normally needs special handling. A temporary node in front of the list solves that.

```csharp
public static ListNode? RemoveValue(ListNode? head, int value)
{
    var dummy = new ListNode(0, head);
    ListNode previous = dummy;

    while (previous.Next != null)
    {
        if (previous.Next.Val == value) previous.Next = previous.Next.Next;
        else previous = previous.Next;
    }

    return dummy.Next;
}
```

Move forward only when nothing was removed. Otherwise two matching nodes in a row would leave the second one behind.

**Cost:** O(n) time, O(1) space.

## Reversing a list

**Question:** reverse a singly linked list.

At each node, point it back at the previous one. Save the next node first, because that pointer is about to be overwritten.

```csharp
public static ListNode? Reverse(ListNode? head)
{
    ListNode? previous = null;
    ListNode? current = head;

    while (current != null)
    {
        ListNode? next = current.Next; // save
        current.Next = previous;       // reverse
        previous = current;            // move both forward
        current = next;
    }

    return previous;
}
```

Trace for `1 → 2 → 3`:

| Step | Reversed so far | Still to do |
|---|---|---|
| Start | empty | `1 → 2 → 3` |
| 1 | `1` | `2 → 3` |
| 2 | `2 → 1` | `3` |
| 3 | `3 → 2 → 1` | empty |

Return `previous`, not `current`. When the loop ends, `current` is null.

**Cost:** O(n) time, O(1) space.

### The recursive version

Interviewers may ask for this as a follow-up:

```csharp
public static ListNode? ReverseRecursive(ListNode? head)
{
    if (head?.Next == null) return head;

    ListNode? newHead = ReverseRecursive(head.Next);
    head.Next.Next = head; // the next node now points back here
    head.Next = null;      // avoids a cycle at the end

    return newHead;
}
```

It uses O(n) space for the call stack, and a very long list can cause a stack overflow. Say that you prefer the loop for real code.

## Reversing part of a list

**Question:** reverse the nodes from position `left` to position `right`, counting from 1.

Walk to the node just before the range. Then repeatedly take the node after the range's first node and move it to the front of the range.

```csharp
public static ListNode? ReverseBetween(ListNode? head, int left, int right)
{
    var dummy = new ListNode(0, head);
    ListNode before = dummy;
    for (int i = 1; i < left; i++) before = before.Next!;

    ListNode first = before.Next!;
    for (int i = left; i < right; i++)
    {
        ListNode moving = first.Next!;
        first.Next = moving.Next;
        moving.Next = before.Next;
        before.Next = moving;
    }

    return dummy.Next;
}
```

For `1 → 2 → 3 → 4 → 5` with positions 2 to 4:

| Step | List |
|---|---|
| Start | `1 → 2 → 3 → 4 → 5` |
| Move 3 | `1 → 3 → 2 → 4 → 5` |
| Move 4 | `1 → 4 → 3 → 2 → 5` |

**Cost:** O(n) time, O(1) space. The code assumes the positions are valid.

## Reversing in groups of k

**Question:** reverse every `k` nodes. Leave the last group alone if it has fewer than `k`.

Check that a full group exists before changing anything. Then use the same "move to the front" step.

```csharp
public static ListNode? ReverseKGroup(ListNode? head, int k)
{
    var dummy = new ListNode(0, head);
    ListNode before = dummy;

    while (true)
    {
        ListNode? end = before;
        for (int i = 0; i < k && end != null; i++) end = end.Next;
        if (end == null) return dummy.Next; // not a full group

        ListNode first = before.Next!;
        for (int i = 1; i < k; i++)
        {
            ListNode moving = first.Next!;
            first.Next = moving.Next;
            moving.Next = before.Next;
            before.Next = moving;
        }

        before = first; // first is now the last node in its group
    }
}
```

**Cost:** O(n) time, because each node is checked once and moved at most once. O(1) space.

## Common mistakes

- **Losing the rest of the list** by overwriting `Next` before saving it.
- **Creating a cycle** by forgetting to set the old first node's `Next` to null.
- **Returning the old head** after the first node has changed. Return `dummy.Next`.
- **Checking `node.Next.Next` too early.** Make sure `node.Next` is not null first.

## What to say in an interview

1. "Is it singly or doubly linked? May I change the nodes, or only the values?"
2. "The head may change, so I will use a dummy node."
3. Name each pointer by its job, such as `previous` and `next`, and trace a short example.
4. Test an empty list, one node, two nodes, and a change at the head and the tail.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Reverse Linked List | Easy | The core pattern, both ways |
| Remove Linked List Elements | Easy | Dummy head |
| Design Linked List | Medium | Every basic operation |
| Reverse Linked List II | Medium | Part of a list |
| Swap Nodes in Pairs | Medium | Groups of two |
| Reverse Nodes in k-Group | Hard | Joining groups correctly |

Next: [Fast and Slow Pointers](./fast-and-slow-pointers.md)
