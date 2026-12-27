---
title: Hashing
sidebar_position: 1
---

Hash maps are the most common way to trade memory for time. Expect to use one in many questions that are not about hashing.

**Before you start:** [Arrays and Strings](../arrays/index.md)

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Hash table internals](./hash-table-internals.md)** | Hash functions, buckets, load factor, resizing, average and worst case | Design HashMap; Design HashSet |
| **[Collision handling](./hash-table-internals.md)** | Separate chaining compared with open addressing | Explain how a hash map degrades to linear time |
| **[Frequency counting](./counting-and-grouping.md)** | Counting with a map or a fixed-size array | Valid Anagram; Top K Frequent Elements |
| **[Complement lookup](./lookup-patterns.md)** | Finding a matching value in one pass | Two Sum; 4Sum II |
| **[Grouping by key](./counting-and-grouping.md)** | Designing a canonical key for equivalent items | Group Anagrams; Valid Sudoku |
| **[Prefix sum with a map](./lookup-patterns.md)** | Counting subarrays, including with negative numbers | Subarray Sum Equals K; Contiguous Array |
| **[Sets for sequences](./lookup-patterns.md)** | Finding runs without sorting | Longest Consecutive Sequence |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Custom keys](./hash-table-internals.md)** | Equality and hash code contracts, and why keys must be immutable | Explain what breaks when a key changes after insertion |
| **Hashing in data structure design** | Combining a map with an array or a list | Insert Delete GetRandom O(1); LRU Cache |
| **Rolling hash** | Comparing substrings without rescanning them | Repeated DNA Sequences; Longest Duplicate Substring |
| **Bloom filters** | Probabilistic membership, and why false negatives do not occur | Explain when a Bloom filter is better than a set |

## You are ready when you can

- State average and worst-case cost, and what causes the worst case
- Design a key that groups equivalent items
- Explain when sorting is a better choice than a hash map
