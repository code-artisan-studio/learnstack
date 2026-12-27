---
title: Types and Values
sidebar_position: 1
---

How C# stores, copies and compares data. Many surprising bugs, and many interview questions, come from the difference between a value and a reference.

**Before you start:** basic syntax, such as variables, loops and methods.

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Value and reference types** | What is copied on assignment, and why "structs live on the stack" is not the full story | What happens when you change a struct inside a list? |
| **Boxing** | When a value is wrapped in an object, and what it costs | Find the hidden boxing in this code |
| **Strings** | Immutability, `StringBuilder`, comparison rules and interning | Why is joining strings in a loop slow? |
| **Passing parameters** | `ref`, `out` and `in`, and passing a reference by value | Can a method replace the caller's object? |
| **Null safety** | Nullable value types, nullable reference types and the null operators | Do nullable reference types prevent null at run time? |
| **[Equality](./equality-and-records.md)** | `==`, `Equals`, `GetHashCode` and `IEquatable<T>` | Why must equal objects have the same hash code? |
| **[Records](./equality-and-records.md)** | Value equality, `with` expressions, and `record class` compared with `record struct` | When would you choose a record over a class? |
| **Numbers and dates** | `decimal` compared with `double`, overflow, and `DateTimeOffset` | Which type would you use for money, and why? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Struct design** | `readonly struct`, defensive copies and when a struct is faster | Why should a struct usually be immutable? |
| **Tuples and deconstruction** | Returning several values, and when a named type is better | Compare a tuple with a record |
| **Enums and flags** | Underlying values, invalid values and combining flags | Can an enum hold a value that is not defined? |

## Related notes

- [Hash table internals](../../../dsa/hashing/hash-table-internals.md)
- [Bits and geometry](../../../dsa/math/bits-and-geometry.md)

## You are ready when you can

- Predict what a method call changes for a struct, a class and a `ref` parameter
- Write `Equals` and `GetHashCode` correctly, or explain why a record is enough
- Choose between a class, a struct and a record, and give the reason
