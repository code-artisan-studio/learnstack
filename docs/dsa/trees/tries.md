---
title: Tries
sidebar_position: 6
---

A trie, also called a prefix tree, stores words one character at a time. Words that start the same way share the same path, which makes prefix searches fast.

## When to use it

Look for these signs in the question:

- "Starts with", autocomplete or longest matching prefix.
- Searching for many words at once in the same text or grid.
- Matching with wildcards.

If you need only exact matches, a hash set is simpler and usually faster.

## How it works

The words `car`, `cat` and `dog` make this trie. A star marks the end of a word:

```text
      root
      /  \
     c    d
     |    |
     a    o
    / \   |
   r*  t* g*
```

| Operation | Trie | Hash set |
|---|---|---|
| Find a word of length m | O(m) | O(m) on average |
| Is there a word with this prefix? | O(m) | O(total characters), checking every word |
| List words with this prefix | O(m) plus the output | O(total characters) |

The cost does not depend on how many words are stored.

## Implementation

```csharp
public class Trie
{
    private class Node
    {
        public readonly Dictionary<char, Node> Children = [];
        public bool IsWord;
    }

    private readonly Node _root = new();

    public void Insert(string word)
    {
        Node node = _root;
        foreach (char c in word)
        {
            if (!node.Children.TryGetValue(c, out Node? next))
                node.Children[c] = next = new Node();
            node = next;
        }
        node.IsWord = true;
    }

    public bool Search(string word) => Find(word)?.IsWord == true;

    public bool StartsWith(string prefix) => Find(prefix) != null;

    private Node? Find(string text)
    {
        Node? node = _root;
        foreach (char c in text)
            if (!node.Children.TryGetValue(c, out node)) return null;
        return node;
    }
}
```

**Why `IsWord`?** After inserting only `card`, the path for `car` exists but is not a stored word. Without the flag, `Search` and `StartsWith` would give the same answer.

### Dictionary or array?

| Children stored in | Strength | Weakness |
|---|---|---|
| `Dictionary<char, Node>` | Handles any character, and uses memory only for children that exist | Slower lookups |
| `Node[26]` | Very fast | Wastes space, and handles only `a` to `z` |

## Wildcards

**Question:** support searches where `.` matches any single character.

A normal character follows one path. A `.` must try every child, so use recursion.

```csharp
public class WordDictionary
{
    private class Node
    {
        public readonly Dictionary<char, Node> Children = [];
        public bool IsWord;
    }

    private readonly Node _root = new();

    public void AddWord(string word)
    {
        Node node = _root;
        foreach (char c in word)
        {
            if (!node.Children.TryGetValue(c, out Node? next))
                node.Children[c] = next = new Node();
            node = next;
        }
        node.IsWord = true;
    }

    public bool Search(string pattern)
    {
        return Match(_root, 0);

        bool Match(Node node, int i)
        {
            if (i == pattern.Length) return node.IsWord;

            if (pattern[i] == '.')
                return node.Children.Values.Any(child => Match(child, i + 1));

            return node.Children.TryGetValue(pattern[i], out Node? next)
                && Match(next, i + 1);
        }
    }
}
```

**Cost:** O(m) with no wildcards. A pattern made only of dots may visit every node.

## Worked problem: Word Search II

**Question:** given a grid of letters and a list of words, find every word that can be made from neighboring cells. A cell can be used once per word.

Searching the grid separately for each word repeats a lot of work. Put all the words in a trie and search once. If the current path is not a prefix of any word, stop immediately.

```csharp
public class WordNode
{
    public readonly Dictionary<char, WordNode> Children = [];
    public string? Word; // set where a word ends
}

public static IList<string> FindWords(char[][] board, string[] words)
{
    var root = new WordNode();
    foreach (string word in words)
    {
        WordNode node = root;
        foreach (char c in word)
        {
            if (!node.Children.TryGetValue(c, out WordNode? next))
                node.Children[c] = next = new WordNode();
            node = next;
        }
        node.Word = word;
    }

    var found = new List<string>();
    for (int row = 0; row < board.Length; row++)
        for (int col = 0; col < board[0].Length; col++)
            Visit(row, col, root);
    return found;

    void Visit(int row, int col, WordNode parent)
    {
        if (row < 0 || row == board.Length || col < 0 || col == board[0].Length) return;

        char letter = board[row][col];
        if (!parent.Children.TryGetValue(letter, out WordNode? node)) return;

        if (node.Word != null)
        {
            found.Add(node.Word);
            node.Word = null; // do not report it twice
        }

        board[row][col] = '#'; // mark as used on this path
        Visit(row + 1, col, node);
        Visit(row - 1, col, node);
        Visit(row, col + 1, node);
        Visit(row, col - 1, node);
        board[row][col] = letter; // restore

        if (node.Children.Count == 0) parent.Children.Remove(letter);
    }
}
```

Three details make this a strong answer:

1. **The trie stops dead ends early.**
2. **Clearing `Word`** avoids duplicates without needing a set.
3. **Removing finished branches** on the last line means the search never walks a path whose words have all been found.

**Cost:** O(cells × 4 × 3^(L - 1)) time in the worst case, where L is the longest word. After the first step, one of the four directions is always the cell you came from. The trie uses space for the total number of characters.

## Design follow-up: autocomplete

**How would you return the 5 most popular words for a prefix?**

- **Simple:** find the prefix node, visit everything below it, and keep the best 5 in a [heap](./heaps.md). This is slow for short prefixes, which match a huge number of words.
- **Fast:** store the best 5 at every node. Reads are instant, but memory use grows and updates are more expensive.
- **At scale:** calculate the results in the background from search logs, cache the most common prefixes, and split the data by prefix. Accept that the results may be a little out of date.

Other real uses include routing network addresses by longest prefix, spell checking and blocklists.

## Common mistakes

- **Forgetting the end-of-word flag.**
- **Not restoring the grid cell** after visiting it.
- **Removing children while looping over them.** The code above removes a branch only after its visit is finished.
- **Using a trie when a hash set is enough.** It uses more memory and more code.

## What to say in an interview

1. "I need prefix searches, which a hash set cannot do well."
2. "Lookup depends on the word's length, not on how many words there are."
3. "Is the input only lowercase letters? That decides how I store children."
4. Test a word that is a prefix of another, an empty string, and repeated words.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Longest Common Prefix | Easy | Deciding that you do not need a trie |
| Implement Trie (Prefix Tree) | Medium | The basic structure |
| Design Add and Search Words Data Structure | Medium | Wildcards |
| Replace Words | Medium | Shortest matching prefix |
| Search Suggestions System | Medium | Autocomplete |
| Word Search II | Hard | Trie with backtracking |

Previous: [Heaps](./heaps.md) · Next: [Building and Serializing Trees](./construction-and-serialization.md)
