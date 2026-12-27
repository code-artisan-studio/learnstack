---
title: Knapsack, Subsequences and States
sidebar_position: 5
---

Three more patterns cover most of the remaining dynamic programming questions: choosing items within a limit, growing a subsequence, and moving between modes.

## Knapsack: take it or leave it

You have items and a limit. For each item, decide whether to use it. The main question is whether an item can be used **once** or **many times**.

### Each item once: Partition Equal Subset Sum

**Question:** can the numbers be split into two groups with equal sums?

If the total is odd, no. Otherwise, ask whether some numbers add up to exactly half.

**State:** `reachable[s]` is true if some of the numbers so far add up to `s`.

```csharp
public static bool CanPartition(int[] nums)
{
    int total = nums.Sum();
    if (total % 2 != 0) return false;

    int target = total / 2;
    var reachable = new bool[target + 1];
    reachable[0] = true;

    foreach (int num in nums)
        for (int sum = target; sum >= num; sum--) // from high to low
            reachable[sum] |= reachable[sum - num];

    return reachable[target];
}
```

**Why loop from high to low?** `reachable[sum - num]` must still describe the numbers **before** this one. Going from low to high would already include the current number, so it could be used twice.

| Each item can be used | Direction of the sum loop |
|---|---|
| Once | High to low |
| Many times | Low to high |

This table is worth memorizing.

**Cost:** O(n × target) time, O(target) space. This depends on the **size** of the numbers, not only on how many there are, so it is called pseudo-polynomial. The general problem is NP-complete, and with very large numbers this method is not practical.

### Many uses: counting combinations

**Question (Coin Change II):** how many combinations of coins make an amount?

```csharp
public static int CountCombinations(int amount, int[] coins)
{
    var ways = new int[amount + 1];
    ways[0] = 1; // use no coins

    foreach (int coin in coins)
        for (int a = coin; a <= amount; a++)
            ways[a] += ways[a - coin];

    return ways[amount];
}
```

**The order of the loops changes the meaning:**

| Outer loop | Counts | `1 + 2` and `2 + 1` are |
|---|---|---|
| Coins | Combinations | The same |
| Amounts | Ordered sequences | Different |

Interviewers often ask what happens if you swap them.

### Another disguise: Target Sum

**Question:** put `+` or `-` before each number. How many ways reach the target?

Call the sum of the positive group P and the negative group N. Then P - N = target and P + N = total, so **P = (total + target) / 2**. The question becomes: how many subsets add up to P?

```csharp
public static int TargetSumWays(int[] nums, int target)
{
    int total = nums.Sum();
    if (Math.Abs(target) > total || (total + target) % 2 != 0) return 0;

    int goal = (total + target) / 2;
    var ways = new int[goal + 1];
    ways[0] = 1;

    foreach (int num in nums)
        for (int sum = goal; sum >= num; sum--)
            ways[sum] += ways[sum - num];

    return ways[goal];
}
```

This assumes that the numbers are not negative.

## Longest Increasing Subsequence

**Question:** find the length of the longest strictly increasing subsequence.

**Simple version:** `dp[i]` is the longest one that **ends** at item i. Look back at every smaller item. This costs O(n²).

**Fast version:** keep `tails`, where `tails[k]` is the **smallest last value** of any increasing subsequence of length `k + 1`. A smaller last value is always easier to extend.

For each number, find the first tail that is at least as large and replace it. If there is none, add the number to the end.

```csharp
public static int LongestIncreasing(int[] nums)
{
    var tails = new List<int>();

    foreach (int num in nums)
    {
        int low = 0, high = tails.Count;
        while (low < high)
        {
            int middle = low + (high - low) / 2;
            if (tails[middle] >= num) high = middle;
            else low = middle + 1;
        }

        if (low == tails.Count) tails.Add(num);
        else tails[low] = num;
    }

    return tails.Count;
}
```

Trace for `[3, 5, 6, 2, 4]`:

| Number | `tails` |
|---|---|
| 3 | 3 |
| 5 | 3, 5 |
| 6 | 3, 5, 6 |
| 2 | 2, 5, 6 |
| 4 | 2, 4, 6 |

The answer is 3. Note that `2, 4, 6` is **not** a real subsequence here. Only the length is correct.

**Cost:** O(n log n) time, O(n) space.

If equal values are allowed, search for the first tail that is **larger** instead.

## State machines: stocks with a waiting day

**Question:** buy and sell a stock as often as you like, holding at most one share. After selling, you must wait one day before buying again. Find the largest profit.

List the modes you can be in at the end of a day, and how you got there:

| Mode | Reached from |
|---|---|
| **Holding** a share | Already holding, or bought today after resting |
| Just **sold** | Holding yesterday, sold today |
| **Resting** with no share | Already resting, or sold yesterday |

```csharp
public static int MaxProfitWithCooldown(int[] prices)
{
    if (prices.Length == 0) return 0;

    int holding = -prices[0], sold = 0, resting = 0;

    foreach (int price in prices.Skip(1))
        (holding, sold, resting) = (
            Math.Max(holding, resting - price),
            holding + price,
            Math.Max(resting, sold));

    return Math.Max(sold, resting);
}
```

All three update together from yesterday's values, which is why they are assigned at the same time.

The same approach handles the other stock questions:

- **A fee for each sale:** subtract it when selling.
- **At most k trades:** keep these values for each number of trades.

Drawing the modes and arrows first makes these questions much easier. It is also a useful skill for modeling workflows in low-level design.

**Cost:** O(n) time, O(1) space.

## DP on trees

**Question (House Robber III):** houses form a tree, and you cannot rob a house and its direct child.

Return **two values** from each node: the best result if you rob it, and the best if you do not. This extends the "what does a call return?" idea from [Recursive Tree Patterns](../trees/recursive-patterns.md).

## Recognizing the pattern

| The question mentions | Pattern |
|---|---|
| A limit, and items to choose from | Knapsack |
| Coins or items that can be reused | Knapsack, low to high |
| The longest chain in order | Increasing subsequence |
| Two strings | [Two-string table](./grids-and-strings.md) |
| Rules that depend on your last action | State machine |
| Joining or splitting a range, where order matters | Interval DP |
| Up to about 20 items, and all combinations matter | Bitmask DP |

The last two are rarer. **Interval DP** solves short ranges first and builds up to longer ones, as in Burst Balloons. **Bitmask DP** uses the bits of a number to record which items are used.

## Common mistakes

- **Looping in the wrong direction** in a knapsack.
- **Reading `tails` as the real subsequence.**
- **Updating states one at a time**, so that a new value affects another on the same day.
- **Calling knapsack polynomial.** Its cost depends on the size of the limit.

## What to say in an interview

1. "This is a knapsack in disguise: can some of the numbers add up to half?"
2. "Each number is used once, so I go from high to low."
3. "There are three modes. Let me draw how they connect."
4. Test an empty input, one item, a target of zero, and an impossible target.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Partition Equal Subset Sum | Medium | Each item once |
| Coin Change II | Medium | Order of the loops |
| Target Sum | Medium | Rewriting the question |
| Longest Increasing Subsequence | Medium | Both versions |
| Best Time to Buy and Sell Stock with Cooldown | Medium | State machine |
| House Robber III | Medium | DP on a tree |
| Burst Balloons | Hard | Interval DP |

Previous: [DP on Grids and Strings](./grids-and-strings.md) · Back to [the section overview](./index.md)
