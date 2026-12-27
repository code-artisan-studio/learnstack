---
title: Advanced Array Techniques
sidebar_position: 10
---

These four techniques come up less often than the core patterns. Each one is hard to invent under pressure and easy to use once you have seen it.

## Cyclic placement: First Missing Positive

**Question:** find the smallest positive number missing from an unsorted array, in O(n) time and O(1) extra space.

For an array of length n, the answer must be between 1 and n + 1. So values outside 1 to n do not matter, and the array itself can record what is present: **put each value v at index v - 1**.

```csharp
public static int FirstMissingPositive(int[] nums)
{
    int n = nums.Length;

    for (int i = 0; i < n; i++)
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i])
        {
            int home = nums[i] - 1;
            (nums[i], nums[home]) = (nums[home], nums[i]);
        }

    for (int i = 0; i < n; i++)
        if (nums[i] != i + 1) return i + 1;

    return n + 1;
}
```

For `[3, 4, -1, 1]`, the array becomes `[1, -1, 3, 4]`. Index 1 does not hold 2, so the answer is 2.

**Why is this O(n) with a loop inside a loop?** Each swap puts one value in its final place, so there are at most n swaps in total.

**Why compare the values, not the positions?** With duplicates, the home position may already hold the same value. Swapping equal values would never end.

**When to use it:** the values are numbers from 1 to n, and extra memory is not allowed. Start with the [hash set](../hashing/lookup-patterns.md) solution, then offer this.

## 2D prefix sums

**Question:** answer many questions about the sum of a rectangle in a grid that does not change.

This extends [Prefix Sums](./prefix-sums.md). `_sum[r, c]` is the total of everything above and to the left.

To get a rectangle, take the large area, subtract the part above and the part to the left, and **add back the corner** that was subtracted twice.

```csharp
public class MatrixSum
{
    private readonly long[,] _sum;

    public MatrixSum(int[][] matrix)
    {
        int rows = matrix.Length, cols = matrix[0].Length;
        _sum = new long[rows + 1, cols + 1];

        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                _sum[r + 1, c + 1] = matrix[r][c]
                    + _sum[r, c + 1] + _sum[r + 1, c] - _sum[r, c];
    }

    // Both corners are included.
    public long Region(int top, int left, int bottom, int right) =>
        _sum[bottom + 1, right + 1] - _sum[top, right + 1]
        - _sum[bottom + 1, left] + _sum[top, left];
}
```

**Cost:** O(rows × columns) to build, O(1) for each question.

## Difference arrays

**Question:** many updates each add a value to a whole range. What is the final array?

Updating every item in each range is slow. Record only where a change **starts** and where it **stops**, then add everything up once at the end.

```csharp
// Each update is [first, last, amount], with both ends included.
public static int[] ApplyUpdates(int length, int[][] updates)
{
    var change = new int[length + 1];
    foreach (int[] u in updates)
    {
        change[u[0]] += u[2];
        change[u[1] + 1] -= u[2];
    }

    var result = new int[length];
    int running = 0;
    for (int i = 0; i < length; i++)
    {
        running += change[i];
        result[i] = running;
    }

    return result;
}
```

This is the opposite of prefix sums. Those make **reading** ranges fast, while difference arrays make **updating** ranges fast.

**Cost:** O(n + u) time for u updates, instead of O(n × u).

It fits questions about passengers between stops, bookings between dates, or how many jobs ran at each moment.

## Majority voting

**Question:** one value appears in more than half of the array. Find it in O(1) space.

Keep one candidate and a count. A matching value adds one, and a different value takes one away. At zero, choose a new candidate.

```csharp
public static int MajorityElement(int[] nums)
{
    int candidate = 0, count = 0;

    foreach (int num in nums)
    {
        if (count == 0) candidate = num;
        count += num == candidate ? 1 : -1;
    }

    return candidate;
}
```

**Why it works:** each step down pairs one candidate with one different value and removes both. The majority has more copies than everything else combined, so it cannot be fully removed.

**If a majority is not guaranteed,** make a second pass to count the candidate. Without a majority, the result may be any value.

**Follow-up:** to find every value that appears more than n / 3 times, keep two candidates, because at most two can exist. Then check both with a second pass.

**Cost:** O(n) time, O(1) space.

## Which one?

| Situation | Technique |
|---|---|
| Values from 1 to n, no extra memory | Cyclic placement |
| Many sum questions about a fixed grid | 2D prefix sums |
| Many range updates, then one read | Difference array |
| One value appears more than half the time | Majority voting |

## Common mistakes

- **Swapping in the wrong order** in cyclic placement. Save the target index first, because `nums[i]` changes during the swap.
- **Forgetting to add back the corner** in 2D prefix sums.
- **Stopping one position too early** in a difference array. The change ends **after** the last index.
- **Skipping the second pass** when a majority may not exist.

## What to say in an interview

1. Start with the version that uses extra memory.
2. "The values are between 1 and n, so the array can act as its own lookup table."
3. "I am changing the input. Is that allowed?"
4. Test duplicates, negative values, one item, and an array that is already in place.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Majority Element | Easy | Voting |
| Find All Numbers Disappeared in an Array | Easy | Array as a lookup table |
| Majority Element II | Medium | Two candidates |
| Range Sum Query 2D - Immutable | Medium | Rectangle sums |
| Corporate Flight Bookings | Medium | Difference array |
| Car Pooling | Medium | Difference array |
| First Missing Positive | Hard | Cyclic placement |

Previous: [Encoding and Decoding Strings](./encoding-and-decoding.md) · Back to [Arrays and Strings](./index.md)
