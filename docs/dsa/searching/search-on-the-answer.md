---
title: Binary Search on the Answer
sidebar_position: 3
---

Sometimes there is no array to search. Instead, you search the range of **possible answers**, checking whether each guess works.

## When to use it

Look for these signs in the question:

- "Smallest speed that finishes in time" or "smallest capacity that is enough".
- "Minimize the maximum" or "maximize the minimum".
- Checking one answer is easy, but finding the best one directly is hard.

The key condition: **if one answer works, every larger one works too** (or every smaller one). That gives the familiar pattern:

`too small, too small, works, works, works`

You want the first one that works.

## The recipe

1. **Range:** what are the smallest and largest possible answers?
2. **Check:** write a function that says whether a given answer works.
3. **Direction:** confirm that once it works, it keeps working.
4. **Search:** use the "first position that is true" form from [Binary Search](./binary-search.md).

## Koko Eating Bananas

**Question:** Koko eats bananas from piles at `speed` bananas an hour, and one pile at most per hour. Find the slowest speed that finishes all piles in `hours` hours.

- **Range:** 1 up to the largest pile. A faster speed never helps, because she still eats one pile per hour.
- **Check:** add up the hours for each pile, rounding up.
- **Direction:** eating faster never takes longer.

```csharp
public static int MinSpeed(int[] piles, int hours)
{
    int low = 1, high = piles.Max();

    while (low < high)
    {
        int speed = low + (high - low) / 2;

        if (HoursNeeded(piles, speed) <= hours) high = speed;
        else low = speed + 1;
    }

    return low;
}

private static long HoursNeeded(int[] piles, int speed)
{
    long total = 0;
    foreach (int pile in piles)
        total += (pile + (long)speed - 1) / speed; // rounds up
    return total;
}
```

**Cost:** O(n log m) time, where m is the largest pile. O(1) space. The code assumes `hours` is at least the number of piles, or no speed would work.

## Minimize the maximum: Split Array Largest Sum

**Question:** split an array into at most `k` continuous parts so that the largest part sum is as small as possible.

Turn the question around: **given a limit, how many parts do we need?** Fill each part as much as possible, then start a new one.

- **Range:** from the largest single item, which must fit somewhere, to the sum of everything.
- **Check:** the number of parts needed is at most `k`.
- **Direction:** a higher limit never needs more parts.

```csharp
public static long MinLargestSum(int[] nums, int k)
{
    long low = nums.Max(), high = nums.Sum(n => (long)n);

    while (low < high)
    {
        long limit = low + (high - low) / 2;

        if (PartsNeeded(nums, limit) <= k) high = limit;
        else low = limit + 1;
    }

    return low;
}

private static int PartsNeeded(int[] nums, long limit)
{
    int parts = 1;
    long sum = 0;

    foreach (int num in nums)
    {
        if (sum + num > limit)
        {
            parts++;
            sum = 0;
        }
        sum += num;
    }

    return parts;
}
```

This works when the values are not negative.

**One solution, many questions.** Capacity To Ship Packages Within D Days is the same problem: days are parts and ship capacity is the limit. Recognizing that is the real skill.

**Why is the answer an actual sum,** and not just any number in the range? The search returns the smallest limit that works. If no part added up to exactly that limit, a smaller limit would have worked too.

**Cost:** O(n log s) time, where s is the sum of all items.

## Kth smallest by counting

**Question:** each row and column of an n × n matrix is sorted. Find the kth smallest value.

Search over **values**, not positions. For a guess, count how many items are less than or equal to it. The answer is the first value whose count reaches `k`.

```csharp
public static int KthSmallest(int[][] matrix, int k)
{
    int n = matrix.Length;
    int low = matrix[0][0], high = matrix[n - 1][n - 1];

    while (low < high)
    {
        int guess = (int)(low + ((long)high - low) / 2);

        if (CountAtMost(matrix, guess) >= k) high = guess;
        else low = guess + 1;
    }

    return low;
}

private static int CountAtMost(int[][] matrix, int value)
{
    int n = matrix.Length, row = n - 1, col = 0, count = 0;

    while (row >= 0 && col < n)
    {
        if (matrix[row][col] <= value)
        {
            count += row + 1; // everything above it in this column also counts
            col++;
        }
        else row--;
    }

    return count;
}
```

