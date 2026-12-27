---
title: Array and String Fundamentals
sidebar_position: 2
---

An array stores items side by side in memory. That one fact explains its strengths, its weaknesses and most of the follow-up questions you will get about it.

## How arrays work

Because every item has the same size, the address of any item can be calculated directly:

`address = start + index × item size`

| Operation | Cost | Reason |
|---|---|---|
| Read or write by index | O(1) | The address is calculated, not searched for |
| Search an unsorted array | O(n) | Every item may need checking |
| Insert or delete at the end | O(1) amortized in a dynamic array | There is usually spare room |
| Insert or delete elsewhere | O(n) | Later items must shift |

Arrays are also fast in practice. The processor loads nearby memory together, so reading items in order rarely has to wait. This is called **cache locality**, and it is why scanning an array usually beats scanning a linked list of the same length.

## Dynamic arrays

A plain array has a fixed length. A dynamic array, such as `List<T>` in C#, grows by moving to a larger array when it is full.

```csharp
public class DynamicArray
{
    private int[] _items = new int[4];

    public int Count { get; private set; }

    public int this[int index] =>
        index >= 0 && index < Count
            ? _items[index]
            : throw new ArgumentOutOfRangeException(nameof(index));

    public void Add(int value)
    {
        if (Count == _items.Length)
        {
            var larger = new int[_items.Length * 2];
            Array.Copy(_items, larger, Count);
            _items = larger;
        }

        _items[Count] = value;
        Count++;
    }
}
```

### Why adding is O(1) amortized

A single `Add` can cost O(n) when it triggers a copy. But capacity doubles each time, so copies become rare. Adding n items copies fewer than 2n items in total, which averages out to O(1) each.

Growing by a fixed amount, such as 10 slots, would not work. Copies would happen regularly, and adding n items would cost O(n²).

If you know the final size, set the capacity up front to avoid the copies.

## Strings are immutable

In C#, Java and Python, a string cannot be changed after it is created. Each `+=` builds a new string and copies the old one.

Building a string of n characters with `+=` in a loop therefore costs O(n²). Use a `StringBuilder`, which works like a dynamic array of characters:

```csharp
public static string RepeatEach(string s, int times)
{
    var result = new StringBuilder(s.Length * times);

    foreach (char c in s)
        result.Append(c, times);

    return result.ToString();
}
```

To edit characters in place, convert the string with `ToCharArray()`. That copy costs O(n) space, so mention it when you state your solution's cost.

## Worked problem: Rotate Array

**Question:** move every item `k` places to the right, in place. Items that fall off the end return at the start.

Copying into a new array is easy but uses O(n) space. Three reversals avoid it:

| Step | Array, for `k = 3` |
|---|---|
| Start | `1 2 3 4 5 6 7` |
| Reverse everything | `7 6 5 4 3 2 1` |
| Reverse the first 3 | `5 6 7 4 3 2 1` |
| Reverse the rest | `5 6 7 1 2 3 4` |

```csharp
public static void Rotate(int[] nums, int k)
{
    if (nums.Length == 0) return;
    k %= nums.Length; // k may be larger than the array

    Array.Reverse(nums);
    Array.Reverse(nums, 0, k);
    Array.Reverse(nums, k, nums.Length - k);
}
```

**Why it works:** the first reversal puts the last `k` items at the front, but backward. Reversing each part restores its order.

**Cost:** O(n) time, O(1) space.

The interviewer may ask you to write the reversal yourself. It is a [two-pointer](./two-pointers.md) swap from both ends.

## Worked problem: Merge Sorted Array

**Question:** `a` has room at the end for all of `b`. Merge the two sorted arrays into `a`.

Merging from the front would overwrite values in `a` that are still needed. The free space is at the back, so fill from there.

```csharp
public static void MergeInto(int[] a, int countA, int[] b, int countB)
{
    int i = countA - 1, j = countB - 1, write = countA + countB - 1;

    while (j >= 0)
    {
        if (i >= 0 && a[i] > b[j]) a[write--] = a[i--];
        else a[write--] = b[j--];
    }
}
```

The loop ends when `b` is empty, because anything left in `a` is already in place.

**Cost:** O(n + m) time, O(1) space.

## Common mistakes

- **Off-by-one errors.** The last index is `Length - 1`. Check the first and last step of every loop.
- **Removing items while looping forward.** Later items shift and one gets skipped. Loop backward, or use a write pointer.
- **Forgetting `k %= n`.** Rotation counts can be larger than the array.
- **Ignoring hidden costs.** `Substring`, `Contains`, `Insert` and `RemoveAt` can each cost O(n). Inside a loop, that becomes O(n²).
- **Assuming the character set.** Ask whether the input is only lowercase letters, ASCII or full Unicode. In C#, some characters, such as emoji, use two or more `char` values.

## What to say in an interview

1. "May I change the input, or should I return a new array?"
2. "Is it sorted? Can it have duplicates, or be empty?"
3. State the simple version that uses extra space, then offer the in-place version.
4. Test an empty array, one item, and items that are all equal.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Remove Element | Easy | Writing in place |
| Merge Sorted Array | Easy | Filling from the back |
| Plus One | Easy | Carrying, and growing the array |
| Rotate Array | Medium | Three reversals |
| Reverse Words in a String | Medium | String building and spaces |

Next: [Two Pointers](./two-pointers.md)
