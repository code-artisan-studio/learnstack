---
title: Dynamic Programming Fundamentals
sidebar_position: 3
---

Dynamic programming (DP) solves each small problem once and reuses the answer. It looks difficult because people try to jump straight to the final table. Build it in steps instead.

## When to use it

Look for these signs in the question:

- "How many ways", "fewest", "largest" or "is it possible".
- A choice now affects what you can do later.
- A recursive solution would solve the same small problem many times.

If the question asks for **every** answer, use [backtracking](./recursion-and-backtracking.md).

## Five questions to answer

1. **State:** what does `dp[i]` mean? Say it in one full sentence.
2. **Transition:** how do I get it from smaller states?
3. **Base case:** which states do I know already?
4. **Order:** which states must be calculated first?
5. **Answer:** which state do I return?

If you cannot say the state in one sentence, do not start coding.

## From brute force to a table: Coin Change

**Question:** find the fewest coins that make an amount. Coins can be reused. Return -1 if it is impossible.

### Step 1: write the recursion

To make an amount, try each coin last. The rest is a smaller amount:

`fewest(amount) = 1 + the smallest fewest(amount - coin) over all coins`

On its own, this is exponential, because the same amounts are solved again and again.

### Step 2: save the results

This is called **memoization**, or top-down DP.

```csharp
public static int CoinChangeMemo(int[] coins, int amount)
{
    const int Impossible = int.MaxValue;
    var known = new Dictionary<int, int>();
    int result = Fewest(amount);
    return result == Impossible ? -1 : result;

    int Fewest(int left)
    {
        if (left == 0) return 0;
        if (left < 0) return Impossible;
        if (known.TryGetValue(left, out int saved)) return saved;

        int best = Impossible;
        foreach (int coin in coins)
        {
            int rest = Fewest(left - coin);
            if (rest != Impossible) best = Math.Min(best, rest + 1);
        }

        return known[left] = best;
    }
}
```

### Step 3: fill a table

This is called **tabulation**, or bottom-up DP. `dp[a]` is the fewest coins that make the amount `a`.

```csharp
public static int CoinChange(int[] coins, int amount)
{
    var dp = new int[amount + 1];
    Array.Fill(dp, amount + 1); // larger than any real answer
    dp[0] = 0;

    for (int a = 1; a <= amount; a++)
        foreach (int coin in coins)
            if (coin <= a)
                dp[a] = Math.Min(dp[a], dp[a - coin] + 1);

    return dp[amount] > amount ? -1 : dp[amount];
}
```

Using `amount + 1` as "impossible" avoids overflow, which `int.MaxValue + 1` would cause.

**Cost:** O(amount × coins) time, O(amount) space.

| | Memoization | Table |
|---|---|---|
| Easier to write from the recursion | Yes | |
| Solves only the states it needs | Yes | |
| Safe from stack overflow | | Yes |
| Easier to reduce memory | | Yes |

In an interview, starting with memoization is perfectly good. Offer the table as an improvement.

**To calculate the cost of any DP:** multiply the number of states by the work done for each one.

## House Robber

**Question:** each house holds some money, but you cannot rob two houses next to each other. Find the most you can take.

**State:** the most money from the houses up to this one. At each house, either skip it and keep the previous best, or rob it and add the best from two houses back.

```csharp
public static int Rob(int[] houses)
{
    int twoBack = 0, oneBack = 0;

    foreach (int money in houses)
        (twoBack, oneBack) = (oneBack, Math.Max(oneBack, twoBack + money));

    return oneBack;
}
```

Only the last two states are needed, so two variables replace the whole array. **If each state depends on only a few earlier ones, keep only those.**

**Follow-up: the houses are in a circle.** The first and last are now neighbors, so you cannot take both. Solve it twice, once without the first house and once without the last, and take the better result. With only one house, return its value.

**Cost:** O(n) time, O(1) space.

## Decode Ways

**Question:** `A` is 1 and `Z` is 26. How many ways can a string of digits be decoded? `"226"` has 3: `2 2 6`, `22 6` and `2 26`.

**State:** the number of ways to decode the first `i` characters. The last letter uses either one digit or two.

```csharp
public static int NumDecodings(string s)
{
    if (s.Length == 0 || s[0] == '0') return 0;

    int twoBack = 1, oneBack = 1; // the empty prefix, then the first digit

    for (int i = 1; i < s.Length; i++)
    {
        int ways = 0;
        if (s[i] != '0') ways += oneBack; // one digit on its own

        int pair = (s[i - 1] - '0') * 10 + (s[i] - '0');
        if (pair is >= 10 and <= 26) ways += twoBack; // two digits together

        (twoBack, oneBack) = (oneBack, ways);
    }

    return oneBack;
}
```

Zeros cause most of the mistakes. A `0` cannot stand alone, and `06` is not a valid pair. Test `"10"`, `"06"` and `"100"`.

**Cost:** O(n) time, O(1) space.

## Word Break

**Question:** can a string be split into words from a dictionary?

**State:** `dp[i]` is true if the first `i` characters can be split. That holds if some earlier `dp[j]` is true and the text from `j` to `i` is a word.

```csharp
public static bool WordBreak(string s, IList<string> words)
{
    var dictionary = new HashSet<string>(words);
    int longest = words.Count == 0 ? 0 : words.Max(w => w.Length);

    var dp = new bool[s.Length + 1];
    dp[0] = true; // the empty string

    for (int i = 1; i <= s.Length; i++)
        for (int j = i - 1; j >= 0 && i - j <= longest; j--)
            if (dp[j] && dictionary.Contains(s.Substring(j, i - j)))
            {
                dp[i] = true;
                break;
            }

    return dp[s.Length];
}
```

**Why not take the longest word each time?** That is greedy, and it fails. For `"abcd"` with words `a`, `abc` and `bcd`, taking `abc` leaves `d`, but `a` and `bcd` work.

**Cost:** O(n × m²) time, where m is the longest word length. Creating and hashing each piece costs up to O(m).

## Recovering the actual choices

Interviewers may ask for the solution itself, not only its value. Either save which choice was best at each state, or walk back from the answer and check which earlier state could have produced it.

## Common mistakes

- **An unclear state.** Does `dp[i]` include item i or not? Decide and say it.
- **Wrong base case.** For counting, the empty case is usually 1 way, not 0.
- **Overflow** from adding to `int.MaxValue`.
- **A missing state.** If a decision depends on something the state does not contain, the saved answer is wrong.

## What to say in an interview

1. "Let me start with the recursion, then look for repeated work."
2. "Let `dp[a]` be the fewest coins that make the amount a."
3. "There are A states and C coins for each, so it is O(A × C)."
4. "Each state needs only the last two, so I can use O(1) space."

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Climbing Stairs | Easy | First DP |
| Min Cost Climbing Stairs | Easy | Choosing between two states |
| House Robber | Medium | Take or skip |
| House Robber II | Medium | Splitting into two cases |
| Decode Ways | Medium | Careful conditions |
| Coin Change | Medium | All three steps |
| Word Break | Medium | Looking back over many states |

Previous: [Recursion and Backtracking](./recursion-and-backtracking.md) · Next: [DP on Grids and Strings](./grids-and-strings.md)
