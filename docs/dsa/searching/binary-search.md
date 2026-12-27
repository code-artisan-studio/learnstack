---
title: Binary Search
sidebar_position: 2
---

Binary search removes half of the remaining options at every step. The idea is easy, but the boundaries are where most candidates fail. Learn one form well and use it everywhere.

## When to use it

Look for these signs in the question:

- The data is sorted, or sorted and then rotated.
- The required time is O(log n).
- There is a yes/no condition that changes **only once** across the range.

## The basic form

```csharp
public static int BinarySearch(int[] nums, int target)
{
    int low = 0, high = nums.Length - 1;

    while (low <= high)
    {
        int middle = low + (high - low) / 2;

        if (nums[middle] == target) return middle;
        if (nums[middle] < target) low = middle + 1;
        else high = middle - 1;
    }

    return -1;
}
```

**Why not `(low + high) / 2`?** The sum can overflow for very large ranges.

**Cost:** O(log n) time, O(1) space. One million items take about 20 steps.

## The form to memorize: first position that is true

Most harder questions ask for a **boundary**: the first position where something becomes true. Picture the array as a row of answers:

`false false false true true true`

```csharp
// The first index whose value is at least target, or nums.Length if there is none.
public static int LowerBound(int[] nums, int target)
{
    int low = 0, high = nums.Length;

    while (low < high)
    {
        int middle = low + (high - low) / 2;

        if (nums[middle] >= target) high = middle; // could be the answer, so keep it
        else low = middle + 1;                     // cannot be the answer
    }

    return low;
}
```

Three parts belong together:

1. `high` starts at `Length`, because the answer may be "none".
2. The loop uses `low < high`.
3. When the condition is true, use `high = middle`, not `middle - 1`.

**Why does it always end?** `middle` is always less than `high`, so every step makes the range smaller.

To reuse this form, change only the condition.

## First and last position

**Question:** find the first and last index of a value in a sorted array that may contain duplicates.

The last index is one before the first value that is **greater** than the target.

```csharp
public static int[] SearchRange(int[] nums, int target)
{
    int first = LowerBound(nums, target);
    if (first == nums.Length || nums[first] != target) return [-1, -1];

    int low = first, high = nums.Length;
    while (low < high)
    {
        int middle = low + (high - low) / 2;
        if (nums[middle] > target) high = middle;
        else low = middle + 1;
    }

    return [first, low - 1];
}
```

Finding one match and then walking outward is O(n) when every value is equal. Interviewers check for this.

## Rotated arrays

**Question:** a sorted array was rotated, such as `[4, 5, 6, 7, 0, 1, 2]`. Find a value in O(log n). All values are different.

Cut it anywhere, and **at least one half is still sorted**. Find that half, then check whether the target lies inside its range.

```csharp
public static int SearchRotated(int[] nums, int target)
{
    int low = 0, high = nums.Length - 1;

    while (low <= high)
    {
        int middle = low + (high - low) / 2;
        if (nums[middle] == target) return middle;

        if (nums[low] <= nums[middle]) // the left half is sorted
        {
            if (nums[low] <= target && target < nums[middle]) high = middle - 1;
            else low = middle + 1;
        }
        else // the right half is sorted
        {
            if (nums[middle] < target && target <= nums[high]) low = middle + 1;
            else high = middle - 1;
        }
    }

    return -1;
}
```

The `<=` in `nums[low] <= nums[middle]` covers the case where they are the same item.

**Follow-up: what if values repeat?** With `[1, 1, 1, 0, 1]`, you may not be able to tell which half is sorted. Move both ends in by one when `low`, `middle` and `high` are equal. The worst case becomes O(n).

### Finding the smallest value

Compare the middle with the **last** item. If it is larger, the smallest value must be to its right.

```csharp
public static int MinRotated(int[] nums)
{
    int low = 0, high = nums.Length - 1;

    while (low < high)
    {
        int middle = low + (high - low) / 2;
        if (nums[middle] > nums[high]) low = middle + 1;
        else high = middle;
    }

    return nums[low];
}
```

## Finding a peak

**Question:** find any item larger than its neighbors. Neighboring values are never equal, and both ends count as having a smaller neighbor outside.

The array is not sorted, yet binary search works. If the next value is larger, walking right goes uphill, and it must reach a peak before or at the end.

```csharp
public static int FindPeak(int[] nums)
{
    int low = 0, high = nums.Length - 1;

    while (low < high)
    {
        int middle = low + (high - low) / 2;
        if (nums[middle] < nums[middle + 1]) low = middle + 1;
        else high = middle;
    }

    return low;
}
```

The lesson: binary search needs a way to **safely discard half**, not necessarily sorted data.

## Searching a matrix

| Matrix | Method | Cost |
|---|---|---|
| Each row continues from the last one | Treat it as one long sorted array | O(log(rows × columns)) |
| Rows and columns are each sorted | Start at the top right corner | O(rows + columns) |

For the second type, every step from the top right removes a full row or column:

```csharp
public static bool SearchMatrix(int[][] matrix, int target)
{
    int row = 0, col = matrix[0].Length - 1;

    while (row < matrix.Length && col >= 0)
    {
        if (matrix[row][col] == target) return true;

        if (matrix[row][col] > target) col--; // the rest of this column is larger
        else row++;                           // the rest of this row is smaller
    }

    return false;
}
```

## Common mistakes

- **Mixing two forms.** `low <= high` goes with `middle - 1`. `low < high` goes with `high = middle`.
- **An endless loop** from writing `low = middle`. If you need that, round the middle up: `low + (high - low + 1) / 2`.
- **Not checking the result** of a boundary search. It may equal `Length`, or point to a different value.
- **Binary searching unsorted data** without explaining why half can be discarded.

## What to say in an interview

1. "The data is sorted, so I can remove half at each step."
2. State what `low` and `high` mean, and whether `high` is included.
3. Trace two items by hand. Boundary bugs almost always show up there.
4. Test an empty array, one item, a target smaller or larger than everything, and duplicates.

In C#, `Array.BinarySearch` returns a negative number when the value is missing. Applying `~` to it gives the position where the value would go. With duplicates, it may return any match.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Binary Search | Easy | The basic form |
| Search Insert Position | Easy | First position that is true |
| Find First and Last Position of Element in Sorted Array | Medium | Two boundaries |
| Search in Rotated Sorted Array | Medium | Which half is sorted |
| Find Minimum in Rotated Sorted Array | Medium | Comparing with the end |
| Find Peak Element | Medium | Unsorted data |
| Search a 2D Matrix II | Medium | Starting from a corner |

Next: [Binary Search on the Answer](./search-on-the-answer.md)
