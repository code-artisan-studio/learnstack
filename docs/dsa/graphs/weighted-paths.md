---
title: Weighted Shortest Paths
sidebar_position: 6
---

When steps have different costs, the path with the fewest steps may not be the cheapest. The right algorithm depends on what the weights look like.

## Choosing an algorithm

| Situation | Algorithm | Time |
|---|---|---|
| All steps cost the same | [BFS](./bfs-shortest-path.md) | O(V + E) |
| Weights are only 0 or 1 | BFS with a deque | O(V + E) |
| No negative weights | **Dijkstra** | O((V + E) log V) |
| Negative weights, or a limit on the number of edges | **Bellman-Ford** | O(V × E) |
| Every pair of nodes, in a small graph | **Floyd-Warshall** | O(V³) |

Dijkstra is the one to know by heart.

## Dijkstra's algorithm

Always expand the node that is **closest to the start** among those not finished. A min-heap finds it.

**Question (Network Delay Time):** a signal starts at node `k`. How long until all `n` nodes receive it? Each entry in `times` is `[from, to, time]`.

```csharp
public static int NetworkDelay(int[][] times, int n, int k)
{
    var graph = new List<(int To, int Cost)>[n + 1]; // nodes are numbered from 1
    for (int i = 0; i <= n; i++) graph[i] = [];
    foreach (int[] t in times) graph[t[0]].Add((t[1], t[2]));

    var distance = new int[n + 1];
    Array.Fill(distance, int.MaxValue);
    distance[k] = 0;

    var heap = new PriorityQueue<int, int>();
    heap.Enqueue(k, 0);

    while (heap.TryDequeue(out int node, out int soFar))
    {
        if (soFar > distance[node]) continue; // an old, longer entry

        foreach (var (to, cost) in graph[node])
        {
            int candidate = soFar + cost;
            if (candidate >= distance[to]) continue;

            distance[to] = candidate;
            heap.Enqueue(to, candidate);
        }
    }

    int longest = distance.Skip(1).Max();
    return longest == int.MaxValue ? -1 : longest;
}
```

**Why skip old entries?** C#'s `PriorityQueue` has no simple way to lower a priority, so we add the node again with its better distance. The older entry comes out later and must be ignored.

**Why does it fail with negative weights?** Dijkstra assumes that once the closest node is removed, nothing can improve it. A negative edge found later could, and that breaks the assumption.

**Cost:** O((V + E) log V) time, O(V + E) space. The heap may hold up to E entries, but log E is at most 2 log V in a graph without repeated edges, so the bound is the same.

### Changing what "cost" means

Dijkstra also works for other measures, as long as extending a path never improves it.

**Question (Path With Minimum Effort):** cross a grid of heights. A path's effort is the **largest** single climb or drop along it. Find the smallest effort.

Replace "add the cost" with "take the maximum":

```csharp
public static int MinimumEffort(int[][] heights)
{
    int rows = heights.Length, cols = heights[0].Length;
    var effort = new int[rows, cols];
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++) effort[r, c] = int.MaxValue;
    effort[0, 0] = 0;

    var heap = new PriorityQueue<(int Row, int Col), int>();
    heap.Enqueue((0, 0), 0);
    (int, int)[] directions = [(0, 1), (1, 0), (0, -1), (-1, 0)];

    while (heap.TryDequeue(out var cell, out int soFar))
    {
        var (row, col) = cell;
        if (row == rows - 1 && col == cols - 1) return soFar;
        if (soFar > effort[row, col]) continue;

        foreach (var (dr, dc) in directions)
        {
            int r = row + dr, c = col + dc;
            if (r < 0 || r == rows || c < 0 || c == cols) continue;

            int candidate = Math.Max(soFar, Math.Abs(heights[r][c] - heights[row][col]));
            if (candidate >= effort[r, c]) continue;

            effort[r, c] = candidate;
            heap.Enqueue((r, c), candidate);
        }
    }

    return 0;
}
```

