---
title: Topological Sort and Cycles
sidebar_position: 4
---

A topological sort puts tasks in an order where everything a task depends on comes first. It is how build tools, package managers and spreadsheets decide what to do next.

## When to use it

Look for these signs in the question:

- "Before", "after", "depends on" or "prerequisite".
- Find a valid order, or decide whether one exists.
- Find the shortest total time when tasks can run in parallel.

An order exists only if the directed graph has **no cycle**. If A needs B and B needs A, neither can start. A directed graph with no cycles is called a **DAG** (directed acyclic graph).

## Kahn's algorithm

A node's **in-degree** is the number of unfinished tasks it is waiting for.

1. Count the in-degree of every node.
2. Put every node with an in-degree of 0 in a queue. They can start now.
3. Take one, add it to the order, and lower the in-degree of each node that depends on it.
4. When a node reaches 0, add it to the queue.
5. If some nodes are never processed, the graph has a cycle.

**Question (Course Schedule II):** each pair `[a, b]` means course `b` must come before course `a`. Return a valid order, or an empty list if there is none.

```csharp
public static int[] CourseOrder(int courses, int[][] prerequisites)
{
    var unlocks = new List<int>[courses];
    for (int i = 0; i < courses; i++) unlocks[i] = [];
    var waitingFor = new int[courses];

    foreach (int[] pair in prerequisites)
    {
        unlocks[pair[1]].Add(pair[0]);
        waitingFor[pair[0]]++;
    }

    var ready = new Queue<int>();
    for (int i = 0; i < courses; i++)
        if (waitingFor[i] == 0) ready.Enqueue(i);

    var order = new List<int>(courses);
    while (ready.TryDequeue(out int course))
    {
        order.Add(course);
        foreach (int next in unlocks[course])
            if (--waitingFor[next] == 0) ready.Enqueue(next);
    }

    return order.Count == courses ? order.ToArray() : [];
}
```

For Course Schedule, which only asks whether it is possible, return `order.Count == courses`.

**Check the direction of the pair carefully.** Reading `[a, b]` the wrong way round is the most common mistake here. Say aloud: "b unlocks a".

**Cost:** O(V + E) time and space.

### Useful variations

| Need | Change |
|---|---|
| The smallest order alphabetically or by number | Use a [min-heap](../trees/heaps.md) in place of the queue |
| Is there only one valid order? | Yes, if the queue never holds more than one item |
| Fewest rounds, with unlimited parallel work | Process one level at a time and count the levels |
| Shortest total time, with task lengths | Track the latest finish time among each task's dependencies |

## Finding cycles with DFS

Another method gives each node one of three states:

- **New:** not visited yet.
- **Active:** on the current path.
- **Done:** fully explored, with no cycle found.

Reaching an **active** node means you have come back to your own path, which is a cycle. Reaching a **done** node is fine.

```csharp
public static bool HasDirectedCycle(List<int>[] graph)
{
    var state = new int[graph.Length]; // 0 = new, 1 = active, 2 = done

    for (int node = 0; node < graph.Length; node++)
        if (Visit(node)) return true;
    return false;

    bool Visit(int node)
    {
        if (state[node] == 1) return true;
        if (state[node] == 2) return false;

        state[node] = 1;
        foreach (int next in graph[node])
            if (Visit(next)) return true;

        state[node] = 2;
        return false;
    }
}
```

**Why are two states not enough?** With A → B, A → C, B → D and C → D, you reach D twice, but there is no cycle. A simple visited set would report one by mistake.

If you add each node to a list when it is done and then reverse the list, you get a topological order too.

### Undirected graphs are different

Every undirected edge can be walked straight back, which is not a real cycle. So ignore the node you just came from, or use [union-find](./union-find.md). If an edge joins two nodes that are already connected, it creates a cycle.

## Worked problem: Alien Dictionary

**Question:** words are sorted by an unknown alphabet. Work out the order of the letters.

Compare each pair of neighboring words. **Only their first different letter** tells you anything: it means the first letter comes before the second. Each of these is an edge, and the answer is a topological sort.

```csharp
public static string AlienOrder(string[] words)
{
    var after = new Dictionary<char, HashSet<char>>();
    var waitingFor = new Dictionary<char, int>();
    foreach (char c in words.SelectMany(word => word))
    {
        after.TryAdd(c, []);
        waitingFor.TryAdd(c, 0);
    }

    for (int i = 1; i < words.Length; i++)
    {
        string first = words[i - 1], second = words[i];
        int shorter = Math.Min(first.Length, second.Length);
        int p = 0;
        while (p < shorter && first[p] == second[p]) p++;

        if (p == shorter)
        {
            if (first.Length > second.Length) return ""; // "abc" before "ab" is invalid
            continue;
        }

        if (after[first[p]].Add(second[p])) waitingFor[second[p]]++;
    }

    var ready = new Queue<char>(waitingFor.Where(x => x.Value == 0).Select(x => x.Key));
    var order = new StringBuilder();

    while (ready.TryDequeue(out char c))
    {
        order.Append(c);
        foreach (char next in after[c])
            if (--waitingFor[next] == 0) ready.Enqueue(next);
    }

    return order.Length == waitingFor.Count ? order.ToString() : "";
}
```

Three details to get right:

1. **Include every letter**, even those with no rules.
2. **Do not count the same edge twice.** The set's `Add` returns false for a repeat.
3. **Reject a longer word placed before its own prefix.**

**Cost:** O(total number of letters).

## In real systems

An interviewer may ask how you would run jobs that depend on each other:

- Check for cycles when a job is **saved**, not when it runs, and show the cycle in the error message.
- Run every ready job in parallel, up to a limit.
- Decide what happens when one fails: retry it, skip everything after it, or stop.
- Save progress, so that a restart continues from where it stopped.

## Common mistakes

- **Reversing the edges.**
- **Forgetting nodes with no dependencies.**
- **Using a two-state visited set** to find directed cycles.
- **Not comparing the count** at the end, which hides a cycle.

## What to say in an interview

1. "Tasks are nodes, and an edge goes from a task to the ones it unlocks."
2. "If I cannot process every node, there is a cycle, so no order exists."
3. "There may be several valid orders. Is any of them acceptable?"
4. Test no dependencies, a cycle, a task that depends on itself, and separate groups.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Course Schedule | Medium | Is an order possible? |
| Course Schedule II | Medium | Return the order |
| Find Eventual Safe States | Medium | Nodes that never reach a cycle |
| Minimum Height Trees | Medium | Removing leaves layer by layer |
| Parallel Courses | Medium | Counting levels |
| Alien Dictionary | Hard | Building the graph |

Previous: [BFS and Shortest Paths](./bfs-shortest-path.md) · Next: [Union-Find and Spanning Trees](./union-find.md)
