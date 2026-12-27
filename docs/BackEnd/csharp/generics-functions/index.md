---
title: Generics, Delegates and Pattern Matching
sidebar_label: Generics and Functions
sidebar_position: 1
---

The features that let you write one piece of code for many types, and pass behavior as a value. LINQ, events and async code are all built on them.

**Before you start:** [Object-Oriented C#](../object-oriented/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Generics and constraints** | Type safety without boxing, and limiting what a type can be | Why is `List<int>` better than `ArrayList`? |
| **Delegates** | `Func`, `Action`, `Predicate` and calling several methods | What is a delegate, in one sentence? |
| **Lambdas and closures** | What is captured, and how it changes the lifetime of a variable | What does this loop with lambdas print? |
| **Events** | Publishing safely, and memory leaks from forgotten subscriptions | How can an event keep an object in memory? |
| **Extension members** | Extension methods, and the properties and operators added in C# 14 | What happens if a type already has the same method? |
| **Pattern matching** | Type, property, relational and list patterns, and `switch` expressions | Rewrite this chain of `if` statements |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Variance** | `in` and `out`, and why `List<string>` is not a `List<object>` | Why is `IEnumerable<T>` covariant? |
| **Union types** | One value from a fixed set of types, new in C# 15 | How would you model a result that is a success or an error? |
| **Static abstract members and generic math** | Operators and factory methods on type parameters | Write a sum that works for any number type |
| **Expression trees** | Code as data, and how Entity Framework Core uses it | How does a lambda become SQL? |

## Related notes

- [Factory pattern](../../dotnet/Design%20Patterns/factory.md)

## You are ready when you can

- Write a generic method with the right constraints
- Explain what a lambda captures, and find a bug caused by it
- Use a `switch` expression that handles every case
