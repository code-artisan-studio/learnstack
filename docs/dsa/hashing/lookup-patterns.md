---
title: Lookup Patterns
sidebar_position: 4
---

A hash map can remember what you have already seen. Instead of searching ahead for a match, look back and ask whether it has already passed.

## When to use it

Look for these signs in the question:

- Find two items that meet a condition, in unsorted data.
- You need the original positions, so sorting would lose information.
- A nested loop is only searching for one specific value.

## Complement lookup: Two Sum

**Question:** return the positions of two numbers that add up to a target.

For each number, the partner you need is `target - number`. Check whether you have seen it, then store the current number.

```csharp
public static int[] TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>(); // value -> index

    for (int i = 0; i < nums.Length; i++)
    {
        if (seen.TryGetValue(target - nums[i], out int j))
            return [j, i];

        seen[nums[i]] = i;
    }

    return [];
}
```

**Check first, then store.** In the other order, `[3, 5]` with target 6 would match 3 with itself.

**Cost:** O(n) time, O(n) space.

| Situation | Better choice |
|---|---|
| Unsorted, positions needed | Hash map: O(n) time, O(n) space |
| Already sorted | [Two pointers](../arrays/two-pointers.md): O(n) time, O(1) space |
| Memory is very limited, positions not needed | Sort in place, then two pointers: O(n log n) time |

## Splitting the work: 4Sum II

**Question:** given four arrays of length n, count the ways to pick one number from each so that the total is zero.

Trying every combination costs O(n⁴). Split it in half: store every sum of the first two arrays, then look for the opposite of every sum of the last two.

```csharp
public static int FourSumCount(int[] a, int[] b, int[] c, int[] d)
{
    var sums = new Dictionary<int, int>();
    foreach (int x in a)
        foreach (int y in b)
            sums[x + y] = sums.GetValueOrDefault(x + y) + 1;

    int total = 0;
    foreach (int x in c)
        foreach (int y in d)
            total += sums.GetValueOrDefault(-(x + y));

    return total;
}
```

**Cost:** O(n²) time and space. This idea is called **meet in the middle**. It applies whenever two halves can be solved separately and then matched.

## Sets for sequences: Longest Consecutive Sequence

**Question:** find the length of the longest run of consecutive numbers, in any order. For `[100, 4, 200, 1, 3, 2]`, the answer is 4, from 1, 2, 3, 4.

Sorting gives O(n log n). To reach O(n), put everything in a set and count upward, but **only from the start of a run**. A number starts a run when the number before it is missing.

```csharp
public static int LongestConsecutive(int[] nums)
{
    var values = new HashSet<int>(nums);
    int best = 0;

    foreach (int value in values)
    {
        if (values.Contains(value - 1)) continue; // not the start of a run

        int length = 1;
        while (values.Contains(value + length)) length++;
        best = Math.Max(best, length);
    }

    return best;
}
```

**Why this is O(n) with a nested loop:** the inner loop runs only for the start of each run, so each number is counted once in total. Without the `continue`, one long run would cost O(n²).

Loop over the set, not the array. Otherwise a repeated starting value makes you count the same run again.

## Prefix sums with a map: Contiguous Array

**Question:** find the longest subarray with an equal number of 0s and 1s.

Treat each 0 as -1. A balanced range then adds up to zero, which means the running total is **the same before and after it**. Store where each total first appeared.

```csharp
public static int LongestBalanced(int[] nums)
{
    var firstSeen = new Dictionary<int, int> { [0] = -1 };
    int balance = 0, best = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        balance += nums[i] == 1 ? 1 : -1;

        if (firstSeen.TryGetValue(balance, out int start))
            best = Math.Max(best, i - start);
        else
            firstSeen[balance] = i;
    }

    return best;
}
```

Keep only the **first** position of each total, because the earliest start gives the longest range. The entry `[0] = -1` handles ranges that begin at index 0.

**Cost:** O(n) time, O(n) space. See [Prefix Sums](../arrays/prefix-sums.md) for the version that counts subarrays.

## What to store

| Question asks for | Store |
|---|---|
| Does it exist? | The value, in a set |
| Where is it? | Value and index |
| How many ways? | Value and count |
| The longest range | Value and **first** index |
| The nearest repeat | Value and **latest** index |

## Common mistakes

- **Storing before checking**, which lets an item match itself.
- **Overwriting the first index** when you need the longest range.
- **Using a map when the data is sorted.** Two pointers need no extra memory.
- **Overflow.** `target - nums[i]` can wrap around for extreme values. Use `long` if the limits allow them.

## What to say in an interview

1. "The inner loop only searches for one value, so a hash map can replace it."
2. "This uses O(n) memory. If the input were sorted, I could avoid that."
3. Explain why each item is processed a fixed number of times.
4. Test duplicates, no answer, negative numbers and an empty input.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Two Sum | Easy | Complement lookup |
| Contains Duplicate II | Easy | Latest index |
| Longest Consecutive Sequence | Medium | Start of a run |
| 4Sum II | Medium | Meet in the middle |
| Contiguous Array | Medium | First index of a prefix sum |
| Subarray Sum Equals K | Medium | Count of prefix sums |

Previous: [Counting and Grouping](./counting-and-grouping.md) · Back to [Hashing](./index.md)
