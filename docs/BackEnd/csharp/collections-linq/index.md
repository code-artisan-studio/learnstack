---
title: Collections and LINQ
sidebar_position: 1
---

Choosing the right collection, and querying it clearly. These topics matter in every coding round, because the cost of your solution depends on them.

**Before you start:** [Generics, Delegates and Pattern Matching](../generics-functions/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Choosing a collection** | `List`, `Dictionary`, `HashSet`, `Queue`, `Stack`, `PriorityQueue` and their costs | Which collection would you use here, and why? |
| **How List and Dictionary work** | Growth, capacity, buckets and custom comparers | What happens inside a dictionary when it grows? |
| **Iterators** | `IEnumerable`, `IEnumerator` and `yield return` | Write an iterator that returns items in pages |
| **LINQ essentials** | Filtering, projecting, grouping, joining and combining | Find the top three products in each category |
| **Deferred execution** | When a query runs, and how it can run twice | Why does this query give different results each time? |
| **IEnumerable and IQueryable** | Running in memory compared with running in the database | Why did this query load the whole table? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Read-only, immutable and frozen collections** | What each one promises, and what it costs | Is an `IReadOnlyList` really unchangeable? |
| **Concurrent collections** | `ConcurrentDictionary`, and why single safe calls are not enough | Is `GetOrAdd` guaranteed to call the function once? |
| **Async streams** | `IAsyncEnumerable` and `await foreach` | Read a large result without loading it all |
| **Collection expressions** | The `[..]` syntax, and `with(...)` arguments from C# 15 | What does the compiler create for `[1, 2, 3]`? |
| **LINQ performance** | Allocations, repeated enumeration and when a loop is better | Would you use LINQ in a very busy code path? |

## Related notes

- [DSA](../../../dsa/intro.md)
- [EF Core: projections](../../dotnet/EF%20Core/projections.md)
- [EF Core: the N+1 problem](../../dotnet/EF%20Core/n1-problem.md)

## You are ready when you can

- State the cost of common operations on each collection
- Explain exactly when a LINQ query runs
- Spot a query that does too much work in memory
