---
title: Greedy Algorithms
sidebar_position: 1
---

Greedy solutions are short to write and easy to get wrong. The skill is showing that the local choice is safe.

**Before you start:** [Sorting](../sorting/index.md), heaps from [Trees, Heaps and Tries](../trees/index.md)

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Greedy choice and proof](./greedy-fundamentals.md)** | Exchange arguments, and finding counterexamples | Assign Cookies; Lemonade Change |
| **[Interval scheduling](./intervals-and-heaps.md)** | Sorting by start or by end, and why it matters | Non-overlapping Intervals; Minimum Number of Arrows to Burst Balloons |
| **[Merging and inserting intervals](./intervals-and-heaps.md)** | Handling overlap and boundary cases | Merge Intervals; Insert Interval |
| **[Resource counting](../sorting/sorting-patterns.md)** | Sweep line or heap for peak usage | Meeting Rooms II |
| **[Reachability](./greedy-fundamentals.md)** | Tracking the furthest reachable position | Jump Game; Jump Game II |
| **[Running balance](./greedy-fundamentals.md)** | Resetting the start when the total fails | Gas Station; Best Time to Buy and Sell Stock II |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Greedy with a heap](./intervals-and-heaps.md)** | Always taking the best available option | Task Scheduler; Reorganize String; IPO |
| **[Two-pass greedy](./greedy-fundamentals.md)** | Satisfying left and right constraints separately | Candy |
| **[Greedy on strings](./intervals-and-heaps.md)** | Removing or partitioning characters | Partition Labels; Remove K Digits |
| **[Huffman coding](./intervals-and-heaps.md)** | Building an optimal prefix code | Minimum Cost to Connect Sticks |
| **Interval queries** | Combining sorted intervals with a heap or ordered map | Minimum Interval to Include Each Query; Data Stream as Disjoint Intervals |

## You are ready when you can

- Give a short argument for why the greedy choice is safe
- Find a counterexample when it is not, such as Coin Change with arbitrary coins
- Choose the correct sort key for an interval question
