---
title: Next Permutation
sidebar_label: Next Permutation (31)
sidebar_position: 3
---

**Problem:** rearrange the array into the next larger arrangement in dictionary order. If it is already the largest, rearrange it into the smallest (sorted ascending). Do it in place, with constant extra memory.

[LeetCode 31](https://leetcode.com/problems/next-permutation/), Medium. The pattern is covered in [Advanced array techniques](../../arrays/advanced-techniques.md).

```text
[1,2,3]  ->  [1,3,2]
[3,2,1]  ->  [1,2,3]
[1,1,5]  ->  [1,5,1]
```

## Ask first

- Can the array have duplicates? (Yes. They change the comparisons.)
- Must it be in place, with O(1) extra memory? (Yes.)
- What should happen when the array is the largest arrangement? (Wrap to the smallest.)

## Brute force

Generate all permutations, sort them, and find the next one after the input.

- **Time:** O(n × n!).
- **Space:** O(n × n!).

This is too slow for anything but tiny arrays. Mention it, and say that you want to use the structure of the problem instead.

## Key insight

A **descending tail** is already the largest arrangement of its numbers. Reordering only the tail cannot give a bigger result, so the change must reach the first number left of the tail that is smaller than its right neighbour. Call it the **pivot**.

1. **Pivot:** scan from the right for the first `i` where `nums[i] < nums[i+1]`. If there is none, the whole array is descending.
2. **Partner:** scan from the right for the first `j` where `nums[j] > nums[i]`. The tail is descending, so this is the smallest number in it that beats the pivot.
3. **Swap** `nums[i]` and `nums[j]`.
4. **Reverse the tail** after `i`. It is still descending, so reversing makes it ascending, which is the smallest arrangement and the smallest possible increase.

With no pivot, step 4 reverses the whole array, which is the wrap-around case.

## Walkthrough

Trace on `[1,3,2]`:

| step | action | array |
|---|---|---|
| start | | `[1,3,2]` |
| pivot | from the right: `3 >= 2`, so keep going. `1 < 3`, so stop. The pivot is `1`, at index 0 | `[1,3,2]` |
| partner | from the right, the first value bigger than 1 is `2` | `[1,3,2]` |
| swap | swap 1 and 2 | `[2,3,1]` |
| reverse tail | reverse the part after index 0 | `[2,1,3]` |

Result: `[2,1,3]`. Now trace `[3,2,1]`: no pivot exists, so reverse the whole array to get `[1,2,3]`.

## Solution

```csharp
public static void NextPermutation(int[] nums)
{
    int i = nums.Length - 2;
    while (i >= 0 && nums[i] >= nums[i + 1])
        i--;                                   // find the pivot

    if (i >= 0)
    {
        int j = nums.Length - 1;
        while (nums[j] <= nums[i])
            j--;                               // find the partner

        (nums[i], nums[j]) = (nums[j], nums[i]);
    }

    Array.Reverse(nums, i + 1, nums.Length - i - 1); // tail becomes ascending
}
```

The pivot scan uses `>=` and the partner scan uses `<=`, so equal values never count as a dip. The full file, with tests, is [NextPermutation.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/NextPermutation.cs).

## Complexity

- **Time: O(n).** Three scans, each at most one pass.
- **Space: O(1).** Everything is in place.

## Edge cases

| Case | Expected |
|---|---|
| One element | Unchanged |
| All equal, `[2,2,2]` | Unchanged |
| Largest arrangement, `[3,2,1]` | `[1,2,3]` |
| Smallest arrangement, `[1,2,3]` | `[1,3,2]` |
| Duplicates, `[1,5,1]` | `[5,1,1]` |

## Say it aloud

> "I want the next larger arrangement in dictionary order, in place. If none exists, I wrap to the smallest.
>
> Generating all permutations is far too slow. So I look at the structure. A tail that is in descending order is already the largest arrangement of its numbers, so I cannot improve it alone. The change has to happen at the first number from the right that is smaller than the one after it. I call it the pivot.
>
> I swap the pivot with the smallest number in the tail that is bigger than it. Since the tail is descending, I find that by scanning from the right. After the swap, the tail is still descending, so I reverse it to make it ascending, which is the smallest arrangement. That gives the smallest possible increase.
>
> If there is no pivot, the array is the largest, and reversing everything gives the smallest. Time is O(n) and space is O(1). I will test a single element, a descending array, and one with duplicates."

## Common mistakes

- **Using `>` instead of `>=`** in the pivot scan, which breaks on duplicates.
- **Swapping with the wrong partner:** it must be the smallest bigger value, not any bigger value.
- **Sorting the tail** instead of reversing it. It works, but it costs O(n log n).
- **Forgetting the no-pivot case.** Here `i` is -1, and the reverse starts at index 0.
- **Returning a new array** when the problem asks for an in-place change.

## Follow-ups

- **Previous Permutation:** flip the comparisons.
- **Permutations II (47):** generate all distinct permutations.
- **Next Greater Element III (556):** the same idea on the digits of a number.
