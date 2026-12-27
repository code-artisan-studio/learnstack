---
title: Sliding Window
sidebar_position: 4
---

A sliding window tracks a continuous range of an array or string and updates it as the range moves, instead of recalculating it each time. It turns many O(n²) subarray and substring questions into O(n).

## When to use it

Look for these signs in the question:

- It asks about a **subarray** or **substring**, meaning the items are next to each other.
- It asks for the longest, the shortest, a count, or a best value of a fixed size.
- You can update the window cheaply when one item enters or leaves.

| Form | Window size | When it moves |
|---|---|---|
| **Fixed** | Given in the question | Add one item and remove one item at each step |
| **Variable, longest** | As large as possible | Shrink only while the window is **invalid** |
| **Variable, shortest** | As small as possible | Shrink while the window is still **valid** |

The last two rows are the key to this pattern. Decide which one you need before writing the loop.

## Fixed window: best sum of size k

**Question:** find the largest sum of any `k` items in a row.

Neighboring windows share all but two items. Add the new one and subtract the old one.

```csharp
public static long MaxSumOfSizeK(int[] nums, int k)
{
    if (k <= 0 || k > nums.Length)
        throw new ArgumentOutOfRangeException(nameof(k));

    long sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];

    long best = sum;
    for (int right = k; right < nums.Length; right++)
    {
        sum += nums[right] - (long)nums[right - k];
        best = Math.Max(best, sum);
    }

    return best;
}
```

**Cost:** O(n) time instead of O(n × k). O(1) space.

## Longest window: no repeated characters

**Question:** find the length of the longest substring without repeating characters.

Grow the window to the right. When the new character is already inside, shrink from the left until it is not.

```csharp
public static int LongestUnique(string s)
{
    var window = new HashSet<char>();
    int left = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        while (window.Contains(s[right]))
        {
            window.Remove(s[left]);
            left++;
        }

        window.Add(s[right]);
        best = Math.Max(best, right - left + 1);
    }

    return best;
}
```

Trace for `"abcbd"`:

| right | Character | Removed | Window | best |
|---|---|---|---|---|
| 0 | a | none | `a` | 1 |
| 1 | b | none | `ab` | 2 |
| 2 | c | none | `abc` | 3 |
| 3 | b | a, b | `cb` | 3 |
| 4 | d | none | `cbd` | 3 |

### Why a loop inside a loop is still O(n)

Interviewers often ask this. `left` only moves forward and never passes `right`. Each character is added once and removed at most once, so the inner loop runs at most n times **in total**, not n times per step.

**Cost:** O(n) time. Space is O(m), where m is the number of distinct characters in the window.

## Shortest window: sum of at least target

**Question:** given positive numbers, find the length of the shortest subarray whose sum is at least the target. Return 0 if there is none.

This time, shrink while the window is still valid, and record the answer before each shrink.

```csharp
public static int ShortestWithSum(int target, int[] nums)
{
    int left = 0, best = int.MaxValue;
    long sum = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];

        while (left <= right && sum >= target)
        {
            best = Math.Min(best, right - left + 1);
            sum -= nums[left];
            left++;
        }
    }

    return best == int.MaxValue ? 0 : best;
}
```

**Cost:** O(n) time, O(1) space.

### Why negative numbers break this

The method relies on one fact: removing an item always makes the sum smaller. A negative number breaks it.

Take `[84, -37, 32, 40, 95]` with target `167`. The answer is 3, from `32 + 40 + 95`. The code above returns 5:

1. The full array sums to 214, so length 5 is recorded.
2. Removing 84 leaves 130, which is below the target, so shrinking stops.
3. Removing -37 next would have raised the sum back to 167, but the code never looks.

When negative numbers are allowed, use prefix sums instead. For an exact sum, combine them with a [hash map](../hashing/index.md). For the shortest subarray with at least a given sum, combine them with a [monotonic deque](../stacks-queues/index.md).

## Worked problem: Minimum Window Substring

**Question:** find the shortest substring of `s` that contains every character of `t`, including repeats.

It is a shortest-window question, so shrink while the window is valid. The challenge is checking validity cheaply:

- `need` holds how many more of each character the window requires. A negative count means the window has spares.
- `missing` holds the total number of characters still required. The window is valid when it reaches 0.

```csharp
public static string MinWindow(string s, string t)
{
    if (t.Length == 0 || s.Length < t.Length) return "";

    var need = new Dictionary<char, int>();
    foreach (char c in t) need[c] = need.GetValueOrDefault(c) + 1;

    int missing = t.Length, left = 0, start = 0, best = int.MaxValue;

    for (int right = 0; right < s.Length; right++)
    {
        if (need.TryGetValue(s[right], out int count))
        {
            if (count > 0) missing--;
            need[s[right]] = count - 1;
        }

        while (missing == 0)
        {
            if (right - left + 1 < best)
            {
                best = right - left + 1;
                start = left;
            }

            if (need.TryGetValue(s[left], out int leaving))
            {
                need[s[left]] = leaving + 1;
                if (leaving == 0) missing++; // no spare, so the window is now short
            }
            left++;
        }
    }

    return best == int.MaxValue ? "" : s.Substring(start, best);
}
```

**Cost:** O(n + m) time, where n and m are the lengths of `s` and `t`. Space is O(d), where d is the number of distinct characters in `t`.

## Counting windows: exactly k

**Question:** count the subarrays that contain exactly `k` distinct values.

"Exactly k" does not work directly, because growing the window can keep it valid or break it. "At most k" does work, and it gives the answer:

`exactly(k) = atMost(k) - atMost(k - 1)`

```csharp
public static int SubarraysWithKDistinct(int[] nums, int k) =>
    AtMostKDistinct(nums, k) - AtMostKDistinct(nums, k - 1);

private static int AtMostKDistinct(int[] nums, int k)
{
    if (k <= 0) return 0;

    var counts = new Dictionary<int, int>();
    int left = 0, total = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        counts[nums[right]] = counts.GetValueOrDefault(nums[right]) + 1;

        while (counts.Count > k)
        {
            if (--counts[nums[left]] == 0) counts.Remove(nums[left]);
            left++;
        }

        total += right - left + 1; // every valid subarray that ends at right
    }

    return total;
}
```

**Cost:** O(n) time, O(k) space.

## Common mistakes

- **Using it for subsequences.** A window only covers items that are next to each other.
- **Recording the answer at the wrong time.** For the longest window, record after shrinking. For the shortest, record before each shrink.
- **Wrong window length.** With both ends included, it is `right - left + 1`.
- **Leaving zero counts in the map.** `counts.Count` is then too high, so remove the key when its count reaches zero.
- **Ignoring negative numbers.** Ask whether they are allowed before choosing this pattern for a sum question.

## What to say in an interview

1. "The question asks for a continuous range, so I will consider a sliding window."
2. "The window is valid when ..." State the rule in one sentence.
3. "I want the longest, so I shrink only while it is invalid." Or the reverse for the shortest.
4. "Each pointer only moves forward, so this is O(n)."
5. Test an empty input, a window covering the whole input, and no valid window.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Maximum Average Subarray I | Easy | Fixed window |
| Permutation in String | Medium | Fixed window with counts |
| Longest Substring Without Repeating Characters | Medium | Longest window |
| Longest Repeating Character Replacement | Medium | Defining when a window is valid |
| Minimum Size Subarray Sum | Medium | Shortest window |
| Minimum Window Substring | Hard | Tracking validity cheaply |
| Subarrays with K Different Integers | Hard | Counting with "at most k" |

Previous: [Two Pointers](./two-pointers.md) · Next: [Prefix Sums](./prefix-sums.md)
