---
title: Reflection and Code Generation
sidebar_position: 1
---

How frameworks inspect your code and write code for you. You may not write this often, but it explains how serializers, dependency injection and test tools work.

**Before you start:** [Generics, Delegates and Pattern Matching](../generics-functions/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Attributes** | Adding information to code, and reading it | How does a test framework find your tests? |
| **Reflection** | Inspecting types and calling members at run time | Why is reflection slower, and when does that matter? |
| **Dependency injection** | How a container creates objects, and the three lifetimes | What goes wrong when a singleton uses a scoped service? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Source generators** | Creating code during the build instead of at run time | Why does `System.Text.Json` offer a source generator? |
| **Roslyn analyzers** | Checking team rules during the build | How would you stop a dangerous method from being used? |
| **Unsafe code and native calls** | Pointers, `LibraryImport`, and the memory safety preview in C# 15 | How do you call a C library safely? |

## Related notes

- [ASP.NET Core request processing](../../dotnet/dotnet-request-processing.md)

## You are ready when you can

- Explain what a dependency injection container does
- Choose between reflection and a source generator
