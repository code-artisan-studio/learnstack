---
title: Graphs
sidebar_position: 1
---

Many graph questions are disguised as grids, dependencies or word puzzles. Modeling the nodes and edges is half the work.

**Before you start:** [Trees, Heaps and Tries](../trees/index.md), [Hashing](../hashing/index.md)

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Graph representation](./fundamentals.md)** | Objects and pointers, adjacency list, adjacency matrix and implicit graphs | Clone Graph; Find the Town Judge |
| **[Depth-first search](./fundamentals.md)** | Visited state, connected components and flood fill | Number of Islands; Max Area of Island |
| **[Breadth-first search](./bfs-shortest-path.md)** | Shortest path when every edge costs the same | Word Ladder; Shortest Path in Binary Matrix |
| **[Multi-source BFS](./bfs-shortest-path.md)** | Starting from many nodes at once | Rotting Oranges; 01 Matrix |
| **[Cycle detection](./topological-sort.md)** | Differences between directed and undirected graphs | Course Schedule; Graph Valid Tree |
| **[Topological sort](./topological-sort.md)** | Ordering dependencies with Kahn's algorithm or DFS | Course Schedule II; Alien Dictionary |
| **[Union-find](./union-find.md)** | Path compression and union by rank | Number of Provinces; Redundant Connection; Accounts Merge |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Dijkstra's algorithm](./weighted-paths.md)** | Shortest paths with non-negative weights | Network Delay Time; Path With Minimum Effort |
| **[Bellman-Ford and Floyd-Warshall](./weighted-paths.md)** | Negative weights, limited steps and all-pairs paths | Cheapest Flights Within K Stops |
| **[Minimum spanning tree](./union-find.md)** | Kruskal's and Prim's algorithms | Min Cost to Connect All Points |
| **[Bipartite graphs](./fundamentals.md)** | Two-coloring | Is Graph Bipartite?; Possible Bipartition |
| **Bridges and strongly connected components** | Tarjan's low-link values | Critical Connections in a Network |
| **[State-space search](./bfs-shortest-path.md)** | Adding keys, steps or direction to the visited state | Open the Lock; Shortest Path in a Grid with Obstacles Elimination |
| **[0-1 BFS and A* search](./weighted-paths.md)** | Using a deque for weights of 0 and 1, and guiding a search with a heuristic | Minimum Cost to Make at Least One Valid Path in a Grid; Sliding Puzzle |
| **Eulerian paths** | Using every edge exactly once | Reconstruct Itinerary |

## You are ready when you can

- Turn a word problem into nodes, edges and weights
- Choose between BFS, Dijkstra and Bellman-Ford based on the edge weights
- State time and space cost in terms of vertices and edges
