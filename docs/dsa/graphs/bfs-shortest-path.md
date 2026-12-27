---
title: BFS and Shortest Paths
sidebar_position: 3
---

When every step costs the same, breadth-first search (BFS) finds the shortest path. It explores everything one step away, then two steps, and so on. The first time it reaches a node is therefore by the shortest route.

## When to use it

Look for these signs in the question:

- "Fewest moves", "minimum steps" or "shortest path", with no weights.
- Something spreads outward at the same speed.
- A puzzle that moves from one state to another.

If steps have different costs, use [Dijkstra's algorithm](./weighted-paths.md).

## Shortest path in a grid

**Question:** move from the top left to the bottom right through open cells (`0`), in all eight directions. Return the number of cells on the shortest path, or -1.

```csharp
public static int ShortestGridPath(int[][] grid)
{
    int n = grid.Length;
    if (grid[0][0] != 0 || grid[n - 1][n - 1] != 0) return -1;

    var visited = new bool[n, n];
    var queue = new Queue<(int Row, int Col)>([(0, 0)]);
    visited[0, 0] = true;

    for (int length = 1; queue.Count > 0; length++)
        for (int remaining = queue.Count; remaining > 0; remaining--)
        {
            var (row, col) = queue.Dequeue();
            if (row == n - 1 && col == n - 1) return length;

            for (int r = row - 1; r <= row + 1; r++)
                for (int c = col - 1; c <= col + 1; c++)
                {
                    if (r < 0 || r == n || c < 0 || c == n) continue;
                    if (grid[r][c] != 0 || visited[r, c]) continue;

                    visited[r, c] = true; // mark when adding, not when removing
                    queue.Enqueue((r, c));
                }
        }

    return -1;
}
```

**Mark a node as visited when you add it to the queue.** If you wait until it is removed, the same node can be added many times, which can make the search far slower.

**Cost:** O(n²) time and space for an n × n grid.

## Many starting points: Rotting Oranges

**Question:** each minute, rotten oranges (`2`) spoil fresh ones (`1`) next to them. How many minutes until none are fresh?

Running a separate search from each rotten orange is slow. Put **all** of them in the queue at the start. They then spread together, one minute per level.

```csharp
public static int MinutesToRot(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length, fresh = 0, minutes = 0;
    var queue = new Queue<(int Row, int Col)>();

    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] == 2) queue.Enqueue((r, c));
            else if (grid[r][c] == 1) fresh++;
        }

    (int, int)[] directions = [(0, 1), (1, 0), (0, -1), (-1, 0)];

    while (fresh > 0 && queue.Count > 0)
    {
        minutes++;

        for (int remaining = queue.Count; remaining > 0; remaining--)
        {
            var (row, col) = queue.Dequeue();
            foreach (var (dr, dc) in directions)
            {
                int r = row + dr, c = col + dc;
                if (r < 0 || r == rows || c < 0 || c == cols || grid[r][c] != 1) continue;

                grid[r][c] = 2;
                fresh--;
                queue.Enqueue((r, c));
            }
        }
    }

    return fresh == 0 ? minutes : -1;
}
```

Checking `fresh > 0` in the loop avoids counting one extra minute after the last orange spoils.

This idea also reverses a search. To find each cell's distance to the nearest exit, start from **all the exits** instead of from every cell.

## Hidden graphs: Word Ladder

**Question:** change one letter at a time to turn one word into another. Every step must be in the word list. How many words are in the shortest chain?

Nodes are words. An edge joins words that differ by one letter. Comparing every pair of words is slow for long lists, so generate the neighbors instead: try all 26 letters in each position.

```csharp
public static int LadderLength(string begin, string end, IList<string> wordList)
{
    var unused = new HashSet<string>(wordList);
    if (!unused.Contains(end)) return 0;

    var queue = new Queue<string>([begin]);
    unused.Remove(begin);

    for (int length = 1; queue.Count > 0; length++)
        for (int remaining = queue.Count; remaining > 0; remaining--)
        {
            string word = queue.Dequeue();
            if (word == end) return length;

            char[] letters = word.ToCharArray();
            for (int i = 0; i < letters.Length; i++)
            {
                char original = letters[i];
                for (char c = 'a'; c <= 'z'; c++)
                {
                    letters[i] = c;
                    var next = new string(letters);
                    if (unused.Remove(next)) queue.Enqueue(next);
                }
                letters[i] = original;
            }
        }

    return 0;
}
```

`HashSet.Remove` returns true only if the word was there, so it checks and marks in one step.

**Cost:** O(n × m² × 26) time for n words of length m. Building each new word costs O(m).

**Follow-up: make it faster.** Search from both ends at once and always expand the smaller side. The two searches meet in the middle, which explores far fewer words. This is called **bidirectional BFS**.

## When position is not enough

**Question:** cross a grid from corner to corner, moving in four directions. You may remove up to `k` walls. Find the fewest steps.

Being at a cell with 3 removals left is **different** from being there with none. Include everything that affects your future choices in the node: here, `(row, column, removals left)`.

```csharp
public static int ShortestWithRemovals(int[][] grid, int k)
{
    int rows = grid.Length, cols = grid[0].Length;
    var visited = new bool[rows, cols, k + 1];
    var queue = new Queue<(int Row, int Col, int Left)>([(0, 0, k)]);
    visited[0, 0, k] = true;

    (int, int)[] directions = [(0, 1), (1, 0), (0, -1), (-1, 0)];

    for (int steps = 0; queue.Count > 0; steps++)
        for (int remaining = queue.Count; remaining > 0; remaining--)
        {
            var (row, col, left) = queue.Dequeue();
            if (row == rows - 1 && col == cols - 1) return steps;

            foreach (var (dr, dc) in directions)
            {
                int r = row + dr, c = col + dc;
                if (r < 0 || r == rows || c < 0 || c == cols) continue;

                int nextLeft = left - grid[r][c]; // a wall is 1
                if (nextLeft < 0 || visited[r, c, nextLeft]) continue;

                visited[r, c, nextLeft] = true;
                queue.Enqueue((r, c, nextLeft));
            }
        }

    return -1;
}
```

**Cost:** O(rows × columns × k), which is the number of different states.

Use the same idea for keys and doors, a limited number of stops, or the direction you are facing.

## Returning the path itself

Store the previous node each time you reach a new one. When you arrive at the target, follow those links back to the start and reverse the list.

## Common mistakes

- **Using DFS for the shortest path.** It finds a path, not necessarily the shortest one.
- **Marking visited too late.**
- **Mixing up steps and cells.** A path of 5 cells has 4 steps. Ask which one is wanted.
- **Leaving information out of the state.**
- **Not checking a blocked start or end.**

## What to say in an interview

1. "Every move costs the same, so BFS gives the shortest path."
2. "The state is the cell plus the removals I have left."
3. "I process one level at a time, so the level number is the distance."
4. Test when the start is the target, when there is no path, and a grid of one cell.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Shortest Path in Binary Matrix | Medium | Basic BFS |
| Rotting Oranges | Medium | Many starting points |
| 01 Matrix | Medium | Searching from the targets |
| Open the Lock | Medium | Puzzle as a graph |
| Word Ladder | Hard | Hidden graph |
| Shortest Path in a Grid with Obstacles Elimination | Hard | Larger state |

Previous: [Graph Fundamentals](./fundamentals.md) · Next: [Topological Sort and Cycles](./topological-sort.md)
