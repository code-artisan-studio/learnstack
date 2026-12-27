---
title: Low-Level Design
sidebar_label: Low-Level Design
sidebar_position: 1
---

Low-level design, also called object-oriented design, asks you to turn a short description into classes that work. You are judged on clear responsibilities, code that is easy to change, and tests. Some interviews expect the code to run.

**Before you start:** [SOLID principles](../BackEnd/dotnet/solid.md) and one object-oriented language. The examples here use C#.

## Foundations

| Topic                          | What you will learn                                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| **[Requirements to classes](./approach.md)** | Finding the entities, actions and rules in a short description                      |
| **[Interfaces and composition](./approach.md)** | Hiding details, and combining small parts instead of deep inheritance               |
| **[SOLID in practice](./approach.md)** | Using each principle to solve a real problem, and noticing when it adds clutter     |
| **[Design patterns](./approach.md)** | Strategy, factory, observer, state, decorator and command, and when not to use them |
| **[Concurrency](./concurrency.md)** | Locks, race conditions, deadlock and thread-safe collections                        |
| **[Testable code](./approach.md)** | Passing in dependencies, controlling time, and testing behavior                     |
| **[Errors and validation](./approach.md)** | Exceptions compared with result values, and protecting an object's rules            |

## Design problems

Work through these in order. Each one adds a new skill.

| Problem                       | Main skill                                               |
| ----------------------------- | -------------------------------------------------------- |
| **[Parking lot](./parking-lot.md)** | Modeling entities, and pricing with the strategy pattern |
| **[LRU cache with expiry](./cache-with-expiry.md)** | Combining data structures, and controlling time in tests |
| **[Rate limiter](./rate-limiter.md)** | Token bucket and sliding window, and thread safety       |
| **[Role-based access control](./access-control.md)** | Modeling permissions, inheritance and default deny       |
| **Logger**                    | Levels, multiple outputs and asynchronous writing        |
| **Elevator**                  | State machines and scheduling                            |
| **Vending machine**           | The state pattern, and handling invalid actions          |
| **Notification service**      | Channels, retries and avoiding duplicates                |
| **Job scheduler**             | Priority queues, delays and worker threads               |
| **In-memory file system**     | Tree structures and the composite pattern                |
| **Splitwise**                 | Money, rounding and balances                             |

## How to run a 45-minute round

1. **Clarify (5 minutes).** Agree on the main actions and what is out of scope.
2. **Outline (5 minutes).** Name the classes and their public methods before writing any bodies.
3. **Build the core path (20 minutes).** Get one full scenario working first.
4. **Test and handle errors (10 minutes).** Cover the normal case, an edge case and a failure.
5. **Extend (5 minutes).** Explain how the design handles a new requirement.

## You are ready when you can

- Produce working code for a new problem in 45 minutes
- Explain what would change if a requirement changed
- Point to shared state and explain how you protect it
- Say why you left a pattern out
