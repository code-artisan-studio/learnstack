---
title: Recursion, Backtracking and Dynamic Programming
sidebar_position: 1
---

Dynamic programming is recursion that remembers its results. This section builds from plain recursion to backtracking, then to memoization and tables.

**Before you start:** [Trees, Heaps and Tries](../trees/index.md), [Arrays and Strings](../arrays/index.md)

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **Recursion** | Base cases, call stack depth and recursion trees | Pow(x, n); Climbing Stairs |
| **Backtracking** | Choose, explore and undo, with pruning and duplicate handling | Subsets; Permutations; Combination Sum; Word Search |
| **Memoization and tabulation** | Defining the state, transition, base case and order | Climbing Stairs; Min Cost Climbing Stairs |
| **One-dimensional DP** | Making the best decision at each position | House Robber; Decode Ways; Word Break |
| **Grid DP** | Counting paths and finding the cheapest one | Unique Paths; Minimum Path Sum |
| **Knapsack** | Using each item once or many times | Partition Equal Subset Sum; Coin Change; Target Sum |
| **Subsequences** | Comparing two strings, and increasing subsequences | Longest Common Subsequence; Edit Distance; Longest Increasing Subsequence |
| **Divide and conquer** | Splitting a problem into independent parts and combining the results | Different Ways to Add Parentheses; Majority Element |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **Space optimization** | Keeping only the rows that the transition needs | Unique Paths in one row |
| **State machine DP** | Modeling modes such as holding, sold and resting | Best Time to Buy and Sell Stock with Cooldown |
| **Interval DP** | Building answers from shorter ranges | Burst Balloons; Palindrome Partitioning II |
| **Tree DP** | Returning several states from each node | House Robber III |
| **Bitmask DP** | Representing a small set as an integer | Partition to K Equal Sum Subsets |
| **Constraint search** | Pruning a large search space | N-Queens; Sudoku Solver |
| **String matching DP** | Handling wildcards and repeated characters | Regular Expression Matching; Wildcard Matching; Distinct Subsequences |
| **Game theory** | Modeling two players who both play optimally | Stone Game; Predict the Winner |
| **Digit DP** | Counting numbers that satisfy a rule | Numbers At Most N Given Digit Set |
| **NP-complete problems** | Recognizing problems such as traveling salesman and knapsack, and choosing a practical approach | Find the Shortest Superstring |

## You are ready when you can

- Define the state in one sentence before writing code
- Move from brute force to memoization to a table, giving the cost of each
- Explain whether a problem needs backtracking, greedy or DP