You can stop as soon as the target comes **out** of the heap. Stopping when it is first added would be wrong, because a better route may still appear.

This question also works with [binary search on the answer](../searching/search-on-the-answer.md): pick an effort, then check whether a path exists.

## Bellman-Ford

Go through **every edge** and improve distances where possible. After i rounds, you have the best costs using at most i edges. That makes it ideal for limits on the number of steps.

**Question (Cheapest Flights Within K Stops):** find the cheapest price with at most `k` stops. That means at most `k + 1` flights.

```csharp
public static int CheapestFlight(int n, int[][] flights, int from, int to, int k)
{
    const int Unreachable = int.MaxValue;
    var cost = new int[n];
    Array.Fill(cost, Unreachable);
    cost[from] = 0;

    for (int round = 0; round <= k; round++)
    {
        var next = (int[])cost.Clone(); // use only the previous round's results

        foreach (int[] f in flights)
            if (cost[f[0]] != Unreachable)
                next[f[1]] = Math.Min(next[f[1]], cost[f[0]] + f[2]);

        cost = next;
    }

    return cost[to] == Unreachable ? -1 : cost[to];
}
```

**The copy is essential.** Without it, one round could chain several flights together and break the stop limit.

**Finding a negative cycle:** in a graph with V nodes, V - 1 rounds are always enough. If one more round still improves something, a negative cycle is reachable, and there is no shortest path for the nodes it affects.

**Why not plain Dijkstra here?** It keeps only the cheapest way to reach each city. A more expensive route with fewer stops may be the one that works.

**Cost:** O(k × E) time, O(V) space.

## Floyd-Warshall

This finds the shortest path between every pair of nodes. For each middle node, ask whether going through it is shorter.

```csharp
// distance[a, b] starts as the edge cost, 0 when a equals b, or a large value.
public static void AllPairs(long[,] distance)
{
    int n = distance.GetLength(0);

    for (int middle = 0; middle < n; middle++)
        for (int a = 0; a < n; a++)
            for (int b = 0; b < n; b++)
                distance[a, b] = Math.Min(distance[a, b],
                    distance[a, middle] + distance[middle, b]);
}
```

The middle node must be the **outer** loop. For "a large value", use something like `long.MaxValue / 4`, so that adding two of them does not overflow.

It suits small graphs of up to a few hundred nodes.

## Two more to recognize

- **0-1 BFS:** when weights are only 0 or 1, use a deque. Add a node to the front for cost 0 and to the back for cost 1. This removes the need for a heap.
- **A\* search:** this is Dijkstra with a guess of the remaining distance added to the priority, such as the straight-line distance on a map. It explores fewer nodes. The result is still the shortest path if the guess is never too high.

## Common mistakes

- **Using BFS when weights differ.**
- **Marking nodes as visited when adding them** in Dijkstra. That rule is for BFS. Here, a better path may still arrive.
- **Overflow** from adding to `int.MaxValue`. Check for unreachable nodes first.
- **Mixing up stops and flights.** `k` stops means `k + 1` flights.

## What to say in an interview

1. "The weights differ and are never negative, so I will use Dijkstra."
2. "There is a limit on stops, so I will use Bellman-Ford with k + 1 rounds."
3. "A node may be in the heap more than once, so I skip old entries."
4. Test an unreachable node, one node, and a longer route that is cheaper.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Network Delay Time | Medium | Basic Dijkstra |
| Path With Minimum Effort | Medium | A different cost |
| Path with Maximum Probability | Medium | Multiplying, with a max-heap |
| Cheapest Flights Within K Stops | Medium | Limited steps |
| Find the City With the Smallest Number of Neighbors at a Threshold Distance | Medium | All pairs |
| Swim in Rising Water | Hard | Largest value on the path |

Previous: [Union-Find and Spanning Trees](./union-find.md) · Back to [Graphs](./index.md)
