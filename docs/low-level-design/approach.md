---
title: How to Approach Low-Level Design
sidebar_label: Approach and Principles
sidebar_position: 2
---

A low-level design round gives you a short description, such as "design a parking lot", and about 45 minutes. The interviewer wants to see clear responsibilities, working code, and a design that can change without being rewritten.

## Step 1: turn the description into requirements

Do not start with classes. Ask what the system must **do**:

- What are the two or three main actions?
- What are the rules and limits?
- What happens when something goes wrong?
- Will more than one user or thread use it at once?
- What is out of scope?

Then say it back: "I will support parking and leaving, three vehicle sizes, and hourly pricing. I will leave out payments and reservations. Is that right?"

## Step 2: find the classes

Underline the nouns and verbs in the requirements:

- **Nouns** may become classes, but only if they have data **and** rules. A plate number is just a string.
- **Verbs** become methods. Put each one on the class that **owns the data it needs**.

A quick test for each class: describe its job in one sentence without using "and".

## Step 3: write the public methods first

Agree on how the code will be used before writing any bodies:

```text
ParkingLot
  TryPark(vehicle)  -> ticket, or nothing if full
  Leave(ticketId)   -> fee
```

This is the best point to get feedback, because changes are still cheap.

## Step 4: build one full path, then extend

Get one scenario working from start to finish. A small design that runs is better than a large one that does not. Then add tests, errors and the next requirement.

## An example: from conditions to strategies

Suppose an order needs a discount. The first version is often this:

```csharp
// Wrong direction: every new discount changes this method.
public decimal Discount(string type, decimal total) => type switch
{
    "student" => total * 0.10m,
    "vip" => total * 0.20m,
    "coupon" => Math.Min(5m, total),
    _ => 0m
};
```

It is fine for two fixed rules. When rules change often or need their own data, give each one its own class. This is the **strategy pattern**:

```csharp
public interface IDiscount
{
    decimal For(decimal total);
}

public class PercentageDiscount(decimal percent) : IDiscount
{
    public decimal For(decimal total) => total * percent / 100;
}

public class FixedDiscount(decimal amount) : IDiscount
{
    public decimal For(decimal total) => Math.Min(amount, total);
}

public class BestDiscount(IReadOnlyList<IDiscount> options) : IDiscount
{
    public decimal For(decimal total) =>
        options.Select(option => option.For(total)).DefaultIfEmpty(0).Max();
}
```

`BestDiscount` is itself a discount made from others. New behavior comes from **combining small parts**, and no existing class had to change.

```csharp
public class DiscountTests
{
    [Fact]
    public void Best_discount_picks_the_largest()
    {
        var discount = new BestDiscount([new PercentageDiscount(10), new FixedDiscount(5)]);

        Assert.Equal(5m, discount.For(20m));   // 10% is only 2
        Assert.Equal(10m, discount.For(100m)); // 10% is now better
    }

    [Fact]
    public void Fixed_discount_never_exceeds_the_total() =>
        Assert.Equal(3m, new FixedDiscount(5).For(3m));
}
```

## SOLID as questions

You do not need to recite the [SOLID principles](../BackEnd/dotnet/solid.md). Use them to check your design:

| Principle | Ask yourself |
|---|---|
| **Single responsibility** | Would two different kinds of change both edit this class? |
| **Open/closed** | Can I add the next likely rule without editing tested code? |
| **Liskov substitution** | Does every implementation keep the interface's promise? |
| **Interface segregation** | Does any class have to implement methods it does not need? |
| **Dependency inversion** | Do my rules depend on a database or clock directly? |

## Patterns worth knowing

| Pattern | Use it when | Example |
|---|---|---|
| **Strategy** | One step has several versions | Pricing, sorting, retry rules |
| **[Factory](../BackEnd/dotnet/Design%20Patterns/factory.md)** | Creating the right object needs a decision | Choosing a payment provider |
| **State** | Behavior depends on the current mode | Vending machine, order status |
| **Observer** | Several parts react to one event | Notifications, updating a screen |
| **Decorator** | You add behavior around an object | Caching, logging or retries around a service |
| **Command** | An action must be stored, queued or undone | Undo, job queues |
| **Composite** | A group is treated like a single item | Files and folders |

Name a pattern only when it solves a problem you can point to. Interviewers mark down patterns added for show. Be especially careful with [singleton](../BackEnd/dotnet/Design%20Patterns/singleton.md), because it hides dependencies and makes tests affect each other. Create one object and pass it in instead.

## Composition before inheritance

Inheritance fits when a type truly **is** another type and keeps all its promises. It becomes a problem when types vary in more than one way. Electric and petrol, multiplied by car and truck, already gives four classes.

Give the object its parts instead: a vehicle **has** a size and **has** a power source.

## Make it testable

Anything outside your control should be passed in:

| Hidden dependency | Pass in |
|---|---|
| `DateTime.UtcNow` | `TimeProvider` |
| `new SqlConnection(...)` | An interface for the data you need |
| `Random.Shared` | A `Random` with a fixed seed |

If a class is hard to test, that is usually a sign that it does too much.

## Handling errors

| Situation | Use |
|---|---|
| Expected, such as "the lot is full" | A return value: `Try...`, null or a result type |
| A bug by the caller, such as a negative capacity | An exception, thrown as early as possible |
| A failure outside, such as a lost connection | An exception, handled where you can do something useful |

Check inputs in the constructor, so that an invalid object can never exist.

## Common mistakes

- **Writing code before agreeing on the scope.**
- **Too many classes.** A class with one field and no rules is probably unnecessary.
- **All the logic in one manager class**, while the others only hold data.
- **Public setters everywhere**, so that any code can break the rules.
- **Ignoring threads** until the interviewer asks.
- **Not running the code.** Leave time to test it.

## What to say in an interview

1. "Let me confirm the main actions and what I can leave out."
2. "This class owns the spots, so finding a free one belongs here."
3. "Pricing is likely to change, so I will put it behind an interface. The rest can stay simple."
4. "To add this requirement, I would write one new class and change nothing else."

Next: [Concurrency Basics](./concurrency.md)
