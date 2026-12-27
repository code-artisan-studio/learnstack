---
title: C#
sidebar_label: C#
sidebar_position: 1
---

A study path for the C# language and the parts of .NET that every C# developer should understand. It suits interview preparation and daily work.

## Study order

| # | Section | What it covers |
|---|---|---|
| 1 | [Types and Values](./types/index.md) | Values and references, strings, null safety, equality, records |
| 2 | [Object-Oriented C#](./object-oriented/index.md) | Encapsulation, inheritance, interfaces, composition |
| 3 | [Generics, Delegates and Pattern Matching](./generics-functions/index.md) | Generics, lambdas, events, patterns, union types |
| 4 | [Collections and LINQ](./collections-linq/index.md) | Choosing collections, iterators, deferred execution |
| 5 | [Errors and Resources](./errors-resources/index.md) | Exceptions, validation, `IDisposable` |
| 6 | [Async and Concurrency](./async-concurrency/index.md) | `async` and `await`, cancellation, locks, channels |
| 7 | [Memory and Performance](./memory-performance/index.md) | Garbage collection, `Span`, measuring, Native AOT |
| 8 | [Reflection and Code Generation](./metaprogramming/index.md) | Attributes, reflection, dependency injection, source generators |

## Where to focus

- **Short on time:** equality and records, collections, deferred execution, `async` and `await`, locks, and garbage collection. These come up most often in conversations about C#.
- **Coding rounds:** start with [Collections and LINQ](./collections-linq/index.md).
- **Senior roles:** know sections 6 and 7 well, and be ready to explain a real problem you solved.

## Versions

| Version | Ships with | Worth knowing |
|---|---|---|
| C# 15 | .NET 11, November 2026 | Union types, closed hierarchies, collection expression arguments |
| C# 14 | .NET 10, November 2025 | Extension members, the `field` keyword, null-conditional assignment |
| C# 13 | .NET 9, November 2024 | The `Lock` type, `params` collections |
| C# 12 | .NET 8, November 2023 | Primary constructors, collection expressions |

.NET 10 is the long-term support release, so many teams will stay on C# 14 for now. Examples in this section use C# 14 unless they say otherwise.

Full lists: [C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15) and [C# 14](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14).

## Beyond the language

A senior engineer or architect also needs these areas. They have their own sections.

| Area | Where to study |
|---|---|
| Design principles and patterns | [SOLID](../dotnet/solid.md), [Low-Level Design](../../low-level-design/intro.md) |
| ASP.NET Core | [Request processing](../dotnet/dotnet-request-processing.md), [Middleware](../dotnet/middleware.md) |
| API design and versioning | [API Design](../../system-design/Core%20Concepts/API%20Design.md) |
| Data access | [EF Core topics](../dotnet/EF%20Core/ef-core-topics.md) |
| Architecture, messaging and distributed systems | [System Design](../../system-design/intro.md) |
| Identity, secrets and secure coding | [Security Engineering](../../security/intro.md) |
| Containers, pipelines and infrastructure | [DevOps roadmap](../../devops/devops-lifecycle-roadmap.md) |
| Cloud services | [Azure](../../Cloud/azure/intro.md) |

**Still to be covered somewhere on this site:**

- Dapper compared with EF Core
- The testing pyramid and contract testing
- Architecture Decision Records and code quality gates
- Technical roadmaps, technical debt, writing proposals and mentoring
