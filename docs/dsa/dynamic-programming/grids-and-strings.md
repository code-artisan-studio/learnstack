---
title: DP on Grids and Strings
sidebar_position: 4
---

Some problems need two numbers to describe a state: a row and a column, or a position in each of two strings. The method is the same as before. The table simply has two dimensions.

## Grids

### Unique Paths

**Question:** how many ways are there from the top left to the bottom right, moving only right or down?

**State:** the number of ways to reach a cell. You can arrive only from above or from the left, so add those two.

```csharp
public static int UniquePaths(int rows, int cols)
{
    var ways = new int[cols];
    Array.Fill(ways, 1); // the first row has one way to each cell

    for (int row = 1; row < rows; row++)
        for (int col = 1; col < cols; col++)
            ways[col] += ways[col - 1]; // above, plus left

    return ways[cols - 1];
}
```

**How does one row replace the table?** Before the update, `ways[col]` still holds the value from the row above. `ways[col - 1]` has already been updated for this row.

There is also a direct formula, because you are choosing which of the moves go down. See [Numbers and Probability](../math/numbers-and-probability.md).

**Cost:** O(rows × cols) time, O(cols) space.

### Minimum Path Sum

**Question:** find the path with the smallest total, moving only right or down.

```csharp
public static int MinPathSum(int[][] grid)
{
    int cols = grid[0].Length;
    var best = new int[cols];

    for (int row = 0; row < grid.Length; row++)
        for (int col = 0; col < cols; col++)
        {
            int before = (row, col) switch
            {
                (0, 0) => 0,
                (0, _) => best[col - 1],
                (_, 0) => best[col],
                _ => Math.Min(best[col], best[col - 1])
            };
            best[col] = before + grid[row][col];
        }

    return best[cols - 1];
}
```

**What if you could move in all four directions?** DP no longer works, because there is no order in which every needed cell comes first. Use [Dijkstra](../graphs/weighted-paths.md). This is a favorite follow-up.

## Two strings

Most questions about two strings use this state: **the answer for the first `i` characters of A and the first `j` characters of B**. Then compare the last characters.

Adding a row and a column for empty strings makes the base cases simple.

### Longest Common Subsequence

**Question:** find the length of the longest sequence of characters found in both strings, in the same order. The characters do not need to be next to each other.

- **Last characters match:** use both, and add 1 to the answer without them.
- **They differ:** drop the last character of one string or the other, and take the better result.

```csharp
public static int LongestCommonSubsequence(string a, string b)
{
    var dp = new int[a.Length + 1, b.Length + 1];

    for (int i = 1; i <= a.Length; i++)
        for (int j = 1; j <= b.Length; j++)
            dp[i, j] = a[i - 1] == b[j - 1]
                ? dp[i - 1, j - 1] + 1
                : Math.Max(dp[i - 1, j], dp[i, j - 1]);

    return dp[a.Length, b.Length];
}
```

For `"ace"` and `"abcde"`:

| | empty | a | b | c | d | e |
|---|---|---|---|---|---|---|
| **empty** | 0 | 0 | 0 | 0 | 0 | 0 |
| **a** | 0 | 1 | 1 | 1 | 1 | 1 |
| **c** | 0 | 1 | 1 | 2 | 2 | 2 |
| **e** | 0 | 1 | 1 | 2 | 2 | 3 |

Remember that `dp[i, j]` covers `i` characters, so the last one is `a[i - 1]`.

Tools that compare files, such as `git diff`, solve a closely related problem on lines of text.

**Cost:** O(n × m) time and space. Two rows are enough if you need only the length.

### Edit Distance

**Question:** find the fewest single-character inserts, deletes or replacements that turn one word into another.

If the last characters match, nothing is needed. Otherwise, take the cheapest of three options and add 1:

| Option | Comes from |
|---|---|
| Replace | `dp[i - 1, j - 1]` |
| Delete from A | `dp[i - 1, j]` |
| Insert into A | `dp[i, j - 1]` |

```csharp
public static int EditDistance(string a, string b)
{
    var dp = new int[a.Length + 1, b.Length + 1];
    for (int i = 0; i <= a.Length; i++) dp[i, 0] = i; // delete everything
    for (int j = 0; j <= b.Length; j++) dp[0, j] = j; // insert everything

    for (int i = 1; i <= a.Length; i++)
        for (int j = 1; j <= b.Length; j++)
            dp[i, j] = a[i - 1] == b[j - 1]
                ? dp[i - 1, j - 1]
                : 1 + Math.Min(dp[i - 1, j - 1], Math.Min(dp[i - 1, j], dp[i, j - 1]));

    return dp[a.Length, b.Length];
}
```

Spell checkers use this. So do security tools that look for web addresses made to resemble a real one, such as `rnicrosoft.com`.

**Cost:** O(n × m) time and space.

## Pattern matching

**Question:** match a whole string against a pattern, where `.` matches any one character and `*` means zero or more of the item before it.

**State:** do the first `i` characters of the text match the first `j` characters of the pattern?

A `*` gives two choices:

- **Use it zero times:** ignore the `*` and the item before it.
- **Use it once more:** the last text character must match that item, and the same pattern stays available.

```csharp
public static bool IsMatch(string text, string pattern)
{
    var dp = new bool[text.Length + 1, pattern.Length + 1];
    dp[0, 0] = true;

    for (int i = 0; i <= text.Length; i++)
        for (int j = 1; j <= pattern.Length; j++)
        {
            if (pattern[j - 1] == '*')
                dp[i, j] = dp[i, j - 2]
                    || (i > 0 && Same(i, j - 1) && dp[i - 1, j]);
            else
                dp[i, j] = i > 0 && Same(i, j) && dp[i - 1, j - 1];
        }

    return dp[text.Length, pattern.Length];

    bool Same(int i, int j) => pattern[j - 1] == '.' || pattern[j - 1] == text[i - 1];
}
```

The outer loop starts at 0, because patterns such as `a*` can match an empty string. The code assumes a valid pattern, in which `*` never comes first.

**Why this matters outside interviews:** many regex engines use backtracking, and some patterns make them take exponential time. An attacker can use that to block a server, which is called ReDoS. In .NET, set a match timeout or use `RegexOptions.NonBacktracking`.

**Cost:** O(n × m) time and space.

## Palindromes

The longest palindromic **subsequence** of a string is the longest common subsequence of the string and its reverse. For palindromic **substrings**, [expanding from the center](../arrays/palindromes-and-parsing.md) is simpler.

## Common mistakes

- **Off-by-one errors** between `dp[i, j]` and `a[i - 1]`.
- **Missing base cases** for empty strings.
- **Mixing up substring and subsequence.** A substring is continuous. A subsequence may skip characters.
- **Losing the diagonal value** when using a single row. Save it before you overwrite it.

## What to say in an interview

1. "Let `dp[i, j]` be the answer for the first i and first j characters."
2. "If the last characters match, I use both. Otherwise I try each option."
3. Fill in a small table by hand. It catches most errors.
4. "I can reduce the space to one row if I do not need to rebuild the answer."

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Unique Paths II | Medium | Blocked cells |
| Minimum Path Sum | Medium | Taking the smaller side |
| Longest Common Subsequence | Medium | Two strings |
| Longest Palindromic Subsequence | Medium | Reusing a known solution |
| Edit Distance | Medium | Three options |
| Distinct Subsequences | Hard | Counting matches |
| Regular Expression Matching | Hard | Choices for `*` |

Previous: [Dynamic Programming Fundamentals](./dp-fundamentals.md) · Next: [Knapsack, Subsequences and States](./knapsack-and-states.md)
