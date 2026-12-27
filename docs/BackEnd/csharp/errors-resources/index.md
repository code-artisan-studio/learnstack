---
title: Errors and Resources
sidebar_position: 1
---

How to fail clearly and always release what you open. Production problems often start here: hidden exceptions, leaked connections and lost error details.

**Before you start:** [Object-Oriented C#](../object-oriented/index.md)

## Core topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Exceptions** | `try`, `catch`, `finally`, filters, and `throw` compared with `throw ex` | What is lost when you write `throw ex`? |
| **When to throw** | Exceptions compared with `Try...` methods and result types | Is "user not found" an exception? |
| **Custom exceptions** | When a new type helps the caller | When would you create your own exception? |
| **Validating arguments** | Checking early, with `ThrowIfNull` and similar helpers | Where should validation happen? |
| **IDisposable and using** | Releasing files, connections and locks at the right time | What happens if you forget to dispose a connection? |

## Advanced topics

| Topic | What you will learn | Interview question |
|---|---|---|
| **Finalizers** | Why they are rarely needed, and what they cost | What is the difference between `Dispose` and a finalizer? |
| **IAsyncDisposable** | Releasing resources that need asynchronous work | When do you need `await using`? |
| **Exceptions in async code** | Where the exception appears, and errors from several tasks | What does `Task.WhenAll` throw when two tasks fail? |

## Related notes

- [Exception handling in .NET](../../dotnet/exception-handling.md)
- [Custom exceptions](../../dotnet/custom-exception.md)

## You are ready when you can

- Choose between an exception and a return value, and defend it
- Implement `IDisposable` for a class that owns a resource
- Review error handling and find where details are lost
