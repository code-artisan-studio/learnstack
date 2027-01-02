---
title: Merge k Sorted Lists
sidebar_label: Merge k Sorted Lists (23)
sidebar_position: 4
---

**Problem:** you get an array of `k` linked lists. Each list is sorted in ascending order. Merge them into one sorted linked list and return its head.

[LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/), Hard. The patterns are covered in [Heaps and priority queues](../../trees/heaps.md) and [Merging and reordering](../../linked-lists/merging-and-reordering.md).

```text
[[1,4,5],[1,3,4],[2,6]]  ->  [1,1,2,3,4,4,5,6]
[]                       ->  []
[[]]                     ->  []
```

LeetCode's `ListNode` has a `val` and a `next`:

```csharp
public class ListNode
{
    public int val;
    public ListNode? next;
    public ListNode(int val = 0, ListNode? next = null) { this.val = val; this.next = next; }
}
```

## Ask first

- Can a list in the array be empty or `null`? Can the whole array be empty?
- May I reuse the existing nodes, or must I create new ones?
- Are there duplicate values across lists? (Yes, and the order between equal values does not matter.)
- How big can `k` and the total number of nodes be?

## Brute force

Put every value into an array, sort it, and build a new list.

- **Time:** O(N log N), where `N` is the total number of nodes.
- **Space:** O(N).

It ignores the fact that each list is already sorted.

A second simple idea is to merge the lists one after another into a growing result. That is O(k × N) in the worst case, because the result is walked again for every list.

## Key insight

At any moment, the next node in the output is the **smallest of the current front nodes** of all the lists. That is a group of at most `k` candidates. A **min-heap** gives the smallest of a group quickly.

- Put the head of each list in a min-heap, keyed by value.
- Remove the smallest and attach it to the output.
- Put that node's `next` in the heap, because it is the new front of that list.

The heap holds one candidate per list, so it never grows past `k`.

## Walkthrough

Trace on `[[1,4,5],[1,3,4],[2,6]]`. I label the lists a, b and c:

| step | removed | pushed | heap after | output |
|---|---|---|---|---|
| start | | 1a, 1b, 2c | 1a, 1b, 2c | |
| 1 | 1a | 4a | 1b, 2c, 4a | 1 |
| 2 | 1b | 3b | 2c, 3b, 4a | 1,1 |
| 3 | 2c | 6c | 3b, 4a, 6c | 1,1,2 |
| 4 | 3b | 4b | 4a, 4b, 6c | 1,1,2,3 |
| 5 | 4a | 5a | 4b, 5a, 6c | 1,1,2,3,4 |
| 6 | 4b | none | 5a, 6c | 1,1,2,3,4,4 |
| 7 | 5a | none | 6c | 1,1,2,3,4,4,5 |
| 8 | 6c | none | empty | 1,1,2,3,4,4,5,6 |

Each removal takes the **smallest value in the heap**, not the item that was added first.

## Solution

```csharp
public static ListNode? MergeKLists(ListNode?[] lists)
{
    var heap = new PriorityQueue<ListNode, int>(); // min-heap keyed by node value

    foreach (var head in lists)
    {
        if (head != null)
            heap.Enqueue(head, head.val);
    }

    var dummy = new ListNode(); // placeholder, so attaching the first node needs no special case
    var tail = dummy;

    while (heap.Count > 0)
    {
        var node = heap.Dequeue();
        tail.next = node;
        tail = node;

        if (node.next != null)
            heap.Enqueue(node.next, node.next.val);
    }

    return dummy.next;
}
```

The nodes are relinked, not copied. The full file, with tests, is [MergeKSortedLists.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/LinkedLists/MergeKSortedLists.cs).

## Complexity

- **Time: O(N log k).** Each of the `N` nodes is added to and removed from a heap of at most `k` items.
- **Space: O(k)** for the heap.

| Approach | Time | Space |
|---|---|---|
| Collect, sort, rebuild | O(N log N) | O(N) |
| Merge one list at a time | O(k × N) | O(1) |
| Min-heap | O(N log k) | O(k) |
| Merge in pairs (divide and conquer) | O(N log k) | O(1) extra |

Merging in pairs halves the number of lists in each round, using the two-list merge from [Merging and reordering](../../linked-lists/merging-and-reordering.md).

## Edge cases

| Case | Expected |
|---|---|
| No lists: `[]` | `null` |
| Only empty lists: `[[]]` | `null` |
| Some `null` entries mixed in | Skip them |
| A single list | That list |
| Lists of very different lengths | Works, shorter lists simply run out |
| Duplicates and negatives | Works |

## Say it aloud

> "I have `k` sorted lists and I want one sorted list. Can some lists be empty, and may I reuse the nodes? I'll assume yes to both.
>
> The brute force is to collect all values, sort them, and rebuild a list. That is O(N log N) and it ignores that the lists are already sorted. Merging lists one by one is O(k times N).
>
> The better idea: the next output node is always the smallest of the current front nodes, and there are at most `k` of those. A min-heap gives me the smallest quickly. I put each non-empty head in the heap. Then I repeatedly remove the smallest node, attach it to the output, and add that node's `next` to the heap. I use a dummy head so the first attach needs no special case.
>
> The heap never holds more than `k` nodes, so time is O(N log k) and space is O(k). Another option is to merge lists in pairs, which is also O(N log k) with constant extra space. I'll test with no lists, with empty lists mixed in, and with one list."

## Common mistakes

- **Using a max-heap.** The output is ascending, so you need the smallest first.
- **Removing the first item added** instead of the smallest value.
- **Adding `null` heads** to the heap, which throws when you read `val`.
- **Forgetting to push `node.next`**, so each list contributes only its first node.
- **No dummy head**, which makes the first attach a special case.
- **Adding the whole list** to the heap each time, instead of one candidate per list.

## Follow-ups

- **Merge Two Sorted Lists (21):** the building block. Two pointers, take the smaller.
- **Sort List (148):** merge sort on a linked list, using the two-list merge.
- **Kth Smallest Element in a Sorted Matrix (378):** the same heap, with the rows as the sorted lists.
- **Very large inputs that do not fit in memory:** external merge, the same heap idea with files as the lists.
