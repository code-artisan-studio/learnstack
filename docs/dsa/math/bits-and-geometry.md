---
title: Bit Manipulation and Geometry
sidebar_position: 3
---

Bit operations work directly on the ones and zeros of a number. They are fast, need no extra memory, and appear often in systems work. A short list of tricks solves most questions.

## The operators

| Operator | Result is 1 when | Example with 6 (`110`) and 3 (`011`) |
|---|---|---|
| `a & b` (and) | Both bits are 1 | `010` = 2 |
| `a \| b` (or) | Either bit is 1 | `111` = 7 |
| `a ^ b` (xor) | The bits are different | `101` = 5 |
| `~a` (not) | The bit is 0 | Flips every bit |
| `a << 1` | Shifts left, which doubles the value | 12 |
| `a >> 1` | Shifts right, which halves it | 3 |

**Negative numbers** use two's complement: `-x` equals `~x + 1`. So -1 is all ones. In C#, `>>` keeps the sign and `>>>` fills with zeros.

## Working with one bit

| Goal | Code |
|---|---|
| Is bit i set? | `(x >> i & 1) == 1` |
| Set bit i | `x \| (1 << i)` |
| Clear bit i | `x & ~(1 << i)` |
| Flip bit i | `x ^ (1 << i)` |
| Remove the lowest 1 | `x & (x - 1)` |
| Keep only the lowest 1 | `x & -x` |

A power of two has exactly one 1, so `x > 0 && (x & (x - 1)) == 0` tests for it.

## XOR: pairs cancel out

Three facts make XOR useful:

- `x ^ x` is 0.
- `x ^ 0` is x.
- The order does not matter.

### Single Number

**Question:** every number appears twice except one. Find it with O(1) space.

```csharp
public static int SingleNumber(int[] nums)
{
    int result = 0;
    foreach (int num in nums) result ^= num;
    return result;
}
```

### Missing Number

**Question:** an array holds n different numbers from 0 to n. Which one is missing?

XOR all the indexes and all the values. Everything appears twice except the missing one.

```csharp
public static int MissingNumber(int[] nums)
{
    int result = nums.Length;
    for (int i = 0; i < nums.Length; i++) result ^= i ^ nums[i];
    return result;
}
```

You could also subtract the sum from n(n + 1) / 2, but that can overflow.

### Two single numbers

**Question:** two numbers appear once, and all others twice. Find both.

1. XOR everything. The result is `a ^ b`.
2. Any 1 in it marks a bit where a and b differ. Take the lowest.
3. Split all numbers by that bit. Each group contains exactly one of the two, and the pairs cancel.

```csharp
public static int[] TwoSingles(int[] nums)
{
    int both = 0;
    foreach (int num in nums) both ^= num;

    int differs = both & -both; // the lowest bit where they differ
    int first = 0;
    foreach (int num in nums)
        if ((num & differs) != 0) first ^= num;

    return [first, both ^ first];
}
```

**Cost for all three:** O(n) time, O(1) space.

## Counting bits

**Question:** how many 1s are in a number?

`x & (x - 1)` removes the lowest 1, so count how many times you can do it.

```csharp
public static int CountOnes(int x)
{
    int count = 0;
    while (x != 0)
    {
        x &= x - 1;
        count++;
    }
    return count;
}
```

This works for negative numbers too. Looping with `x >>= 1` until x is 0 never ends for them, because the sign bit keeps coming back.

**Follow-up: count for every number from 0 to n.** Use earlier answers. A number has the same count as its half, plus its last bit:

```csharp
public static int[] CountBits(int n)
{
    var counts = new int[n + 1];
    for (int i = 1; i <= n; i++) counts[i] = counts[i >> 1] + (i & 1);
    return counts;
}
```

In real code, use `BitOperations.PopCount`, which most processors can do in a single instruction.

## Reversing bits

```csharp
public static uint ReverseBits(uint x)
{
    uint result = 0;
    for (int i = 0; i < 32; i++)
    {
        result = (result << 1) | (x & 1);
        x >>= 1;
    }
    return result;
}
```

**Follow-up: what if it is called very often?** Store the reversed value of every byte in a table of 256 entries, then combine four lookups.

