---
title: Kadane's Algorithm
sidebar_position: 6
---

Kadane's algorithm finds the subarray with the largest sum in one pass. It is also a gentle first example of [dynamic programming](../dynamic-programming/index.md).

## When to use it

Look for these signs in the question:

- It asks for the best sum or product of a **continuous** range.
- The range can be any length.
- Values can be negative. If they are all positive, the whole array is the answer.

## Core idea

At each item, there are only two choices for the best subarray that **ends here**:

1. Extend the best subarray that ended at the previous item.
2. Start again from this item.

Extending helps only when the previous total is positive. The overall answer is the best value seen at any position.

```csharp
public static int MaxSubArray(int[] nums)
{
    int endingHere = nums[0], best = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        endingHere = Math.Max(nums[i], endingHere + nums[i]);
        best = Math.Max(best, endingHere);
    }

    return best;
}
```

Trace for `[-2, 1, -3, 4, -1, 2]`:

| Value | Extend | Start again | endingHere | best |
|---|---|---|---|---|
| -2 | | -2 | -2 | -2 |
| 1 | -1 | 1 | 1 | 1 |
| -3 | -2 | -3 | -2 | 1 |
| 4 | 2 | 4 | 4 | 4 |
| -1 | 3 | -1 | 3 | 4 |
| 2 | 5 | 2 | 5 | 5 |

The answer is 5, from `[4, -1, 2]`. The -1 was worth keeping because the total before it was still positive.

**Cost:** O(n) time, O(1) space. The code assumes at least one item, so ask what to return for an empty array.

## Returning the subarray itself

This is a common follow-up. Remember where the current run started, and save both ends when you find a new best.

```csharp
public static (int Start, int End) MaxSubArrayRange(int[] nums)
{
    int endingHere = nums[0], best = nums[0];
    int runStart = 0, start = 0, end = 0;

    for (int i = 1; i < nums.Length; i++)
    {
        if (endingHere < 0)
        {
            endingHere = nums[i];
            runStart = i;
        }
        else
        {
            endingHere += nums[i];
        }

        if (endingHere > best)
        {
            best = endingHere;
            (start, end) = (runStart, i);
        }
    }

    return (start, end);
}
```

## Worked problem: Maximum Product Subarray

**Question:** find the largest product of any subarray.

Products behave differently: multiplying by a negative number turns the smallest value into the largest. So keep both the largest and the smallest product ending at each item.

```csharp
public static int MaxProduct(int[] nums)
{
    int max = nums[0], min = nums[0], best = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        int num = nums[i];
        if (num < 0) (max, min) = (min, max);

        max = Math.Max(num, max * num);
        min = Math.Min(num, min * num);
        best = Math.Max(best, max);
    }

    return best;
}
```

For `[2, -3, -4]`, the smallest product after two items is -6. Multiplying it by -4 gives 24, the answer. Tracking only the largest would have lost it.

A zero needs no special case. Both values become 0, and the next item starts again.

**Cost:** O(n) time, O(1) space.

## Worked problem: Maximum Sum Circular Subarray

**Question:** the end of the array connects back to the start. Find the largest subarray sum.

There are two cases:

- **The best range does not wrap.** This is the normal algorithm.
- **The best range wraps.** The items left out form a continuous range in the middle. The best wrapped sum is therefore the total minus the **smallest** subarray sum.

```csharp
public static int MaxCircular(int[] nums)
{
    int total = 0;
    int maxHere = 0, best = int.MinValue;
    int minHere = 0, worst = int.MaxValue;

    foreach (int num in nums)
    {
        total += num;

        maxHere = Math.Max(num, maxHere + num);
        best = Math.Max(best, maxHere);

        minHere = Math.Min(num, minHere + num);
        worst = Math.Min(worst, minHere);
    }

    // All values are negative: removing the worst range would leave nothing.
    return best < 0 ? best : Math.Max(best, total - worst);
}
```

**Cost:** O(n) time, O(1) space.

## Common mistakes

- **Starting `best` at 0.** This returns 0 for `[-3, -1]`, but the answer is -1. Start with the first item.
- **Returning `endingHere`.** It covers only the last position. Return `best`.
- **Using it for subsequences.** If items can be skipped, the problem is different.
- **Missing the all-negative case** in the circular version.

## What to say in an interview

1. "Checking every subarray is O(n²)."
2. "I will track the best sum that ends at each position. Either I extend it or I start again."
3. "This is dynamic programming with the table reduced to one variable."
4. Test one item, all negative values, and zeros.

You may be asked for a divide-and-conquer version. Split the array in half, then take the best of the left half, the right half and the range crossing the middle. It costs O(n log n), so it is slower, but it shows that you can apply the technique.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Best Time to Buy and Sell Stock | Easy | Best result ending today |
| Maximum Subarray | Medium | The core algorithm |
| Maximum Product Subarray | Medium | Tracking the largest and smallest |
| Maximum Sum Circular Subarray | Medium | Total minus the smallest range |
| Longest Turbulent Subarray | Medium | Extending or restarting on a condition |

Previous: [Prefix Sums](./prefix-sums.md) · Next: [Matrix Traversal](./matrix-traversal.md)
