---
title: Sorting Patterns
sidebar_position: 3
---

Sorting is often the first step, not the answer. Once items are in order, related ones are next to each other and a single pass can finish the job.

## When to sort first

Look for these signs in the question:

- Intervals, meetings or anything with a start and an end.
- "Closest", "kth largest" or "smallest difference".
- Pairs or triplets, when original positions do not matter.

Sorting costs O(n log n). If an O(n) solution exists with a [hash map](../hashing/lookup-patterns.md), mention both.

## Merge Intervals

**Question:** combine all intervals that overlap.

Sort by start. Each interval can then only overlap the last one in the result.

```csharp
public static int[][] MergeIntervals(int[][] intervals)
{
    var merged = new List<int[]>();

    foreach (int[] interval in intervals.OrderBy(i => i[0]))
    {
        if (merged.Count > 0 && interval[0] <= merged[^1][1])
            merged[^1][1] = Math.Max(merged[^1][1], interval[1]);
        else
            merged.Add([interval[0], interval[1]]);
    }

    return merged.ToArray();
}
```

**The `Math.Max` matters.** In `[1, 10]` and `[2, 3]`, the second interval ends first. Copying its end would shrink the result.

Ask whether `[1, 2]` and `[2, 3]` overlap. This code says yes.

**Cost:** O(n log n) time, O(n) space.

## Meeting rooms

**Question:** what is the smallest number of rooms needed for all meetings?

This equals the largest number of meetings happening at once. Sort the starts and ends separately, then walk through time.

```csharp
public static int MinMeetingRooms(int[][] meetings)
{
    int[] starts = meetings.Select(m => m[0]).Order().ToArray();
    int[] ends = meetings.Select(m => m[1]).Order().ToArray();
    int inUse = 0, most = 0, nextEnd = 0;

    foreach (int start in starts)
    {
        while (ends[nextEnd] <= start) // these meetings have finished
        {
            nextEnd++;
            inUse--;
        }

        inUse++;
        most = Math.Max(most, inUse);
    }

    return most;
}
```

**Why can we separate starts from ends?** We need only how many meetings are running, not which ones.

A min-heap of end times also works, and it can tell you **which** room each meeting gets.

**Cost:** O(n log n) time, O(n) space.

## Custom comparisons

A comparison function returns a negative number, zero or a positive number. To sort by several fields, compare the next field only when the first is equal:

```csharp
public record Employee(string Name, int Level, DateOnly Joined);

public static List<Employee> Rank(IEnumerable<Employee> people) =>
    people.OrderByDescending(p => p.Level)
          .ThenBy(p => p.Joined)
          .ToList();
```

### Worked problem: Largest Number

**Question:** arrange the numbers to form the largest possible value. `[3, 30, 34]` becomes `34330`.

Normal order fails, because 30 is larger than 3 but `330` is larger than `303`. Compare the two ways of joining each pair.

```csharp
public static string LargestNumber(int[] nums)
{
    string[] parts = nums.Select(n => n.ToString()).ToArray();
    Array.Sort(parts, (a, b) => string.CompareOrdinal(b + a, a + b));

    return parts[0] == "0" ? "0" : string.Concat(parts);
}
```

The check for `"0"` handles input such as `[0, 0]`, which would otherwise give `00`.

### Two rules for safe comparisons

- **Never write `return a - b`.** It overflows for large values and gives the wrong order. Use `a.CompareTo(b)`.
- **Be consistent.** If a comes before b, and b before c, then a must come before c. Breaking this rule can give wrong results or an exception.

## Quickselect: kth largest

**Question:** find the kth largest item without fully sorting.

Quickselect partitions like quicksort, but continues only into the side that holds the answer.

```csharp
public static int KthLargest(int[] nums, int k)
{
    int target = nums.Length - k; // its position in sorted order
    int start = 0, end = nums.Length - 1;

    while (true)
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
                larger--;
            }
            else current++;
        }

        if (target < smaller) end = smaller - 1;
        else if (target > larger) start = larger + 1;
        else return nums[target];
    }
}
```

**Why O(n) on average?** Each round handles a smaller piece: roughly n, then n/2, then n/4. These add up to about 2n.

| Method | Time | Space | Choose it when |
|---|---|---|---|
| Sort | O(n log n) | Depends on the sort | Simplicity matters most |
| [Heap](../trees/heaps.md) of size k | O(n log k) | O(k) | Data is a stream, or must not change |
| Quickselect | O(n) average, O(n²) worst | O(1) | All data is in memory and may be reordered |

This table is the real answer to most top-k questions. Know it well.

## Sort Colors

**Question:** sort an array that contains only 0, 1 and 2, in one pass.

This is the three-way partition with a fixed pivot of 1. It is also called the Dutch national flag problem.

```csharp
public static void SortColors(int[] nums)
{
    int zeros = 0, current = 0, twos = nums.Length - 1;

    while (current <= twos)
    {
        if (nums[current] == 0)
        {
            (nums[zeros], nums[current]) = (nums[current], nums[zeros]);
            zeros++;
            current++;
        }
        else if (nums[current] == 2)
        {
            (nums[twos], nums[current]) = (nums[current], nums[twos]);
            twos--;
        }
        else current++;
    }
}
```

**Cost:** O(n) time, O(1) space.

## Sorting without comparing

| Method | Works when | Cost |
|---|---|---|
| **Counting sort** | Keys are whole numbers in a small range r | O(n + r) |
| **Bucket sort** | Values are spread evenly | O(n) average |
| **Radix sort** | Keys have a fixed number of digits d | O(d × n) |

Counting sort is a poor choice when the range is far larger than the number of items. Sorting three values between 0 and one billion should not need a billion counters.

## Data larger than memory

**Question:** sort a 100 GB file with 4 GB of memory.

1. Read a piece that fits in memory, sort it, and write it to disk. Repeat for the whole file.
2. Open all the sorted pieces and read a small block from each.
3. Use a min-heap to repeatedly take the smallest front item and write it out.

This is **external merge sort**. Reading in large blocks matters, because disk access is the slow part. With several machines, split the data by key range, sort each range separately, and join the results in order.

If only the top k items are needed, skip the sort. One pass with a heap of size k is enough.

## What to say in an interview

1. "If I sort by start time, each interval only needs comparing with the previous one."
2. "Do equal items need to keep their order?"
3. For top k: compare sorting, a heap and quickselect, then choose.
4. Test touching intervals, one interval inside another, and equal values.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Merge Intervals | Medium | Sort by start |
| Meeting Rooms II | Medium | Counting overlap |
| Sort Colors | Medium | Three-way partition |
| Kth Largest Element in an Array | Medium | Quickselect and heap |
| Largest Number | Medium | Custom comparison |
| Insert Interval | Medium | Already sorted input |

Previous: [Sorting Algorithms](./sorting-algorithms.md) · Back to [Sorting](./index.md)