## Adding without plus

**Question:** add two integers without `+` or `-`.

XOR adds without carrying. AND finds where a carry happens, and shifting left moves it into place. Repeat until nothing is left to carry.

```csharp
public static int Add(int a, int b)
{
    while (b != 0)
    {
        int carry = (a & b) << 1;
        a ^= b;
        b = carry;
    }
    return a;
}
```

This is close to how addition works in hardware.

## Masks as small sets

An `int` can represent a set of up to 32 items, with one bit for each. Union is `|`, intersection is `&`, and counting from 0 to 2ⁿ - 1 visits every subset.

Real uses include:

- **Permissions:** `(granted & required) == required` checks that every needed permission is present. A common bug is testing `!= 0`, which accepts **any** one of them.
- **Network addresses:** an IP address belongs to a network when `(address & mask) == network`.
- **Bloom filters and bitmaps:** compact membership checks.

In C#, a `[Flags]` enum gives these bits readable names.

## Geometry basics

Geometry questions are less common. A few facts cover most of them.

### Distance

- Compare **squared** distances to avoid square roots and rounding.
- **Manhattan distance**, for movement along a grid, is `|x1 - x2| + |y1 - y2|`.

### Overlapping rectangles

It is easier to say when they do **not** overlap: one is completely to the side of, above or below the other. Turn that around:

```csharp
// Each rectangle is [left, bottom, right, top].
public static bool Overlap(int[] a, int[] b) =>
    a[0] < b[2] && b[0] < a[2] && a[1] < b[3] && b[1] < a[3];
```

This treats touching edges as not overlapping. The same test in one dimension checks two time ranges: `a.Start < b.End && b.Start < a.End`.

### Points on a line

**Question:** find the largest number of points on one straight line.

For each point, group the others by slope. Dividing gives rounding errors, so store the slope as a reduced fraction.

```csharp
public static int MaxPointsOnLine(int[][] points)
{
    int best = Math.Min(points.Length, 1);

    for (int i = 0; i < points.Length; i++)
    {
        var slopes = new Dictionary<(int, int), int>();
        for (int j = i + 1; j < points.Length; j++)
        {
            int dx = points[j][0] - points[i][0];
            int dy = points[j][1] - points[i][1];

            int a = Math.Abs(dx), b = Math.Abs(dy);
            while (b != 0) (a, b) = (b, a % b); // a is now the common divisor
            dx /= a;
            dy /= a;
            if (dx < 0 || (dx == 0 && dy < 0)) (dx, dy) = (-dx, -dy); // one form per line

            int count = slopes[(dx, dy)] = slopes.GetValueOrDefault((dx, dy)) + 1;
            best = Math.Max(best, count + 1);
        }
    }

    return best;
}
```

The code assumes all points are different.

**Cost:** O(n² log m) time, where m is the largest coordinate difference. O(n) space.

## Common mistakes

- **Missing parentheses.** In C#, `x & 1 == 0` is read as `x & (1 == 0)`, which does not compile. Write `(x & 1) == 0`.
- **Shifting too far.** For an `int`, C# uses only the lowest 5 bits of the shift, so `1 << 32` is 1, not 0. Use `1L` for larger shifts.
- **Endless loops** when shifting a negative number right.
- **Using division for slopes.**

## What to say in an interview

1. "Pairs cancel with XOR, so I need no extra memory."
2. "Is the number signed? How many bits does it have?"
3. Write a small example in binary and trace it.
4. Test 0, 1, -1, and the smallest and largest `int`.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Single Number | Easy | XOR |
| Number of 1 Bits | Easy | Removing the lowest 1 |
| Counting Bits | Easy | Reusing earlier answers |
| Reverse Bits | Easy | Shifting |
| Missing Number | Easy | XOR with indexes |
| Sum of Two Integers | Medium | Carrying |
| Single Number III | Medium | Splitting by a bit |
| Rectangle Area | Medium | Overlap |
| Max Points on a Line | Hard | Exact slopes |

Previous: [Numbers and Probability](./numbers-and-probability.md) · Back to [the section overview](./index.md)
