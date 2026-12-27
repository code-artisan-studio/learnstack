---
title: Recursion and Backtracking
sidebar_position: 2
---

Backtracking tries every option in an organized way: make a choice, explore what follows, then undo it and try the next. Use it when a question asks for **all** valid answers.

## Recursion in three parts

1. **Base case:** when to stop.
2. **Smaller problem:** each call must move toward the base case.
3. **Combine:** use the smaller answer to build the larger one.

Each call uses space on the call stack, so the depth counts toward your space cost.

## The backtracking template

Almost every question here has the same shape:

```text
explore(state):
    if state is a complete answer:
        save a copy
        return
    for each option available now:
        if the option is not allowed: skip it
        make the choice
        explore(new state)
        undo the choice
```

Before coding, decide three things: what a **choice** is, what makes one **allowed**, and when an answer is **complete**.

## Subsets

**Question:** return every subset of the numbers. The input may contain duplicates, but the output must not.

Each call decides which number to add next. Passing `start` means we only look forward, so `[1, 2]` and `[2, 1]` are never both created.

```csharp
public static IList<IList<int>> Subsets(int[] nums)
{
    Array.Sort(nums); // puts equal values together
    var result = new List<IList<int>>();
    var current = new List<int>();
    Explore(0);
    return result;

    void Explore(int start)
    {
        result.Add(new List<int>(current)); // every state is a valid subset

        for (int i = start; i < nums.Length; i++)
        {
            if (i > start && nums[i] == nums[i - 1]) continue; // skip a repeat

            current.Add(nums[i]);
            Explore(i + 1);
            current.RemoveAt(current.Count - 1);
        }
    }
}
```

**How does the duplicate check work?** At one level of the search, using the second 2 would repeat everything the first 2 already covered. The condition `i > start` still allows both 2s to be used together, because they are then chosen at different levels.

**Cost:** O(n × 2ⁿ) time, since there are up to 2ⁿ subsets and copying each one costs O(n).

## Combination Sum

**Question:** find all combinations that add up to a target. Each number is positive and can be used many times.

Two changes from Subsets: pass `i` instead of `i + 1` so that a number can be reused, and stop early when the remaining amount is too small.

```csharp
public static IList<IList<int>> CombinationSum(int[] candidates, int target)
{
    Array.Sort(candidates);
    var result = new List<IList<int>>();
    var current = new List<int>();
    Explore(0, target);
    return result;

    void Explore(int start, int remaining)
    {
        if (remaining == 0)
        {
            result.Add(new List<int>(current));
            return;
        }

        for (int i = start; i < candidates.Length && candidates[i] <= remaining; i++)
        {
            current.Add(candidates[i]);
            Explore(i, remaining - candidates[i]); // i, so it can be used again
            current.RemoveAt(current.Count - 1);
        }
    }
}
```

Stopping early like this is called **pruning**. Sorting first lets the loop end at the first number that is too large.

## Permutations

**Question:** return every possible order of the numbers. All are different.

Order matters now, so each step may use any number that is not already used.

```csharp
public static IList<IList<int>> Permute(int[] nums)
{
    var result = new List<IList<int>>();
    var current = new List<int>();
    var used = new bool[nums.Length];
    Explore();
    return result;

    void Explore()
    {
        if (current.Count == nums.Length)
        {
            result.Add(new List<int>(current));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i]) continue;

            used[i] = true;
            current.Add(nums[i]);
            Explore();
            current.RemoveAt(current.Count - 1);
            used[i] = false;
        }
    }
}
```

**Cost:** O(n × n!) time.

| Question type | Loop starts at | Extra rule |
|---|---|---|
| Subsets, combinations | `start` | Next call uses `i + 1` |
| Items can be reused | `start` | Next call uses `i` |
| Permutations | 0 | Skip used items |
| Input has duplicates | As above | Sort, then skip equal neighbors |

## Word Search

**Question:** can a word be made from neighboring cells in a grid, using each cell once?

```csharp
public static bool WordExists(char[][] board, string word)
{
    for (int row = 0; row < board.Length; row++)
        for (int col = 0; col < board[0].Length; col++)
            if (Match(row, col, 0)) return true;
    return false;

    bool Match(int row, int col, int i)
    {
        if (i == word.Length) return true;
        if (row < 0 || row == board.Length || col < 0 || col == board[0].Length) return false;
        if (board[row][col] != word[i]) return false;

        board[row][col] = '#'; // in use
        bool found = Match(row + 1, col, i + 1) || Match(row - 1, col, i + 1)
                  || Match(row, col + 1, i + 1) || Match(row, col - 1, i + 1);
        board[row][col] = word[i]; // restore

        return found;
    }
}
```

**How is this different from Number of Islands?** There, a visited cell never needs another visit. Here, a cell that fails on one path may be needed on another, so it must be restored.

**Cost:** O(cells × 3ᴸ) time for a word of length L. For many words, use a [trie](../trees/tries.md).

## N-Queens

**Question:** in how many ways can n queens be placed on an n × n board so that none can attack another?

Place one queen in each row. Track the columns and diagonals in use, so that each check is O(1). Cells on the same diagonal share the same `row - col` or `row + col`.

```csharp
public static int CountQueens(int n)
{
    var columns = new HashSet<int>();
    var falling = new HashSet<int>(); // row - col
    var rising = new HashSet<int>();  // row + col
    return Place(0);

    int Place(int row)
    {
        if (row == n) return 1;

        int count = 0;
        for (int col = 0; col < n; col++)
        {
            if (columns.Contains(col) || falling.Contains(row - col) || rising.Contains(row + col))
                continue;

            columns.Add(col); falling.Add(row - col); rising.Add(row + col);
            count += Place(row + 1);
            columns.Remove(col); falling.Remove(row - col); rising.Remove(row + col);
        }
        return count;
    }
}
```

## When to switch to dynamic programming

If the question asks only **how many** ways, or for the **best** value, and the same state is reached by many paths, you are repeating work. Save each result. That is [dynamic programming](./dp-fundamentals.md).

## Common mistakes

- **Saving the list without copying it.** Every saved answer then ends up empty.
- **Forgetting to undo** a choice.
- **Removing duplicates with a set at the end.** It works, but wastes time. Skip them during the search.
- **Mixing up `i + 1` and `start + 1`** in the next call.

## What to say in an interview

1. "The question asks for all answers, so I will use backtracking."
2. "At each step I choose the next number. I stop when the total reaches the target."
3. Draw the first two levels of choices.
4. "The output itself can be exponential, so the time must be too. Pruning helps in practice."

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Subsets II | Medium | Skipping duplicates |
| Combination Sum | Medium | Reuse and pruning |
| Permutations | Medium | Tracking used items |
| Letter Combinations of a Phone Number | Medium | A different set of choices each step |
| Generate Parentheses | Medium | Deciding what is allowed |
| Palindrome Partitioning | Medium | Choosing where to cut |
| Word Search | Medium | Restoring the grid |
| N-Queens | Hard | Fast checks |

Next: [Dynamic Programming Fundamentals](./dp-fundamentals.md)
