---
title: Sliding Window Maximum
sidebar_label: Sliding Window Maximum (239)
sidebar_position: 3
---

**Problem:** you get an array `nums` and a window size `k`. The window starts at the left end and moves one step to the right at a time. Return the maximum of every window.

[LeetCode 239](https://leetcode.com/problems/sliding-window-maximum/), Hard. The pattern is covered in [Monotonic stack and deque](../../stacks-queues/monotonic-stack.md).

```text
nums = [1,3,-1,-3,5,3,6,7], k = 3  ->  [3,3,5,5,6,7]
nums = [1], k = 1                  ->  [1]
```

## Ask first

- Is `k` always between 1 and the array length?
- Can the numbers be negative or repeated? (Yes, both.)
- Do I return the maximum values, or their positions?
- May I use extra memory proportional to `k`?

## Brute force

For each window, scan its `k` numbers and take the maximum.

- **Time:** O((n - k + 1) × k), roughly O(n × k).
- **Space:** O(1) besides the answer.

It rescans the same numbers in every window. Tell the interviewer that, because it points to the fix.

## A heap works too

Keep a max-heap of `(value, index)`. Before reading the top, remove entries whose index has left the window.

- **Time:** O(n log n), because old entries can stay in the heap until they reach the top.
- **Space:** O(n).

It is a good second answer, but the deque below is O(n).

## Key insight

When a new number arrives, any smaller number **already in the window** can never be a maximum again. The new number is larger and it stays in the window **longer**, so the smaller ones always leave first.

So keep a **deque of indices** whose values decrease from front to back. The front is always the maximum of the current window.

For each index `i`:

1. **Expire:** if the front index is `i - k` or less, it left the window. Remove it from the front.
2. **Clean:** while the value at the back is less than or equal to `nums[i]`, remove it from the back.
3. **Add:** push `i` at the back.
4. **Answer:** once `i >= k - 1`, the window is full. The maximum is `nums[front]`.

Store **indices**, not values. Expiry depends on position, and duplicate values would be ambiguous.

## Walkthrough

Trace on `[1,3,-1,-3,5,3,6,7]` with `k = 3`. The deque holds indices, and the table shows their values:

| i | number | what happens | deque (values) | answer |
|---|---|---|---|---|
| 0 | 1 | push | `[1]` | |
| 1 | 3 | 1 is not more than 3, remove it, push | `[3]` | |
| 2 | -1 | smaller, just push | `[3,-1]` | 3 |
| 3 | -3 | push | `[3,-1,-3]` | 3 |
| 4 | 5 | front (index 1) expired, remove it. Then remove -3 and -1. Push | `[5]` | 5 |
| 5 | 3 | push | `[5,3]` | 5 |
| 6 | 6 | remove 3 and 5, push | `[6]` | 6 |
| 7 | 7 | remove 6, push | `[7]` | 7 |

Result: `[3,3,5,5,6,7]`.

## Solution

```csharp
public static int[] MaxSlidingWindow(int[] nums, int k)
{
    var result = new int[nums.Length - k + 1];
    var deque = new LinkedList<int>(); // indices, values decreasing from front to back

    for (int i = 0; i < nums.Length; i++)
    {
        if (deque.Count > 0 && deque.First!.Value <= i - k)
            deque.RemoveFirst(); // left the window

        while (deque.Count > 0 && nums[deque.Last!.Value] <= nums[i])
            deque.RemoveLast(); // can never be the maximum again

        deque.AddLast(i);

        if (i >= k - 1)
            result[i - k + 1] = nums[deque.First!.Value];
    }

    return result;
}
```

The full file, with tests, is [SlidingWindowMaximum.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Arrays/SlidingWindowMaximum.cs).

## Complexity

- **Time: O(n).** Every index is added once and removed at most once.
- **Space: O(k)** for the deque, plus the output.

## Edge cases

| Case | Expected |
|---|---|
| `k = 1` | The array itself |
| `k = n` | One value: the maximum |
| Strictly decreasing, `[4,3,2,1]` | The deque grows to `k`, the front expires one by one |
| Strictly increasing, `[1,2,3,4]` | The deque holds one item at a time |
| All equal values | Works, because equal values are removed from the back |

## Say it aloud

> "For each window of size `k` I need the maximum. The brute force scans `k` numbers for every window, which is O(n times k).
>
> The key observation is this: when a new number arrives, any smaller number already in the window can never be the maximum again. The new one is bigger and it stays in the window longer.
>
> So I keep a deque of indices with decreasing values, and the front is always the window maximum. For each new index, I first remove the front if it has left the window. Then I remove from the back every index whose value is not bigger than the new one. Then I add the new index. Once I have seen `k` numbers, I record the value at the front.
>
> I store indices and not values, because I need to know when an item leaves the window. Every index is added and removed at most once, so the time is O(n), and the space is O(k). Let me test with `k = 1`, with a decreasing array, and with an increasing array."

## Common mistakes

- **Storing values** instead of indices, so you cannot tell when the front has expired.
- **Forgetting the expiry check**, so an old maximum stays forever.
- **Using `<` instead of `<=`** when cleaning the back. It still works, but duplicates stay in the deque.
- **Recording answers too early.** Only start when `i >= k - 1`.
- **Mixing up the front and the back:** old items leave from the front, smaller items leave from the back.

## Follow-ups

- **Sliding Window Median (480):** needs two heaps or a sorted structure, because the median is not monotonic.
- **Longest Subarray With Absolute Diff at Most Limit (1438):** two deques, one for the maximum and one for the minimum.
- **Sum of Subarray Minimums (907):** a monotonic stack, with the same "smaller items can never matter" idea.
