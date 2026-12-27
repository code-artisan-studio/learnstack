---
title: Object-Oriented C#
sidebar_position: 1
---

How to build types that protect their own rules and work together. This section covers the language features. [Low-Level Design](../../../low-level-design/intro.md) shows how to use them in full designs.

**Before you start:** [Types and Values](../types/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Classes and encapsulation** | Access levels, properties, `init` and `required` members | How do you make sure an object is always valid? |
| **Constructors** | Order of execution, primary constructors and static constructors | In what order do base and derived constructors run? |
| **Inheritance and polymorphism** | `virtual`, `override`, `new`, `abstract` and `sealed` | What is the difference between `override` and `new`? |
| **Interfaces and abstract classes** | When to use each, and default interface methods | Interface or abstract class: how do you decide? |
| **Composition** | Building behavior from parts instead of deep hierarchies | When does inheritance become a problem? |
| **Static members** | Shared state, extension methods, and the effect on testing | Why can static state make tests unreliable? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Explicit interface implementation** | Hiding members and resolving name conflicts | How do two interfaces share a method name? |
| **Closed hierarchies** | Limiting which types can derive, new in C# 15 | How can the compiler know that every case is handled? |
| **Dispatch and performance** | Virtual calls, and why `sealed` can help | What does a virtual call cost? |

## Related notes

- [SOLID principles](../../dotnet/solid.md)
- [Approach to low-level design](../../../low-level-design/approach.md)

## You are ready when you can

- Design a small class whose rules cannot be broken from outside
- Predict which method runs for any mix of `virtual`, `override` and `new`
- Explain a design choice between inheritance and composition
