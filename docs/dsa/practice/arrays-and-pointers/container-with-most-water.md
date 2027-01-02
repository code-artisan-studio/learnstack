---
title: Container With Most Water
sidebar_label: Container With Most Water (11)
sidebar_position: 2
---

**Problem:** you get an array `height`. Each value is the height of a vertical line at that index. Pick two lines that, with the x-axis, hold the most water. Return that amount. The container is not tilted, so the water level is set by the shorter line.

[LeetCode 11](https://leetcode.com/problems/container-with-most-water/), Medium. The pattern is covered in [Two pointers](../../arrays/two-pointers.md).

```text
[1,8,6,2,5,4,8,3,7]  ->  49
[1,1]                ->  1
```

## Ask first

- Is the container always flat, so that height is the shorter of the two lines? (Yes.)
- Can heights be zero? Are there at least two lines?
- Do I return the area, or the two indexes? (The area.)

## Brute force

Try every pair of lines and compute `min(height[i], height[j]) × (j - i)`.

- **Time:** O(n²).
- **Space:** O(1).

## Key insight

Start with the **widest** container: the first and last lines. To get a better one, the height must grow, because every step inward makes the width smaller.

So move the pointer at the **shorter** line inward:

- If you move the taller line, the height is still capped by the shorter line, and the width is smaller. The area can only stay the same or drop.
- The shorter line can be discarded safely. Any container that pairs it with a line inside the range is narrower and still capped by it. Pairs with lines outside the range were already measured.

When the two lines are equal, moving either one is fine.

## Walkthrough

Trace on `[1,8,6,2,5,4,8,3,7]`. Width is `right - left`.

| left | right | heights | width | area | best | move |
|---|---|---|---|---|---|---|
| 0 | 8 | 1 and 7 | 8 | 8 | 8 | left (1 is shorter) |
| 1 | 8 | 8 and 7 | 7 | 49 | 49 | right (7 is shorter) |
| 1 | 7 | 8 and 3 | 6 | 18 | 49 | right |
| 1 | 6 | 8 and 8 | 5 | 40 | 49 | right (equal, either) |
| 1 | 5 | 8 and 4 | 4 | 16 | 49 | right |
| 1 | 4 | 8 and 5 | 3 | 15 | 49 | right |
| 1 | 3 | 8 and 2 | 2 | 4 | 49 | right |
| 1 | 2 | 8 and 6 | 1 | 6 | 49 | right |

Now the pointers meet, so the loop stops. Result: 49.

## Solution

```csharp
public static int MaxArea(int[] height)
{
    int left = 0;
    int right = height.Length - 1;
    int best = 0;

    while (left < right)
    {
        int area = Math.Min(height[left], height[right]) * (right - left);
        best = Math.Max(best, area);

        if (height[left] < height[right])
            left++;   // the shorter line cannot do better with anything narrower
        else
            right--;
    }

    return best;
}
```

The full file, with a brute force version and tests, is [ContainerWithMostWater.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/ContainerWithMostWater.cs).

## Complexity

- **Time: O(n).** Each step moves one pointer, so there are at most `n - 1` steps.
- **Space: O(1).**

## Edge cases

| Case | Expected |
|---|---|
| Two lines only | Their area |
| Zero heights | Area 0 for those pairs |
| All equal heights | The two ends: `h × (n - 1)` |
| The best pair is the two ends | Found on the first step |
| Very tall lines at both ends with short ones between | Works |

## Say it aloud

> "I pick two lines, and the water is the shorter height times the distance between them. I assume the container is not tilted.
>
> The brute force checks every pair. That is O(n squared).
>
> Here is the better idea. I start with the two ends, which is the widest container. Any other container is narrower, so it can only win with a taller shorter-line. So I move the pointer at the shorter line inward. If I moved the taller one, the height would still be limited by the shorter line and the width would shrink, so the area could not improve. The shorter line is safe to drop, because every pair it could make inside the range is narrower and still capped by it.
>
> I keep the best area as I go, and stop when the pointers meet. Time is O(n) and space is O(1). Let me test with two lines and with all equal heights."

## Common mistakes

- **Moving the taller pointer.** This is the most common mistake, and it breaks the proof.
- **Wrong width.** It is `right - left`, not `right - left + 1`.
- **Computing one extra step** after the pointers have met.
- **Using the sum of the heights** instead of the minimum.
- **Mixing this up with Trapping Rain Water (42).** That problem adds water between all lines.

## Follow-ups

- **Trapping Rain Water (42):** two pointers again, but track the best height on each side.
- **3Sum (15):** sort, then two pointers inside a loop.
- **Can you prove moving the shorter pointer is safe?** Use the argument in **Key insight**.
