---
title: Greedy with Intervals and Heaps
sidebar_position: 3
---

Many greedy questions follow one of two patterns: sort intervals and take the best fit, or use a heap to pick the best option again and again.

## Intervals: what should you sort by?

This is the main decision in every interval question:

| Goal | Sort by | Example |
|---|---|---|
| Merge overlapping intervals | Start | [Merge Intervals](../sorting/sorting-patterns.md) |
| Keep as many separate intervals as possible | **End** | Non-overlapping Intervals |
| Count how many run at once | Starts and ends separately | [Meeting Rooms II](../sorting/sorting-patterns.md) |

Always ask whether intervals that only touch, such as `[1, 2]` and `[2, 3]`, count as overlapping.

## Non-overlapping Intervals

**Question:** what is the smallest number of intervals to remove so that none overlap? Touching is allowed.

Removing the fewest is the same as **keeping the most**. Sort by end and keep each interval that starts after the last kept one has finished.

```csharp
public static int MinRemovals(int[][] intervals)
{
    int kept = 0;
    long lastEnd = long.MinValue;

    foreach (int[] interval in intervals.OrderBy(i => i[1]))
    {
        if (interval[0] < lastEnd) continue; // overlaps, so remove it

        kept++;
        lastEnd = interval[1];
    }

    return intervals.Length - kept;
}
```

**Why sort by end?** The interval that finishes first leaves the most room for the rest. If a best answer starts with a different one, you can swap in the earliest to finish, and nothing after it is affected.

**Why not by start?** With `[1, 100]`, `[2, 3]` and `[4, 5]`, taking the earliest start keeps one interval. Sorting by end keeps two.

**Why not the shortest first?** With `[1, 5]`, `[4, 7]` and `[6, 10]`, the shortest one blocks both of the others.

**Cost:** O(n log n) time, O(n) space for the sorted copy.

### The same idea: bursting balloons

**Question:** each balloon covers a range. An arrow shot at one position bursts every balloon that covers it. Find the fewest arrows.

Sort by end and shoot at the end of the first balloon. Skip everything that the arrow hits. Here touching **does** count, so only the comparison changes.

```csharp
public static int MinArrows(int[][] balloons)
{
    int arrows = 0;
    long lastShot = long.MinValue;

    foreach (int[] balloon in balloons.OrderBy(b => b[1]))
    {
        if (balloon[0] <= lastShot) continue; // already burst

        arrows++;
        lastShot = balloon[1];
    }

    return arrows;
}
```

## Insert Interval

**Question:** the intervals are sorted and do not overlap. Insert a new one, merging where needed.

The input is already sorted, so do not sort again. Work through three groups: before, overlapping and after.

```csharp
public static int[][] InsertInterval(int[][] intervals, int[] added)
{
    var result = new List<int[]>();
    int i = 0, start = added[0], end = added[1];

    while (i < intervals.Length && intervals[i][1] < start) // entirely before
        result.Add(intervals[i++]);

    while (i < intervals.Length && intervals[i][0] <= end) // overlapping
    {
        start = Math.Min(start, intervals[i][0]);
        end = Math.Max(end, intervals[i][1]);
        i++;
    }
    result.Add([start, end]);

    while (i < intervals.Length) // entirely after
        result.Add(intervals[i++]);

    return result.ToArray();
}
```

**Cost:** O(n) time, O(n) space for the result.

**Follow-up: many inserts?** Keep the intervals in a sorted structure, so that finding the position takes O(log n).

## Heaps: always take the best option

When the best choice changes after each step, use a [heap](../trees/heaps.md).

### Reorganize String

**Question:** rearrange the letters so that no two neighbors are the same. Return an empty string if it is impossible.

Always place the letter with the most copies left, except the one you just used. Hold that one back for one turn.

```csharp
public static string Reorganize(string s)
{
    var mostLeft = new PriorityQueue<char, int>(Comparer<int>.Create((a, b) => b.CompareTo(a)));
    foreach (var group in s.GroupBy(c => c))
        mostLeft.Enqueue(group.Key, group.Count());

    var result = new StringBuilder();
    (char Letter, int Count) held = (' ', 0);

    while (mostLeft.TryDequeue(out char letter, out int count))
    {
        result.Append(letter);
        if (held.Count > 0) mostLeft.Enqueue(held.Letter, held.Count);
        held = (letter, count - 1);
    }

    return result.Length == s.Length ? result.ToString() : "";
}
```

**When is it impossible?** When one letter appears more than `(n + 1) / 2` times, rounded down. There are then not enough other letters to separate its copies. Checking this first is a good way to show that you understand the problem.

**Cost:** O(n log m) time, where m is the number of different letters.

[Task Scheduler](../trees/heaps.md) uses the same idea with a longer wait.

### Combining the cheapest

**Question:** joining two sticks costs the sum of their lengths. Find the lowest total cost to join them all.

```csharp
public static int JoinSticks(int[] sticks)
{
    var shortest = new PriorityQueue<int, int>(sticks.Select(s => (s, s)));
    int total = 0;

    while (shortest.Count > 1)
    {
        int joined = shortest.Dequeue() + shortest.Dequeue();
        total += joined;
        shortest.Enqueue(joined, joined);
    }

    return total;
}
```

**Why it is safe:** a stick joined early is paid for again in every later step, so the shortest ones should go first.

This is **Huffman coding**, which file compression uses to give common symbols shorter codes.

## Removing digits

**Question:** remove `k` digits from a number to make the smallest possible result.

A digit further left matters more. If a digit is larger than the one after it, removing it makes the number smaller. A [monotonic stack](../stacks-queues/monotonic-stack.md) does this in one pass.

```csharp
public static string RemoveDigits(string num, int k)
{
    var kept = new StringBuilder();

    foreach (char digit in num)
    {
        while (k > 0 && kept.Length > 0 && kept[^1] > digit)
        {
            kept.Length--;
            k--;
        }
        kept.Append(digit);
    }

    kept.Length -= k; // still digits to remove, so take them from the end
    string result = kept.ToString().TrimStart('0');
    return result == "" ? "0" : result;
}
```

Test the three edge cases: digits that never fall (`"12345"`), leading zeros (`"10200"` with k = 1), and removing everything.

## Common mistakes

- **Sorting by start** when you want to keep the most intervals.
- **Using `<` where `<=` is needed** for touching intervals.
- **Subtracting in a comparison**, which can overflow. `OrderBy` avoids this.
- **Putting the last used letter straight back** into the heap.

## What to say in an interview

1. "I will sort by end time, because finishing early leaves the most room."
2. "Do touching intervals count as overlapping?"
3. "The best choice changes each step, so I need a heap."
4. Test one interval inside another, identical intervals, and an empty list.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Insert Interval | Medium | Three groups |
| Non-overlapping Intervals | Medium | Sort by end |
| Minimum Number of Arrows to Burst Balloons | Medium | Touching counts |
| Reorganize String | Medium | Heap with a held item |
| Remove K Digits | Medium | Monotonic stack |
| Minimum Cost to Connect Sticks | Medium | Joining the smallest |
| Minimum Interval to Include Each Query | Hard | Sorting with a heap |

Previous: [Greedy Fundamentals](./greedy-fundamentals.md) · Back to [Greedy Algorithms](./index.md)
