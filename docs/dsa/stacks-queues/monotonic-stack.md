---
title: Monotonic Stack and Deque
sidebar_position: 4
---

A monotonic stack keeps its items in increasing or decreasing order by removing any that break it. It finds the next larger or smaller item for every position in one pass, instead of O(n²).

## When to use it

Look for these signs in the question:

- "Next greater", "next smaller", "previous greater" or "how many days until".
- How far can each item extend before something blocks it?
- The largest or smallest value in a moving window.

## Core idea: Daily Temperatures

**Question:** for each day, how many days until a warmer one? Use 0 if there is none.

Keep a stack of days that are **still waiting** for a warmer day. When a warmer day arrives, it answers every cooler day at the top of the stack.

```csharp
public static int[] DaysUntilWarmer(int[] temperatures)
{
    var result = new int[temperatures.Length];
    var waiting = new Stack<int>(); // indexes, with temperatures never increasing

    for (int day = 0; day < temperatures.Length; day++)
    {
        while (waiting.Count > 0 && temperatures[waiting.Peek()] < temperatures[day])
        {
            int earlier = waiting.Pop();
            result[earlier] = day - earlier;
        }

        waiting.Push(day);
    }

    return result;
}
```

Trace for `[70, 72, 68, 69, 75]`:

| Day | Temperature | Answered | Still waiting |
|---|---|---|---|
| 0 | 70 | | 0 |
| 1 | 72 | day 0: 1 day | 1 |
| 2 | 68 | | 1, 2 |
| 3 | 69 | day 2: 1 day | 1, 3 |
| 4 | 75 | day 3: 1 day, day 1: 3 days | 4 |

Store **indexes**, not values. An index gives you the value and the distance.

### Why this is O(n)

Each day is pushed once and popped at most once. The inner loop therefore runs at most n times across the whole pass, not n times per day.

**Cost:** O(n) time, O(n) space.

## Choosing the direction

| You want the next... | Pop while the top is... | Stack from bottom to top |
|---|---|---|
| Greater item | Smaller than the new one | Never increasing |
| Smaller item | Larger than the new one | Never decreasing |

One pass gives you two answers for each item:

- The item that **pops** it is the next greater or smaller one.
- The item **below** it when it is pushed is the previous one.

Decide what to do with equal values, and say so. "Strictly greater" and "greater or equal" need different comparisons.

## Worked problem: Largest Rectangle in Histogram

**Question:** given bars of width 1, find the area of the largest rectangle that fits inside them.

For each bar, ask how wide a rectangle can be if this bar is the shortest one in it. It stretches left and right until it meets a shorter bar. So you need the previous and next smaller bars, which a monotonic stack finds together.

```csharp
public static int LargestRectangle(int[] heights)
{
    var rising = new Stack<int>(); // indexes of bars with rising heights
    int best = 0;

    for (int i = 0; i <= heights.Length; i++)
    {
        // A final bar of height 0 forces every remaining bar to be processed.
        int current = i == heights.Length ? 0 : heights[i];

        while (rising.Count > 0 && heights[rising.Peek()] >= current)
        {
            int height = heights[rising.Pop()];
            int leftLimit = rising.Count == 0 ? -1 : rising.Peek();
            best = Math.Max(best, height * (i - leftLimit - 1));
        }

        rising.Push(i);
    }

    return best;
}
```

When a bar is popped:

- `i` is the first shorter bar on its **right**.
- The new top of the stack is the first shorter bar on its **left**.
- Everything between them is at least as tall, so the width is `i - leftLimit - 1`.

For `[2, 1, 5, 6, 2, 3]`, the bar of height 5 is popped at index 4. Its left limit is index 1, so the width is 2 and the area is 10, which is the answer.

**What about equal heights?** The first of two equal bars is popped early and gets a width that is too small. The last one gets the full width, so the final answer is still correct.

**Cost:** O(n) time, O(n) space.

**Follow-up:** Maximal Rectangle uses this on a grid. Treat each row as the base of a histogram and run the same function for each one.

## Worked problem: Sliding Window Maximum

**Question:** return the largest value in every window of size `k`.

A heap gives O(n log n). A deque gives O(n). Keep only the items that could still become the maximum:

- If a new item is larger than one before it, the older, smaller one can **never** be the maximum again. Remove it from the back.
- If the front item has left the window, remove it from the front.

The front is then always the largest.

```csharp
public static int[] MaxInWindows(int[] nums, int k)
{
    if (k <= 0 || k > nums.Length) return [];

    var result = new int[nums.Length - k + 1];
    var candidates = new LinkedList<int>(); // indexes, with values falling

    for (int i = 0; i < nums.Length; i++)
    {
        if (candidates.First?.Value == i - k) candidates.RemoveFirst();

        while (candidates.Count > 0 && nums[candidates.Last!.Value] <= nums[i])
            candidates.RemoveLast();

        candidates.AddLast(i);

        if (i >= k - 1) result[i - k + 1] = nums[candidates.First!.Value];
    }

    return result;
}
```

Trace for `[1, 3, 2, 0, 5]` with `k = 3`:

| Index | Value | Candidate values | Window maximum |
|---|---|---|---|
| 0 | 1 | 1 | |
| 1 | 3 | 3 | |
| 2 | 2 | 3, 2 | 3 |
| 3 | 0 | 3, 2, 0 | 3 |
| 4 | 5 | 5 | 5 |

At index 4, the 3 leaves the window, and then 5 removes the rest.

**Cost:** O(n) time, O(k) space.

An array used as a [circular buffer](./fundamentals.md) is faster in practice than a linked list, because it avoids creating a node for every item.

## Trapping Rain Water: two ways

A monotonic stack can solve this by filling water in horizontal layers. [Two pointers](../arrays/two-pointers.md) solve it with O(1) space. Mention both, then write the two-pointer version unless you are asked for the other.

## Common mistakes

- **Storing values when you need distances.** Store indexes.
- **Using `<` where `<=` is needed**, or the reverse. Test with equal values.
- **Forgetting what is left on the stack.** In the histogram, those bars reach the end. The extra bar of height 0 handles them.
- **Miscounting the width.** Both limits are outside the rectangle, so subtract one.

## What to say in an interview

1. "Brute force looks ahead from every item, which is O(n²)."
2. "I will keep the items that are still waiting for an answer. Each new item answers some of them."
3. "Each item is pushed and popped at most once, so it is O(n)."
4. Test rising, falling and equal values, and a single item.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Next Greater Element I | Easy | The core pattern |
| Daily Temperatures | Medium | Distances |
| Online Stock Span | Medium | Previous greater item |
| Next Greater Element II | Medium | Circular array |
| Largest Rectangle in Histogram | Hard | Both limits at once |
| Sliding Window Maximum | Hard | Monotonic deque |
| Trapping Rain Water | Hard | Comparing two methods |

Previous: [Parsing and Simulation](./parsing-and-simulation.md) · Back to [Stacks and Queues](./index.md)
