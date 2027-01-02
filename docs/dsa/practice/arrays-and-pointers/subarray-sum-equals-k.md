---
title: Subarray Sum Equals K
sidebar_label: Subarray Sum Equals K (560)
sidebar_position: 1
---

**Problem:** you get an integer array `nums` and a target `k`. Count the continuous subarrays whose sum is exactly `k`. The numbers can be negative.

[LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k/), Medium. The pattern is covered in [Prefix sums](../../arrays/prefix-sums.md) and [Lookup patterns](../../hashing/lookup-patterns.md).

```text
[1,1,1], k = 2   ->  2
[1,2,3], k = 3   ->  2     ([1,2] and [3])
```

## Ask first

- Can the numbers be negative or zero? (Yes. This decides whether a sliding window works.)
- Do I count subarrays, or return them? (Count.)
- Can `k` be zero or negative?
- How large can the sums get? (Use `long` if they might overflow.)

## Brute force

For every start index, extend the end one step at a time and keep a running sum. Count each time it equals `k`.

- **Time:** O(n²).
- **Space:** O(1).

Do not reach for a sliding window. It only works when adding a number always increases the sum. With negatives, the sum can drop again, so you cannot shrink the window safely.

## Key insight

Let `prefix[i]` be the sum of the first `i` numbers. The subarray from `j` to `i` has the sum `prefix[i] - prefix[j]`.

So a subarray that **ends here** sums to `k` exactly when some earlier prefix equals `sum - k`. Keep a hash map from "prefix sum" to "how many times seen", and look up `sum - k` at every step.

Two details matter:

- **Seed the map with `{0: 1}`.** This is the empty prefix. Without it, subarrays that start at index 0 are missed.
- **Look up before you record** the current sum. Otherwise, when `k` is 0, a position would count against itself.

## Walkthrough

Trace on `[1,2,3]` with `k = 3`. The map starts as `{0: 1}`.

| number | running sum | look up `sum - k` | found | count | map after |
|---|---|---|---|---|---|
| 1 | 1 | -2 | no | 0 | `{0:1, 1:1}` |
| 2 | 3 | 0 | 1 time | 1 | `{0:1, 1:1, 3:1}` |
| 3 | 6 | 3 | 1 time | 2 | `{0:1, 1:1, 3:1, 6:1}` |

Result: 2. The first hit is `[1,2]` (prefix 3 minus the empty prefix). The second is `[3]` (prefix 6 minus prefix 3).

## Solution

```csharp
public static int SubarraySum(int[] nums, int k)
{
    var seen = new Dictionary<long, int> { [0] = 1 }; // the empty prefix
    long sum = 0;
    int count = 0;

    foreach (int n in nums)
    {
        sum += n;

        if (seen.TryGetValue(sum - k, out int times))
            count += times;

        seen[sum] = seen.GetValueOrDefault(sum) + 1;
    }

    return count;
}
```

The full file, with tests, is [SubarraySumEqualsK.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/SubarraySumEqualsK.cs).

## Complexity

- **Time: O(n).** One pass, and each map operation is O(1) on average.
- **Space: O(n)** for the map in the worst case.

## Edge cases

| Case | Expected |
|---|---|
| `[1,-1,0]`, `k = 0` | 3 |
| One element equal to `k` | 1 |
| One element not equal to `k` | 0 |
| All negatives | Works the same |
| Subarray starting at index 0 | Counted, thanks to the `{0: 1}` seed |

## Say it aloud

> "I need to count continuous subarrays that sum to `k`. Can the numbers be negative? If yes, a sliding window will not work, because adding a number can lower the sum.
>
> The brute force tries every start and extends the end with a running sum. That is O(n squared) time and O(1) space.
>
> The better way uses prefix sums. The sum of a subarray is the difference of two prefix sums. So at each position, I need to know how many earlier prefixes equal the current sum minus `k`. I keep a hash map from prefix sum to count. I seed it with zero seen once, for subarrays that start at the beginning. At each step I add the current number, look up the sum minus `k`, add that count to the answer, and then record the current sum.
>
> Time is O(n) and space is O(n). I use `long` for the sum to avoid overflow. Let me test with `k` equal to zero and with negative numbers."

## Common mistakes

- **Using a sliding window** when the array has negatives.
- **Forgetting the `{0: 1}` seed**, which misses subarrays that start at index 0.
- **Recording the sum before the lookup.** It breaks the case where `k = 0`.
- **Storing only whether a prefix exists** instead of how many times. Repeated prefixes mean several subarrays.
- **Overflow** on large sums with `int`.

## Follow-ups

- **Continuous Subarray Sum (523):** the same idea with remainders modulo `k`.
- **Subarray Sums Divisible by K (974):** count prefix remainders.
- **Contiguous Array (525):** turn zeros into -1, then find the longest subarray with sum 0.
- **Only positive numbers?** A sliding window works and uses O(1) space.
