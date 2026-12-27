---
title: Prefix Sums
sidebar_position: 5
---

A prefix sum array stores the running total up to each position. After one pass to build it, you can find the sum of any range with a single subtraction.

## When to use it

Look for these signs in the question:

- Many range-sum queries on data that does not change.
- Counting or finding subarrays with an exact sum.
- Negative numbers in a subarray-sum question, which rule out a [sliding window](./sliding-window.md).
- "Everything except this item" questions.

## Core idea

Let `prefix[i]` be the sum of the first `i` items. It has one more entry than the input, and `prefix[0]` is 0.

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| nums | 3 | 1 | 4 | 2 | |
| prefix | 0 | 3 | 4 | 8 | 10 |

The sum from `left` to `right`, including both ends, is:

`prefix[right + 1] - prefix[left]`

For indexes 1 to 3, that is `10 - 3 = 7`, which matches `1 + 4 + 2`.

```csharp
public class RangeSum
{
    private readonly long[] _prefix;

    public RangeSum(int[] nums)
    {
        _prefix = new long[nums.Length + 1];
        for (int i = 0; i < nums.Length; i++)
            _prefix[i + 1] = _prefix[i] + nums[i];
    }

    public long Sum(int left, int right) => _prefix[right + 1] - _prefix[left];
}
```

**Cost:** O(n) to build, O(1) for each query, O(n) space.

The extra 0 at the start means a range that begins at index 0 needs no special case.

## Worked problem: Subarray Sum Equals K

**Question:** count the subarrays whose sum is exactly `k`. Values may be negative.

A subarray sum is the difference between two prefix sums. So at each position, ask: how many earlier prefix sums equal `current - k`? A [hash map](../hashing/index.md) answers that in O(1).

```csharp
public static int CountSubarraysWithSum(int[] nums, int k)
{
    var seen = new Dictionary<long, int> { [0] = 1 };
    long current = 0;
    int total = 0;

    foreach (int num in nums)
    {
        current += num;
        total += seen.GetValueOrDefault(current - k);
        seen[current] = seen.GetValueOrDefault(current) + 1;
    }

    return total;
}
```

Trace for `[1, 2, -2, 2]` with `k = 2`:

| Value | current | Looking for | Found | total |
|---|---|---|---|---|
| 1 | 1 | -1 | 0 | 0 |
| 2 | 3 | 1 | 1 | 1 |
| -2 | 1 | -1 | 0 | 1 |
| 2 | 3 | 1 | 2 | 3 |

Two details matter:

- **The starting entry `[0] = 1`** stands for the empty prefix. Without it, subarrays that start at index 0 are missed.
- **Look up before storing.** Otherwise, when `k` is 0, the current prefix matches itself.

**Cost:** O(n) time, O(n) space.

## Variation: longest or divisible

Small changes to what you store solve related questions:

| Question | Key to store | Value to store |
|---|---|---|
| Count subarrays with sum `k` | Prefix sum | How many times it occurred |
| Longest subarray with sum `k` | Prefix sum | First index where it occurred |
| Subarray sum divisible by `k` | Prefix sum modulo `k` | A count or first index |
| Equal number of 0s and 1s | Prefix sum, treating 0 as -1 | First index where it occurred |

For the divisible version, remember that `%` can return a negative result in C#, Java and C++. Use `((sum % k) + k) % k`.

## Worked problem: Product of Array Except Self

**Question:** for each item, return the product of all the others. Do not use division.

Each answer is the product of everything to the left times the product of everything to the right. Make one pass in each direction.

```csharp
public static int[] ProductExceptSelf(int[] nums)
{
    var result = new int[nums.Length];

    int before = 1;
    for (int i = 0; i < nums.Length; i++)
    {
        result[i] = before;
        before *= nums[i];
    }

    int after = 1;
    for (int i = nums.Length - 1; i >= 0; i--)
    {
        result[i] *= after;
        after *= nums[i];
    }

    return result;
}
```

**Cost:** O(n) time. O(1) extra space, not counting the output.

**Why not divide the total product?** A zero in the array would cause a division by zero. The two-pass version handles zeros without special cases. It does assume that the products fit in an `int`, which the original question guarantees.

## Common mistakes

- **Mixing up indexes.** Decide whether `prefix[i]` includes item `i`, and say so aloud. This lesson uses "the first `i` items".
- **Forgetting the empty prefix** in the hash map.
- **Overflow.** Running totals grow quickly, so use `long`.
- **Using it on data that changes.** One update forces an O(n) rebuild. A Fenwick or segment tree suits that case.

## What to say in an interview

1. "Adding up each range separately repeats work, so I will precompute running totals."
2. "Any subarray sum is the difference between two prefix sums."
3. "Values can be negative, so a sliding window will not work here."
4. Test a range starting at index 0, a single item, all zeros, and negative values.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Range Sum Query - Immutable | Easy | Building and querying |
| Find Pivot Index | Easy | Comparing left and right sums |
| Subarray Sum Equals K | Medium | Prefix sums with a hash map |
| Contiguous Array | Medium | Storing the first index |
| Subarray Sums Divisible by K | Medium | Remainders |
| Product of Array Except Self | Medium | Prefix and suffix passes |

Previous: [Sliding Window](./sliding-window.md) · Next: [Kadane's Algorithm](./kadanes-algorithm.md)
