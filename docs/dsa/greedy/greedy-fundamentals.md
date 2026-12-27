---
title: Greedy Fundamentals
sidebar_position: 2
---

A greedy algorithm makes the best choice available now and never goes back. When it works, it is short and fast. When it does not, it gives wrong answers that look right, so you must be able to say **why** it works.

## When it works

A greedy solution needs two things:

1. **A safe local choice.** Some best answer includes the choice you are about to make.
2. **The same problem remains.** After the choice, what is left is a smaller version of the same question.

## A warning example

**Question:** make an amount using the fewest coins.

"Always take the largest coin" works for 1, 5, 10 and 25. With coins 1, 3 and 4 and an amount of 6:

| Method | Coins | Count |
|---|---|---|
| Greedy | 4 + 1 + 1 | 3 |
| Best | 3 + 3 | 2 |

So Coin Change needs [dynamic programming](../dynamic-programming/dp-fundamentals.md). Before trusting a greedy idea, spend a minute **looking for a small example that breaks it**. Interviewers like to see this.

## How to argue that it is safe

You do not need a formal proof. Use one of these short arguments:

- **Exchange:** "Take any best answer that chose differently. I can swap in my choice without making it worse."
- **Stay ahead:** "After every step, my solution is at least as far along as any other."

## Jump Game

**Question:** each number is the longest jump you can make from that position. Can you reach the end?

Trying every jump is slow. You need to track only the **furthest position reachable so far**.

```csharp
public static bool CanReachEnd(int[] nums)
{
    int furthest = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        if (i > furthest) return false; // this position cannot be reached
        furthest = Math.Max(furthest, i + nums[i]);
    }

    return true;
}
```

**Why it is safe:** if you can reach position i, you can also reach everything before it. So one number describes all your options.

### Jump Game II: fewest jumps

Treat positions like levels in a [BFS](../graphs/bfs-shortest-path.md). One jump covers a range. The furthest point reachable from anywhere in that range is where the next one ends.

```csharp
public static int MinJumps(int[] nums)
{
    int jumps = 0, rangeEnd = 0, furthest = 0;

    for (int i = 0; i < nums.Length - 1; i++)
    {
        furthest = Math.Max(furthest, i + nums[i]);

        if (i == rangeEnd) // this range is finished, so a jump is needed
        {
            jumps++;
            rangeEnd = furthest;
        }
    }

    return jumps;
}
```

The loop stops before the last position. Otherwise it may count a jump you do not need. The question guarantees that the end can be reached.

**Cost for both:** O(n) time, O(1) space.

## Gas Station

**Question:** stations are in a circle. Station i gives `gas[i]`, and driving to the next one uses `cost[i]`. Find a starting station that lets you complete the circle, or return -1.

```csharp
public static int StartingStation(int[] gas, int[] cost)
{
    int total = 0, tank = 0, start = 0;

    for (int i = 0; i < gas.Length; i++)
    {
        int gain = gas[i] - cost[i];
        total += gain;
        tank += gain;

        if (tank < 0) // cannot get past station i from this start
        {
            start = i + 1;
            tank = 0;
        }
    }

    return total >= 0 ? start : -1;
}
```

Two ideas make this work:

1. **If the total is negative, no start can work.** If it is zero or more, some start does.
2. **If you run out between `start` and i, no station in between works either.** You arrived at each of those with zero or more in the tank, so starting there with an empty tank can only be worse.

The second idea lets you skip ahead, turning O(n²) into O(n).

**Cost:** O(n) time, O(1) space.

## Partition Labels

**Question:** split a string into as many parts as possible, so that each letter appears in only one part. Return the part lengths.

A part must reach at least to the **last** appearance of every letter in it.

```csharp
public static IList<int> PartitionLabels(string s)
{
    var last = new int[26];
    for (int i = 0; i < s.Length; i++) last[s[i] - 'a'] = i;

    var parts = new List<int>();
    int start = 0, end = 0;

    for (int i = 0; i < s.Length; i++)
    {
        end = Math.Max(end, last[s[i] - 'a']);
        if (i != end) continue;

        parts.Add(end - start + 1);
        start = i + 1;
    }

    return parts;
}
```

**Why it is safe:** cutting as early as allowed leaves the most text for later parts.

**Cost:** O(n) time, O(1) extra space.

## Candy: two passes

**Question:** children stand in a line with ratings. Each gets at least one candy, and a child with a higher rating than a neighbor must get more than that neighbor. Find the smallest total.

Handling both neighbors at once is confusing. Handle one side at a time.

```csharp
public static int MinCandies(int[] ratings)
{
    var candies = new int[ratings.Length];
    Array.Fill(candies, 1);

    for (int i = 1; i < ratings.Length; i++) // compare with the left
        if (ratings[i] > ratings[i - 1])
            candies[i] = candies[i - 1] + 1;

    for (int i = ratings.Length - 2; i >= 0; i--) // compare with the right
        if (ratings[i] > ratings[i + 1])
            candies[i] = Math.Max(candies[i], candies[i + 1] + 1);

    return candies.Sum();
}
```

The `Math.Max` in the second pass keeps the first rule true while adding the second.

**Cost:** O(n) time, O(n) space.

## Greedy, DP or backtracking?

| Situation | Use |
|---|---|
| One choice is always safe, and you can explain why | Greedy |
| You must compare several choices, and subproblems repeat | [Dynamic programming](../dynamic-programming/dp-fundamentals.md) |
| You need **every** valid answer | [Backtracking](../dynamic-programming/recursion-and-backtracking.md) |

If you cannot justify a greedy choice within a few minutes, move to dynamic programming.

## Common mistakes

- **Trusting an idea because the given examples pass.**
- **Sorting by the wrong thing.** See [Intervals and Heaps](./intervals-and-heaps.md).
- **Counting one jump too many** by including the last position.
- **Skipping the total check** in Gas Station.

## What to say in an interview

1. "My first idea is greedy. Let me look for an example that breaks it."
2. "This choice is safe, because any better answer could be changed to include it."
3. "It is one pass, so O(n)."
4. Test one item, all equal values, and values that rise or fall steadily.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Assign Cookies | Easy | A simple safe choice |
| Best Time to Buy and Sell Stock II | Medium | Add up every gain |
| Jump Game | Medium | Furthest reach |
| Jump Game II | Medium | Ranges as levels |
| Gas Station | Medium | Skipping starts |
| Partition Labels | Medium | Last appearance |
| Candy | Hard | Two passes |

Next: [Intervals and Heaps](./intervals-and-heaps.md)
