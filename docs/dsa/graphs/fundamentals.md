---
title: Graph Fundamentals
sidebar_position: 2
---

A graph is a set of nodes joined by edges. Friends, web links, maps, build dependencies and grids are all graphs. In an interview, the first challenge is often noticing that the question is about one.

## Words to know

| Term | Meaning |
|---|---|
| **Directed** | Edges go one way, like following someone |
| **Undirected** | Edges go both ways, like a friendship |
| **Weighted** | Each edge has a cost |
| **Cycle** | A path that returns to where it started |
| **Connected component** | A group of nodes that can all reach each other |

V is the number of nodes (vertices) and E is the number of edges. State your costs using both.

## Turning a question into a graph

Before writing code, answer three questions aloud:

1. What is a **node**? A city, a grid cell, a word, or a whole situation such as "this cell with two keys".
2. What is an **edge**? What single step takes you from one node to another?
3. What am I looking for? Any path, the shortest path, groups, or an order?

## Storing a graph

| Form | Space | Is there an edge from a to b? | Best for |
|---|---|---|---|
| **Adjacency list** | O(V + E) | O(number of neighbors) | Most questions |
| **Adjacency matrix** | O(V²) | O(1) | Small or very dense graphs |
| **Objects with pointers** | O(V + E) | O(number of neighbors) | When the input is already nodes |
| **Implicit** | None | Calculated | Grids and puzzles |

Interview input is usually a list of edges, so building the adjacency list is a step worth practicing:

```csharp
public static List<int>[] BuildGraph(int nodes, int[][] edges, bool directed)
{
    var graph = new List<int>[nodes];
    for (int i = 0; i < nodes; i++) graph[i] = [];

    foreach (int[] edge in edges)
    {
        graph[edge[0]].Add(edge[1]);
        if (!directed) graph[edge[1]].Add(edge[0]);
    }

    return graph;
}
```

## Depth-first and breadth-first search

| | DFS | BFS |
|---|---|---|
| Uses | Recursion or a stack | A queue |
| Explores | One path fully, then backs up | All near nodes before far ones |
| Good for | Groups, cycles, all paths | Fewest steps |

Both cost O(V + E) time and O(V) space.

Unlike a tree, a graph can lead you back to the same node. **Always track visited nodes**, or the search may never end.

## Counting groups: Number of Islands

**Question:** a grid holds land (`1`) and water (`0`). Count the islands, joining land up, down, left and right.

Nodes are land cells. Edges join neighbors. The answer is the number of connected components: start a search at each unvisited land cell and count how many times you start.

```csharp
public static int CountIslands(char[][] grid)
{
    int count = 0;

    for (int row = 0; row < grid.Length; row++)
        for (int col = 0; col < grid[0].Length; col++)
            if (grid[row][col] == '1')
            {
                count++;
                Sink(row, col);
            }

    return count;

    void Sink(int row, int col)
    {
        if (row < 0 || row == grid.Length || col < 0 || col == grid[0].Length) return;
        if (grid[row][col] != '1') return;

        grid[row][col] = '0'; // marks the cell as visited
        Sink(row + 1, col);
        Sink(row - 1, col);
        Sink(row, col + 1);
        Sink(row, col - 1);
    }
}
```

This changes the input. Ask whether that is allowed, and otherwise use a separate `bool[,]`.

**Follow-up: what if the grid is huge?** Recursion can overflow the call stack, because one island may cover every cell. Use a queue or your own stack.

**Cost:** O(rows × columns) time. The call stack can also grow to that size.

## Copying a graph

**Question:** make a full copy of a connected graph.

Keep a map from each original node to its copy. The map also acts as the visited set, which is what stops cycles from looping forever.

```csharp
public class GraphNode(int val)
{
    public int Val = val;
    public List<GraphNode> Neighbors = [];
}

public static GraphNode? CloneGraph(GraphNode? start)
{
    var copies = new Dictionary<GraphNode, GraphNode>();
    return start == null ? null : Copy(start);

    GraphNode Copy(GraphNode node)
    {
        if (copies.TryGetValue(node, out GraphNode? existing)) return existing;

        var copy = new GraphNode(node.Val);
        copies[node] = copy; // store it before visiting neighbors

        foreach (GraphNode neighbor in node.Neighbors)
            copy.Neighbors.Add(Copy(neighbor));

        return copy;
    }
}
```

Storing the copy **before** visiting its neighbors is essential. In the other order, a cycle causes endless recursion.

## Two groups: Is Graph Bipartite?

**Question:** can you split the nodes into two groups so that every edge joins different groups?

Color the first node, give its neighbors the other color, and continue. If two neighbors ever share a color, it is impossible.

```csharp
public static bool IsBipartite(List<int>[] graph)
{
    var color = new int[graph.Length]; // 0 = none, 1 and -1 are the two groups

    for (int start = 0; start < graph.Length; start++)
    {
        if (color[start] != 0) continue;

        color[start] = 1;
        var queue = new Queue<int>([start]);

        while (queue.TryDequeue(out int node))
            foreach (int next in graph[node])
            {
                if (color[next] == color[node]) return false;
                if (color[next] != 0) continue;

                color[next] = -color[node];
                queue.Enqueue(next);
            }
    }

    return true;
}
```

The outer loop matters, because a graph may have several separate parts. Forgetting it is a common mistake in many graph questions.

A graph is bipartite exactly when it has no cycle with an odd number of edges.

## Common mistakes

- **No visited set.**
- **Starting from only one node** when the graph may not be connected.
- **Adding only one direction** for an undirected edge.
- **Forgetting nodes with no edges.** Build the list from the number of nodes, not from the edges.

## What to say in an interview

1. "I will treat each cell as a node, with edges to its four neighbors."
2. "Is it directed? Can it have cycles, or separate parts?"
3. "I need groups, not shortest paths, so DFS is enough."
4. Test an empty graph, one node, separate parts and a cycle.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Flood Fill | Easy | Basic grid search |
| Number of Islands | Medium | Counting groups |
| Max Area of Island | Medium | Returning a size |
| Clone Graph | Medium | Map as visited set |
| Pacific Atlantic Water Flow | Medium | Searching backward from the edges |
| Is Graph Bipartite? | Medium | Two colors |

Next: [Breadth-First Search and Shortest Paths](./bfs-shortest-path.md)
