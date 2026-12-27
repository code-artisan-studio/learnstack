---
title: Stacks and Queues
sidebar_position: 1
---

Stacks handle nested or most-recent-first work. Queues handle work in arrival order.

**Before you start:** [Arrays and Strings](../arrays/index.md), [Linked Lists](../linked-lists/index.md)

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Stack and queue fundamentals](./fundamentals.md)** | Array and linked implementations, and circular buffers | Design Circular Queue |
| **[Building one from the other](./fundamentals.md)** | Amortized cost of moving items between two stacks | Implement Queue using Stacks |
| **[Matching and nesting](./parsing-and-simulation.md)** | Tracking open symbols and nested state | Valid Parentheses; Decode String; Simplify Path |
| **[Stack with extra state](./fundamentals.md)** | Keeping the minimum available in constant time | Min Stack |
| **[Expression evaluation](./parsing-and-simulation.md)** | Operator precedence, parentheses and postfix notation | Evaluate Reverse Polish Notation; Basic Calculator II |
| **[Monotonic stack](./monotonic-stack.md)** | Finding the next greater or smaller element in linear time | Daily Temperatures; Next Greater Element I |
| **[Simulation with a stack](./parsing-and-simulation.md)** | Resolving items against the most recent one | Asteroid Collision; Car Fleet |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Monotonic stack for areas](./monotonic-stack.md)** | Finding the left and right limits of each bar | Largest Rectangle in Histogram; Trapping Rain Water |
| **[Monotonic deque](./monotonic-stack.md)** | Maximum or minimum of a moving window | Sliding Window Maximum |
| **[Simulating recursion](./fundamentals.md)** | Replacing the call stack with an explicit one | Flatten Nested List Iterator; Binary Search Tree Iterator |
| **Bounded and concurrent queues** | Producer-consumer, blocking and thread safety | Design Bounded Blocking Queue |
| **Frequency stack** | Combining stacks with a count map | Maximum Frequency Stack |

## You are ready when you can

- Recognize next greater or smaller element questions as monotonic stack problems
- Explain why a monotonic stack is linear even with a nested loop
- Convert a recursive solution to an iterative one
