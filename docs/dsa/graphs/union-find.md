---
title: Union-Find and Spanning Trees
sidebar_position: 5
---

Union-find, also called a disjoint set, answers one question very quickly: are these two items in the same group? It can also join two groups at any time.

## When to use it

Look for these signs in the question:

- Edges arrive one at a time, and you need groups after each one.
- "Are these connected?" is asked many times.
- Find the edge that creates a cycle in an undirected graph.
- Merge records that share something.

If the graph never changes and you need the groups only once, DFS is just as good. Union-find cannot remove a connection.

## How it works

Each group is a small tree, and its root is the group's name. Two items are in the same group if they have the same root.

Two improvements keep the trees almost flat:

- **Path compression:** while finding a root, point nodes closer to it.
- **Union by size:** attach the smaller tree under the larger one.

```csharp
public class UnionFind
{
    private readonly int[] _parent;
    private readonly int[] _size;

    public int Groups { get; private set; }

    public UnionFind(int count)
    {
        _parent = Enumerable.Range(0, count).ToArray(); // each item is its own root
        _size = Enumerable.Repeat(1, count).ToArray();
        Groups = count;
    }

    public int Find(int x)
    {
        while (_parent[x] != x)
        {
            _parent[x] = _parent[_parent[x]]; // skip a level
            x = _parent[x];
        }
        return x;
    }

    // Returns false if they were already in the same group.
    public bool Union(int a, int b)
    {
        int rootA = Find(a), rootB = Find(b);
        if (rootA == rootB) return false;

        if (_size[rootA] < _size[rootB]) (rootA, rootB) = (rootB, rootA);
        _parent[rootB] = rootA;
        _size[rootA] += _size[rootB];
        Groups--;
        return true;
    }
}
```

**Cost:** with both improvements, each operation is O(α(n)) amortized. The function α grows so slowly that it is below 5 for any realistic size. In an interview, say "effectively constant".

Learn to write this class from memory. It takes about three minutes and solves many questions.

## Extra edge: Redundant Connection

**Question:** a tree had one extra edge added. Return the edge that can be removed. If there are several, return the last one in the list.

Add edges one by one. The first one that joins two nodes **already in the same group** closes the cycle. There is only one cycle, so this is also the last edge of it in the list.

```csharp
public static int[] RedundantConnection(int[][] edges)
{
    var groups = new UnionFind(edges.Length + 1); // nodes are numbered from 1

    foreach (int[] edge in edges)
        if (!groups.Union(edge[0], edge[1])) return edge;

    return [];
}
```

**The same tool, other questions:**

| Question | How |
|---|---|
| Number of connected components | Read `Groups` at the end |
| Is this graph a tree? | Exactly n - 1 edges, and no `Union` returns false |
| Earliest time everyone is connected | Sort by time, and stop when `Groups` is 1 |

## Merging records: Accounts Merge

**Question:** each account has a name and several emails. Accounts that share any email belong to the same person. Merge them.

Give each account a number. When an email has been seen before, join the two accounts. Then collect the emails by root.

```csharp
public static IList<IList<string>> MergeAccounts(IList<IList<string>> accounts)
{
    var groups = new UnionFind(accounts.Count);
    var owner = new Dictionary<string, int>(); // email -> first account seen

    for (int i = 0; i < accounts.Count; i++)
        foreach (string email in accounts[i].Skip(1))
            if (!owner.TryAdd(email, i)) groups.Union(i, owner[email]);

    return owner
        .GroupBy(pair => groups.Find(pair.Value), pair => pair.Key)
        .Select(group => (IList<string>)
            [accounts[group.Key][0], .. group.Order(StringComparer.Ordinal)])
        .ToList();
}
```

Joining is **indirect**: A shares an email with B, and B with C, so all three merge even if A and C share nothing. Union-find handles that without extra work.

This is close to a real problem called identity resolution. There, wrong merges are dangerous, because they can show one person's data to another. Mention that you would require verified emails.

**Cost:** O(n log n) time for n emails, because the output is sorted.

## Minimum spanning tree

**Question:** connect all points at the lowest total cost.

A **spanning tree** joins every node with exactly V - 1 edges and no cycles. The minimum one has the lowest total weight.

### Kruskal's algorithm

Sort the edges by cost. Take each one that joins two different groups, and skip the rest.

```csharp
public static int MinCostToConnect(int[][] points)
{
    var edges = new List<(int Cost, int A, int B)>();
    for (int a = 0; a < points.Length; a++)
        for (int b = a + 1; b < points.Length; b++)
        {
            int cost = Math.Abs(points[a][0] - points[b][0])
                     + Math.Abs(points[a][1] - points[b][1]);
            edges.Add((cost, a, b));
        }
    edges.Sort();

    var groups = new UnionFind(points.Length);
    int total = 0;

    foreach (var (cost, a, b) in edges)
        if (groups.Union(a, b)) total += cost;

    return total;
}
```

**Why is taking the cheapest edge safe?** Consider the two groups it would join. Some edge must connect that group to the rest, and no available one is cheaper. This is a [greedy](../greedy/greedy-fundamentals.md) choice that can be proved correct.

### Prim's algorithm

Start from any node. Repeatedly add the cheapest edge from the tree to a node outside it, using a heap.

| | Kruskal | Prim |
|---|---|---|
| Works with | A sorted list of edges | A heap and an adjacency list |
| Time | O(E log E) | O(E log V) |
| Better for | Sparse graphs, or edges already sorted | Dense graphs, using the O(V²) version without a heap |

## Common mistakes

- **Comparing parents instead of roots.** Always use `Find`.
- **Joining the nodes** instead of their roots.
- **Wrong array size** when nodes are numbered from 1.
- **Using it for directed graphs.** It ignores direction, so use a [topological sort](./topological-sort.md) for those cycles.

## What to say in an interview

1. "I only need to know whether two items are connected, so union-find fits."
2. "With path compression and union by size, each operation is effectively constant."
3. "If connections could also be removed, I would need a different approach."
4. Test one item, no edges, repeated edges and everything already connected.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Number of Provinces | Medium | Counting groups |
| Redundant Connection | Medium | Finding a cycle |
| Graph Valid Tree | Medium | Edges and cycles together |
| Accounts Merge | Medium | Merging records |
| Min Cost to Connect All Points | Medium | Spanning tree |
| Number of Islands II | Hard | Groups that change over time |

Previous: [Topological Sort and Cycles](./topological-sort.md) · Next: [Weighted Shortest Paths](./weighted-paths.md)
