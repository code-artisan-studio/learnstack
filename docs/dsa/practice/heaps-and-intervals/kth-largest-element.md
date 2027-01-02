---
title: Kth Largest Element in an Array
sidebar_label: Kth Largest Element (215)
sidebar_position: 2
---

**Problem:** you get an unsorted array `nums` and a number `k`. Return the kth largest value, counting duplicates. The 2nd largest of `[3,3,2]` is `3`, not `2`.

[LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/), Medium. The pattern is covered in [Heaps and priority queues](../../trees/heaps.md).

```text
[3,2,1,5,6,4], k = 2           ->  5
[3,2,3,1,2,4,5,5,6], k = 4     ->  4
```

## Ask first

- Does "kth largest" count duplicates? (Yes. It is the kth in sorted order, not the kth distinct value.)
- Is `k` always between 1 and the array length?
- May I change the input array?
- Is the data all in memory, or does it arrive as a stream?

## Brute force

Sort the array and read the value at index `n - k`.

- **Time:** O(n log n).
- **Space:** O(n) if you sort a copy, O(1) extra if you may sort in place.

This is a valid first answer. Say it, then improve it: you only need the top `k` values, and sorting orders all of them.

## Key insight

Keep a **min-heap of size `k`** that holds the `k` largest values seen so far.

- When the heap grows past `k`, remove the smallest. It cannot be in the top `k`.
- After the loop, the top of the heap is the smallest of the `k` largest values, which is the kth largest.

A max-heap would give you the biggest value first, which is the wrong end to throw away. It feels backward at first. To keep the largest items, you need to find the **weakest** one quickly.

## Walkthrough

Trace on `[3,2,1,5,6,4]` with `k = 2`:

| number | heap after adding | more than 2 items? | heap after |
|---|---|---|---|
| 3 | `[3]` | no | `[3]` |
| 2 | `[2,3]` | no | `[2,3]` |
| 1 | `[1,2,3]` | yes, remove 1 | `[2,3]` |
| 5 | `[2,3,5]` | yes, remove 2 | `[3,5]` |
| 6 | `[3,5,6]` | yes, remove 3 | `[5,6]` |
| 4 | `[4,5,6]` | yes, remove 4 | `[5,6]` |

The smallest item in the heap is `5`, which is the answer. A heap is not sorted. Only the top is guaranteed.

## Solution

```csharp
public static int FindKthLargest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>(); // .NET's PriorityQueue is a min-heap

    foreach (int n in nums)
    {
        heap.Enqueue(n, n);
        if (heap.Count > k)
            heap.Dequeue(); // drops the smallest
    }

    return heap.Peek();
}
```

The sorting version is one line of logic:

```csharp
public static int FindKthLargestBySorting(int[] nums, int k)
{
    var sorted = (int[])nums.Clone(); // keep the caller's array unchanged
    Array.Sort(sorted);
    return sorted[sorted.Length - k];
}
```

The full file, with tests, is [KthLargest.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/KthLargest.cs).

## Complexity

- **Time: O(n log k).** Each of the `n` values costs at most one add and one remove on a heap of size `k`.
- **Space: O(k)** for the heap.

| Approach | Time | Space | Notes |
|---|---|---|---|
| Sort | O(n log n) | O(1) to O(n) | Simplest |
| Min-heap of size k | O(n log k) | O(k) | Works on a stream |
| Quickselect | O(n) average, O(n²) worst | O(1) | Changes the array. See [sorting patterns](../../sorting/sorting-patterns.md) |

## Edge cases

| Case | Expected |
|---|---|
| `k = 1` | The maximum |
| `k = n` | The minimum |
| Duplicates: `[7,7,7]`, `k = 2` | `7` |
| Negative numbers | Works the same |
| One element | That element |

## Say it aloud

> "I need the kth largest value, and I want to confirm that duplicates count. So the 2nd largest of `[3,3,2]` is 3.
>
> The simple way is to sort and take the element at index `n - k`. That is O(n log n). It works, but it orders everything when I only need the top `k`.
>
> A better way is a min-heap of size `k`. I add each number, and if the heap has more than `k` items, I remove the smallest, because it cannot be one of the top `k`. At the end, the top of the heap is the smallest of the `k` largest, which is the answer. I use a min-heap and not a max-heap because I need to throw away the weakest item quickly.
>
> Time is O(n log k) and space is O(k). If the interviewer wants better, quickselect is O(n) on average, but it changes the array and has an O(n²) worst case. Let me test with `k = 1`, `k = n` and an array of duplicates."

## Common mistakes

- **Using a max-heap** of size `k`. It gives the wrong end of the top `k`.
- **Off by one with sorting:** the index is `n - k` in ascending order, not `k`.
- **Treating the heap as sorted.** Only `Peek` is guaranteed.
- **Counting distinct values** instead of positions.
- **Modifying the caller's array** when sorting, without saying so.

## Follow-ups

- **Kth Largest Element in a Stream (703):** the same heap, kept between calls.
- **K Closest Points to Origin (973):** the opposite heap, a max-heap of size `k`, because you keep the smallest distances.
- **Top K Frequent Elements (347):** count first, then use a heap on the counts.
- **What if the data does not fit in memory?** The heap approach works on a stream, and it needs only O(k) space.
