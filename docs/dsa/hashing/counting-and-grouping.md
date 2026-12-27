---
title: Counting and Grouping
sidebar_position: 3
---

Many questions become simple once you count items or put equivalent items together. The skill is choosing the right key.

## When to use it

Look for these signs in the question:

- "How many times", "most frequent", "duplicate" or "unique".
- Two inputs must contain the same items in any order.
- Items must be grouped by something they share.

## Counting: Valid Anagram

**Question:** do two strings contain exactly the same letters?

Sorting both costs O(n log n). Counting costs O(n). Add for one string and subtract for the other, and every count should end at zero.

```csharp
public static bool IsAnagram(string s, string t)
{
    if (s.Length != t.Length) return false;

    var counts = new int[26];
    for (int i = 0; i < s.Length; i++)
    {
        counts[s[i] - 'a']++;
        counts[t[i] - 'a']--;
    }

    return counts.All(count => count == 0);
}
```

This works only for `a` to `z`. For other characters, use a `Dictionary<char, int>`.

**Cost:** O(n) time. O(1) space, because the array size is fixed.

## Worked problem: Top K Frequent Elements

**Question:** return the `k` values that occur most often.

First count each value. Then there are three ways to pick the top `k`, where n is the number of items and d is the number of distinct values:

| Method | Time | When to choose it |
|---|---|---|
| Sort the counts | O(n + d log d) | Simplest to write |
| Heap of size `k` | O(n + d log k) | `k` is small, or data keeps arriving |
| Buckets by frequency | O(n) | Best time for data that fits in memory |

Buckets work because a value can occur at most n times. Use the count itself as an index:

```csharp
public static int[] TopKFrequent(int[] nums, int k)
{
    var counts = new Dictionary<int, int>();
    foreach (int num in nums)
        counts[num] = counts.GetValueOrDefault(num) + 1;

    var buckets = new List<int>?[nums.Length + 1];
    foreach (var (num, count) in counts)
        (buckets[count] ??= []).Add(num);

    var result = new List<int>(k);
    for (int count = nums.Length; count > 0 && result.Count < k; count--)
        foreach (int num in buckets[count] ?? [])
            if (result.Count < k) result.Add(num);

    return result.ToArray();
}
```

**Cost:** O(n) time, O(n) space.

Be ready to explain the heap version too, because "what if the data is a stream?" is a natural follow-up.

## Grouping: Group Anagrams

**Question:** put words that are anagrams of each other in the same group.

Find a key that is **the same for every item in a group and different for all others**. This is called a canonical key.

| Key for a word of length m | Cost | Example for `eat` |
|---|---|---|
| Sorted letters | O(m log m) | `aet` |
| Letter counts | O(m) | One `a`, one `e`, one `t` |

```csharp
public static IList<IList<string>> GroupAnagrams(string[] words)
{
    var groups = new Dictionary<string, IList<string>>();

    foreach (string word in words)
    {
        char[] letters = word.ToCharArray();
        Array.Sort(letters);
        var key = new string(letters);

        if (!groups.TryGetValue(key, out var group))
            groups[key] = group = new List<string>();

        group.Add(word);
    }

    return groups.Values.ToList();
}
```

**Cost:** O(n × m log m) time for n words of length up to m. O(n × m) space.

If you use counts as the key, put a separator between them. Without one, the counts `1, 11` and `11, 1` both become `111`.

## Grouping by position: Valid Sudoku

**Question:** does any row, column or 3 × 3 box of a partly filled board repeat a digit?

Each cell belongs to three groups. The only tricky key is the box, which is `row / 3 * 3 + col / 3`. Integer division makes this a number from 0 to 8.

```csharp
public static bool IsValidSudoku(char[][] board)
{
    var rows = new bool[9, 9];
    var cols = new bool[9, 9];
    var boxes = new bool[9, 9];

    for (int row = 0; row < 9; row++)
        for (int col = 0; col < 9; col++)
        {
            if (board[row][col] == '.') continue;

            int digit = board[row][col] - '1';
            int box = row / 3 * 3 + col / 3;

            if (rows[row, digit] || cols[col, digit] || boxes[box, digit])
                return false;

            rows[row, digit] = cols[col, digit] = boxes[box, digit] = true;
        }

    return true;
}
```

**Cost:** O(1), because the board size is fixed. For an n × n board, it is O(n²).

## Choosing a key

| Items are equivalent when they share | Key |
|---|---|
| The same letters | Sorted letters or letter counts |
| The same diagonal | `row - col` or `row + col` |
| The same remainder | `((value % k) + k) % k` |
| The same shape of repeats, as in `egg` and `add` | Position where each character first appeared |
| Several fields together | A tuple or a record |

## Common mistakes

- **Using an array as a dictionary key.** C# compares arrays by reference, so nothing ever matches. Turn it into a string or record.
- **Assuming lowercase letters.** Ask before using an array of 26.
- **Forgetting a separator** when joining several values into one key.
- **Ignoring ties.** Ask what to return when two values have the same frequency.

## What to say in an interview

1. "Order does not matter here, so counts are enough."
2. "I need a key that is identical for every item in the same group."
3. "Buckets give O(n). If `k` is small or the data is a stream, I would use a heap."

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Valid Anagram | Easy | Counting |
| Isomorphic Strings | Easy | Matching patterns |
| Group Anagrams | Medium | Designing a key |
| Top K Frequent Elements | Medium | Buckets compared with a heap |
| Valid Sudoku | Medium | Several groups at once |
| Find All Anagrams in a String | Medium | Counts with a [sliding window](../arrays/sliding-window.md) |

Previous: [Hash Table Internals](./hash-table-internals.md) · Next: [Lookup Patterns](./lookup-patterns.md)
