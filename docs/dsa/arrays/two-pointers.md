---
title: Two Pointers
sidebar_position: 3
---

Two pointers means walking an array with two indexes at once, so that one pass replaces a nested loop. It usually turns an O(n²) solution into O(n) without extra memory.

## When to use it

Look for these signs in the question:

- The array is sorted, or you are allowed to sort it.
- You need a pair or triplet that meets a condition.
- You must rearrange an array in place.
- You compare characters from both ends, as in a palindrome check.

There are two forms:

| Form | How the pointers move | Typical use |
|---|---|---|
| **Opposite ends** | Start at both ends and move toward each other | Pairs in a sorted array, palindromes |
| **Same direction** | One reads, the other marks where to write | Removing or moving items in place |

## Opposite ends: pair with a target sum

**Question:** given a sorted array, find the indexes of two numbers that add up to a target.

Brute force checks every pair in O(n²). Sorting gives us a shortcut:

- If the sum is too small, only a larger left value can help, so move `left` forward.
- If the sum is too large, only a smaller right value can help, so move `right` back.

```csharp
public static int[] PairWithSum(int[] sorted, int target)
{
    int left = 0, right = sorted.Length - 1;

    while (left < right)
    {
        long sum = (long)sorted[left] + sorted[right];
        if (sum == target) return [left, right];

        if (sum < target) left++;
        else right--;
    }

    return [];
}
```

Trace for `[1, 3, 4, 6, 9]` with target `10`:

| left | right | Sum | Action |
|---|---|---|---|
| 0 (value 1) | 4 (value 9) | 10 | Found |

With target `9`:

| left | right | Sum | Action |
|---|---|---|---|
| 0 (value 1) | 4 (value 9) | 10 | Too large, move `right` |
| 0 (value 1) | 3 (value 6) | 7 | Too small, move `left` |
| 1 (value 3) | 3 (value 6) | 9 | Found |

### Why no pair is missed

This is the follow-up interviewers like to ask. Suppose the sum is too small. `right` is the largest value still available, so the current left value cannot reach the target with any remaining partner. Dropping it is safe. The same argument works in reverse when the sum is too large.

**Cost:** O(n) time, because every step removes one element. O(1) space.

## Same direction: move zeroes

**Question:** move every zero to the end, in place, keeping the order of the other values.

`read` visits every element. `write` marks where the next non-zero value belongs.

```csharp
public static void MoveZeroes(int[] nums)
{
    int write = 0;

    for (int read = 0; read < nums.Length; read++)
    {
        if (nums[read] == 0) continue;

        (nums[write], nums[read]) = (nums[read], nums[write]);
        write++;
    }
}
```

After each step, everything before `write` is non-zero and in its original order. Stating a rule like this, called an **invariant**, is the clearest way to explain that your code is correct.

**Cost:** O(n) time, O(1) space.

## Worked problem: 3Sum

**Question:** find all unique triplets that add up to zero.

1. Sort the array.
2. Fix one value, then find the other two with opposite-end pointers.
3. Skip repeated values so that each triplet appears once.

```csharp
public static IList<IList<int>> ThreeSum(int[] nums)
{
    Array.Sort(nums);
    var result = new List<IList<int>>();

    for (int i = 0; i < nums.Length - 2; i++)
    {
        if (nums[i] > 0) break;                       // the rest are positive too
        if (i > 0 && nums[i] == nums[i - 1]) continue; // same first value

        int left = i + 1, right = nums.Length - 1;
        while (left < right)
        {
            long sum = (long)nums[i] + nums[left] + nums[right];

            if (sum < 0) left++;
            else if (sum > 0) right--;
            else
            {
                result.Add([nums[i], nums[left], nums[right]]);
                left++;
                right--;
                while (left < right && nums[left] == nums[left - 1]) left++;
            }
        }
    }

    return result;
}
```

**Cost:** O(n²) time. Sorting costs O(n log n), which the nested search outweighs. Apart from the output, the only extra space is what the sort uses.

This version sorts the caller's array. Mention that, and offer to copy it first if the input must not change.

## Worked problem: Container With Most Water

**Question:** each value is the height of a wall. Pick two walls that hold the most water.

The area is the width times the shorter wall. Start with the widest container, then always move the shorter wall.

```csharp
public static int MaxArea(int[] height)
{
    int left = 0, right = height.Length - 1, best = 0;

    while (left < right)
    {
        int area = (right - left) * Math.Min(height[left], height[right]);
        best = Math.Max(best, area);

        if (height[left] < height[right]) left++;
        else right--;
    }

    return best;
}
```

**Why move the shorter wall?** It limits the height. Keeping it while the width shrinks can never give a larger area, so every other container that uses it can be ignored.

**Cost:** O(n) time, O(1) space.

## Common mistakes

- **Using it on unsorted data.** The pair search only works because the order tells you which pointer to move. If you need the original indexes of an unsorted array, use a [hash map](../hashing/index.md).
- **Using `left <= right` for pairs.** This lets one element pair with itself.
- **Skipping duplicates incorrectly in 3Sum.** Compare with the previous value (`nums[i - 1]`), not the next one. Otherwise you lose valid triplets such as `[-1, -1, 2]`.
- **Integer overflow.** Adding two large `int` values can wrap around, so the code above adds them as `long`.

## What to say in an interview

1. "Brute force checks every pair, which is O(n²)."
2. "The array is sorted, so the sum tells me which pointer to move."
3. "Each move rules out one element, so this is O(n) time and O(1) space."
4. Test an empty array, one element, all duplicates, and no valid answer.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Valid Palindrome | Easy | Opposite ends, skipping characters |
| Remove Duplicates from Sorted Array | Easy | Same direction |
| Two Sum II - Input Array Is Sorted | Medium | Pair search |
| 3Sum | Medium | Handling duplicates |
| Container With Most Water | Medium | Explaining why a move is safe |
| Trapping Rain Water | Hard | Tracking the highest wall on each side |

Previous: [Array and String Fundamentals](./fundamentals.md) · Next: [Sliding Window](./sliding-window.md), where both pointers move forward and the range between them matters.
