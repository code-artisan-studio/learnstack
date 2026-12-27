---
title: Sorting Algorithms
sidebar_position: 2
---

You will usually call the built-in sort in an interview. You still need to know how the main algorithms work, because "what does that sort cost, and why?" is a common follow-up.

## Comparison

| Algorithm | Average | Worst | Extra space | Stable |
|---|---|---|---|---|
| Insertion sort | O(n²) | O(n²) | O(1) | Yes |
| Merge sort | O(n log n) | O(n log n) | O(n) | Yes |
| Quicksort | O(n log n) | O(n²) | O(log n) | No |
| Heapsort | O(n log n) | O(n log n) | O(1) | No |

A sort is **stable** when equal items keep their original order. This matters when you sort by one field and want to keep an earlier order by another.

No sort that only compares items can beat O(n log n) in the worst case. Going faster requires extra knowledge about the keys, such as a small range.

## Insertion sort

Take each item and slide it left until it is in place, as you might sort playing cards.

```csharp
public static void InsertionSort(int[] nums)
{
    for (int i = 1; i < nums.Length; i++)
    {
        int current = nums[i];
        int j = i - 1;

        while (j >= 0 && nums[j] > current)
        {
            nums[j + 1] = nums[j];
            j--;
        }

        nums[j + 1] = current;
    }
}
```

It is O(n) when the data is almost sorted, and very fast on small arrays. That is why many library sorts switch to it for small pieces.

## Merge sort

Split the array in half, sort each half, then merge the two sorted halves.

```csharp
public static void MergeSort(int[] nums) =>
    MergeSort(nums, new int[nums.Length], 0, nums.Length);

// Sorts from start up to, but not including, end.
private static void MergeSort(int[] nums, int[] buffer, int start, int end)
{
    if (end - start < 2) return;

    int middle = start + (end - start) / 2;
    MergeSort(nums, buffer, start, middle);
    MergeSort(nums, buffer, middle, end);

    int left = start, right = middle;
    for (int write = start; write < end; write++)
    {
        bool takeLeft = right == end || (left < middle && nums[left] <= nums[right]);
        buffer[write] = takeLeft ? nums[left++] : nums[right++];
    }

    Array.Copy(buffer, start, nums, start, end - start);
}
```

**Why O(n log n):** halving the array gives about log n levels, and each level merges n items.

**Why `<=`:** taking the left item when values are equal is what makes it stable.

**Choose it when** you need stability, a guaranteed cost, a [linked list](../linked-lists/merging-and-reordering.md) sort, or data too large for memory.

## Quicksort

Pick a pivot, move smaller items before it and larger items after it, then repeat on each side.

This version splits into three parts: smaller, equal and larger. The equal part is finished straight away.

```csharp
public static void QuickSort(int[] nums) => QuickSort(nums, 0, nums.Length - 1);

private static void QuickSort(int[] nums, int start, int end)
{
    if (start >= end) return;

    var (first, last) = Partition(nums, start, end);
    QuickSort(nums, start, first - 1);
    QuickSort(nums, last + 1, end);
}

// Returns the first and last positions of the values equal to the pivot.
private static (int First, int Last) Partition(int[] nums, int start, int end)
{
    int pivot = nums[Random.Shared.Next(start, end + 1)];
    int smaller = start, current = start, larger = end;

    while (current <= larger)
    {
        if (nums[current] < pivot)
        {
            (nums[smaller], nums[current]) = (nums[current], nums[smaller]);
            smaller++;
            current++;
        }
        else if (nums[current] > pivot)
        {
            (nums[larger], nums[current]) = (nums[current], nums[larger]);
            larger--; // the swapped-in value has not been checked yet
        }
        else
        {
            current++;
        }
    }

    return (smaller, larger);
}
```

**What causes the O(n²) worst case?** Pivots that split badly every time. Always choosing the first item does this on sorted data. A random pivot makes it very unlikely.

**Why three parts?** With many equal values, a simple two-way split can also become O(n²).

**Why is it often faster than merge sort?** It works inside the array and reads memory in order, which suits the processor cache.

## Heapsort

Arrange the array as a max-heap, so the largest item is first. Swap it to the end, shrink the heap by one and repair it. Repeat.

```csharp
public static void HeapSort(int[] nums)
{
    for (int i = nums.Length / 2 - 1; i >= 0; i--)
        SiftDown(nums, i, nums.Length);

    for (int end = nums.Length - 1; end > 0; end--)
    {
        (nums[0], nums[end]) = (nums[end], nums[0]);
        SiftDown(nums, 0, end);
    }
}

private static void SiftDown(int[] nums, int i, int size)
{
    while (2 * i + 1 < size)
    {
        int child = 2 * i + 1;
        if (child + 1 < size && nums[child + 1] > nums[child]) child++;
        if (nums[i] >= nums[child]) return;

        (nums[i], nums[child]) = (nums[child], nums[i]);
        i = child;
    }
}
```

It guarantees O(n log n) with no extra array, but it jumps around in memory, so it is usually slower than quicksort. See [Heaps](../trees/heaps.md) for how the structure works.

## What libraries use

| Language | Default sort | Stable |
|---|---|---|
| C# `Array.Sort`, `List.Sort` | Introsort | No |
| C# LINQ `OrderBy` | Its own quicksort-based sort | Yes |
| Java, for objects | Timsort | Yes |
| Java, for primitives | Quicksort variant | Does not matter, since equal values are identical |
| Python | Timsort family | Yes |

**Introsort** starts as quicksort, uses insertion sort for small pieces, and switches to heapsort if the splits go badly. That gives quicksort's speed with an O(n log n) guarantee.

In C#, the difference between `List.Sort` and `OrderBy` is a good detail to know. Use `OrderBy` when equal items must keep their order.

## Common mistakes

- **Always choosing the first item as the pivot.**
- **Moving `current` forward after swapping with the larger side.** That value has not been checked yet.
- **Forgetting merge sort's O(n) buffer** when stating its space cost.
- **Assuming the built-in sort is stable.** Check for your language.

## What to say in an interview

1. "I will use the built-in sort, which is O(n log n)."
2. If asked to write one, choose merge sort for its guarantee, or quicksort for in-place sorting, and say why.
3. Mention stability if the items have more than one field.
4. Test an empty array, one item, already sorted, reversed, and all equal.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Sort an Array | Medium | Write merge sort and quicksort |
| Sort List | Medium | Merge sort without a buffer |
| Count of Smaller Numbers After Self | Hard | Counting during a merge |

Next: [Sorting Patterns](./sorting-patterns.md)
