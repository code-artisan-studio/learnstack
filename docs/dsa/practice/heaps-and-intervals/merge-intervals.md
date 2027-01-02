---
title: Merge Intervals
sidebar_label: Merge Intervals (56)
sidebar_position: 1
---

**Problem:** you get a list of `[start, end]` intervals. Merge every group that overlaps and return the smaller list of intervals that do not overlap. Intervals that only touch, such as `[1,4]` and `[4,5]`, count as overlapping.

[LeetCode 56](https://leetcode.com/problems/merge-intervals/), Medium. The pattern is covered in [Intervals and heaps](../../greedy/intervals-and-heaps.md).

```text
[[1,3],[2,6],[8,10],[15,18]]  ->  [[1,6],[8,10],[15,18]]
[[1,4],[4,5]]                 ->  [[1,5]]
[[4,7],[1,4]]                 ->  [[1,7]]     (input is not sorted)
```

## Ask first

- Can the input be unsorted? (Yes. This is the main point of the question.)
- Do touching intervals merge, like `[1,4]` and `[4,5]`?
- Can the list be empty?
- May I change the input, or should I leave it as it is?

## Brute force

Look for any two intervals that overlap, merge them into one, and start again. Repeat until no pair overlaps.

- **Time:** checking every pair is O(n²) for one pass, and you may need up to n passes.
- **Space:** O(n).

It works, but it repeats a lot of the same comparisons.

## Key insight

**Sort by start.** After sorting, intervals that overlap sit next to each other. You no longer compare every pair. One sweep from left to right is enough, while holding a single interval called `current`.

## Walkthrough

For each next interval:

1. If `next.start <= current.end`, they overlap. Set `current.end = max(current.end, next.end)`.
2. Otherwise, `current` is finished. Save it, and make `next` the new `current`.
3. After the loop, save the last `current`.

Trace on `[[8,10],[1,3],[2,6],[12,15],[4,5]]`. Sorted by start, it is `[[1,3],[2,6],[4,5],[8,10],[12,15]]`.

| next | overlap? | current after | result after |
|---|---|---|---|
| start | | `[1,3]` | `[]` |
| `[2,6]` | `2 <= 3`, yes | `[1,6]` | `[]` |
| `[4,5]` | `4 <= 6`, yes (end stays 6) | `[1,6]` | `[]` |
| `[8,10]` | `8 <= 6`, no | `[8,10]` | `[[1,6]]` |
| `[12,15]` | `12 <= 10`, no | `[12,15]` | `[[1,6],[8,10]]` |
| after the loop | | | `[[1,6],[8,10],[12,15]]` |

An interval goes into the result only when the **next** one does not overlap it. Until then it stays in `current`.

## Solution

```csharp
public static int[][] Merge(int[][] intervals)
{
    if (intervals.Length <= 1)
        return intervals.Select(i => new[] { i[0], i[1] }).ToArray();

    // Sort a copy so the caller's array keeps its order.
    var sorted = intervals.OrderBy(i => i[0]).ToArray();
    var result = new List<int[]>();

    // Copy the values so stretching current never changes the caller's interval.
    var current = new[] { sorted[0][0], sorted[0][1] };

    for (int i = 1; i < sorted.Length; i++)
    {
        if (sorted[i][0] <= current[1])
        {
            current[1] = Math.Max(current[1], sorted[i][1]);
        }
        else
        {
            result.Add(current);
            current = new[] { sorted[i][0], sorted[i][1] };
        }
    }

    result.Add(current); // the last one is never added inside the loop
    return result.ToArray();
}
```

The full file, with tests, is [MergeIntervals.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/MergeIntervals.cs).

## Complexity

- **Time: O(n log n).** The sort dominates. The sweep is O(n).
- **Space: O(n)** for the result and the sorted copy. If you may sort the input in place, the extra space is only the result.

## Edge cases

| Case | Expected |
|---|---|
| Empty list | Empty list |
| One interval | The same interval |
| Touching: `[1,4]`, `[4,5]` | `[1,5]` |
| Unsorted: `[4,7]`, `[1,4]` | `[1,7]` |
| Contained: `[1,10]`, `[2,3]` | `[1,10]` |
| All overlap, or none overlap | One interval, or the same list |

## Say it aloud

> "This is a merge intervals problem. Before I code, a few questions. Can the input be unsorted? Do touching intervals like `[1,4]` and `[4,5]` merge? May I leave the input unchanged?
>
> My first idea is brute force: find two overlapping intervals, merge them, and repeat until none overlap. That compares many pairs more than once, so it is quadratic or worse.
>
> The better idea is to sort by start time. Then overlapping intervals are next to each other, and I only need one pass. I keep one current interval. If the next interval starts at or before the current end, they overlap, so I extend the end to the larger of the two ends. Otherwise I save the current interval and start a new one. After the loop, I save the last one.
>
> Time is O(n log n) for the sort, and space is O(n) for the result. Let me test it with `[[1,4],[4,5]]`, with `[[1,10],[2,3]]` where the second interval sits inside the first, and with a single interval."

## Common mistakes

- **Not sorting**, or sorting by the end instead of the start.
- **Using the next end as the new end.** It fails on `[1,10]`, `[2,3]`. Use `max`.
- **Using `<` instead of `<=`.** Touching intervals then stay separate.
- **Forgetting the last `current`** after the loop.
- **Saving the new interval too early.** It belongs in `current` until the next one shows it is finished.
- **Changing the caller's intervals.** Copy the values into `current`.

## Follow-ups

- **Insert Interval (57):** the list is already sorted, so you can do it in one pass with no sort: add the intervals before, merge the overlapping ones, then add the rest.
- **Meeting Rooms (252):** can one person attend all meetings? Sort, then check neighbours for overlap.
- **Meeting Rooms II (253):** how many rooms are needed? Use a min-heap of end times.
- **Non-overlapping Intervals (435):** the fewest to remove. Greedy: sort by end.
