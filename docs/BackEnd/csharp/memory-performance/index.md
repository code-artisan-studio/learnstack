---
title: Memory and Performance
sidebar_position: 1
---

What the runtime does with your objects, and how to make code faster without guessing. Always measure first.

**Before you start:** [Types and Values](../types/index.md) and [Collections and LINQ](../collections-linq/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Garbage collection** | Generations, the large object heap, and what keeps an object alive | How can a .NET application leak memory? |
| **Finding memory leaks** | Static references, events, caches and memory dumps | Memory grows every day. What do you do? |
| **Span and Memory** | Working with part of an array or string without copying | Parse a line of text with no extra allocations |
| **Measuring** | BenchmarkDotNet, `dotnet-counters` and `dotnet-trace` | How do you prove that a change is faster? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Reducing allocations** | `ArrayPool`, object pooling and `stackalloc` | When is pooling worth the added risk? |
| **How code is compiled** | Tiered compilation, and optimizing with run-time information | Why is the first request slower? |
| **Native AOT and trimming** | Faster start and smaller size, and what stops working | Which features fail with Native AOT? |
| **Garbage collector settings** | Server and workstation modes, and memory limits in containers | Why does the service use so much memory in a container? |

## Related notes

- [The CLR](../../dotnet/clr.md)
- [Garbage collection](../../dotnet/garbage-collections.md)
- [Memory management](../../dotnet/memory-management.md)
- [Performance optimization](../../dotnet/performance-optimization.md)

## You are ready when you can

- Describe the life of an object from creation to collection
- Investigate growing memory step by step
- Show with a measurement that an improvement is real