**Cost:** O(n log r) time, where r is the range of values. O(1) space.

## Median of two sorted arrays

**Question:** find the median of two sorted arrays in O(log(n + m)) time.

This is a well-known hard question. Do not search for the median. Search for **where to cut** the shorter array so that both left parts together hold half of the items.

A cut is correct when everything on the left is no larger than everything on the right:

- the last left item of A ≤ the first right item of B
- the last left item of B ≤ the first right item of A

```csharp
public static double MedianOfTwo(int[] a, int[] b)
{
    if (a.Length > b.Length) (a, b) = (b, a); // search the shorter one

    int total = a.Length + b.Length;
    int leftSize = (total + 1) / 2;
    int low = 0, high = a.Length;

    while (true)
    {
        int cutA = low + (high - low) / 2;
        int cutB = leftSize - cutA;

        int leftA = cutA == 0 ? int.MinValue : a[cutA - 1];
        int rightA = cutA == a.Length ? int.MaxValue : a[cutA];
        int leftB = cutB == 0 ? int.MinValue : b[cutB - 1];
        int rightB = cutB == b.Length ? int.MaxValue : b[cutB];

        if (leftA > rightB) high = cutA - 1;     // took too many from A
        else if (leftB > rightA) low = cutA + 1; // took too few from A
        else
        {
            int left = Math.Max(leftA, leftB);
            if (total % 2 == 1) return left;
            return (left + (double)Math.Min(rightA, rightB)) / 2;
        }
    }
}
```

The smallest and largest `int` values stand in for "nothing on this side". The code assumes that at least one array has an item.

**Cost:** O(log(min(n, m))) time, O(1) space.

If you get stuck, offer the O(n + m) merge first. A working simple answer is better than an unfinished clever one.

## Searching by time

**Question:** store values with timestamps, then return the latest value at or before a given time.

Timestamps arrive in increasing order, so each key's list is already sorted. Find the first entry **after** the time and step back one.

```csharp
public class TimeMap
{
    private readonly Dictionary<string, List<(int Time, string Value)>> _data = [];

    public void Set(string key, string value, int time)
    {
        if (!_data.TryGetValue(key, out var entries))
            _data[key] = entries = [];
        entries.Add((time, value));
    }

    public string Get(string key, int time)
    {
        if (!_data.TryGetValue(key, out var entries)) return "";

        int low = 0, high = entries.Count;
        while (low < high)
        {
            int middle = low + (high - low) / 2;
            if (entries[middle].Time > time) high = middle;
            else low = middle + 1;
        }

        return low == 0 ? "" : entries[low - 1].Value;
    }
}
```

This is a good bridge to design rounds. Expect questions about entries that arrive out of order, removing old data, and access from several threads.

## Common mistakes

- **Wrong range.** In the splitting problem, starting below the largest item allows a limit that no part can satisfy.
- **Skipping the direction check.** If "works" can turn back into "does not work", binary search gives a wrong answer.
- **Rounding down** when the question needs rounding up.
- **Overflow** when adding up totals. Use `long`.

## What to say in an interview

1. "I cannot calculate the best answer directly, but I can check a guess in O(n)."
2. "If this speed works, any faster one works too, so I can binary search."
3. State the range and why both ends are correct.
4. Give the cost as the check multiplied by the number of guesses.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Koko Eating Bananas | Medium | The recipe |
| Capacity To Ship Packages Within D Days | Medium | Seeing the same problem |
| Time Based Key-Value Store | Medium | Boundary by time |
| Kth Smallest Element in a Sorted Matrix | Medium | Counting |
| Split Array Largest Sum | Hard | Minimize the maximum |
| Median of Two Sorted Arrays | Hard | Searching for a cut |

Previous: [Binary Search](./binary-search.md) · Back to [Searching](./index.md)
