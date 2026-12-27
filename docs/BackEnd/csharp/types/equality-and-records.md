---
title: Equality and Records
sidebar_position: 2
---

When are two objects "the same"? The answer decides whether a dictionary finds your key, whether `Distinct` works and whether a test passes. Records give you a good answer with almost no code, but they have a few traps.

## Two kinds of equality

| Kind | Two objects are equal when | Default for |
|---|---|---|
| **Reference** | They are the same object in memory | Classes |
| **Value** | Their contents are the same | Structs, records, strings |

Choose by asking **what the object represents**:

- **A value**, such as an amount of money or a date: two with the same contents are interchangeable. Use value equality.
- **A thing with an identity**, such as a customer: two customers named Sam are different people. Compare by ID, or by reference.

## == and Equals are chosen differently

| | `a == b` | `a.Equals(b)` |
|---|---|---|
| Chosen | When compiling, from the **declared** types | At run time, from the **actual** type |
| With null on the left | Works | Throws |

This explains a favorite interview question:

```csharp
public static class TwoStrings
{
    public static (bool Operator, bool Method) CompareAsObjects()
    {
        object first = "hello";
        object second = new string("hello".ToCharArray()); // same text, another object
        return (first == second, first.Equals(second));
    }
}
```

The result is `(false, true)`. The variables are declared as `object`, so `==` compares references. `Equals` runs the version from `string`. With variables of type `string`, both would be true.

**In generic code**, use `EqualityComparer<T>.Default.Equals(a, b)`. It handles null, and uses `IEquatable<T>` when it exists.

## The contract

If you change `Equals`, you must also change `GetHashCode`.

> **Equal objects must have equal hash codes.** The opposite is not required: different objects may share one.

A dictionary looks in the bucket for the hash code first. If two equal objects have different hash codes, it looks in the wrong place and does not find the key.

Equality must also be:

- **Reflexive:** `a` equals `a`
- **Symmetric:** if `a` equals `b`, then `b` equals `a`
- **Transitive:** if `a` equals `b` and `b` equals `c`, then `a` equals `c`

## Worked problem: write it by hand

**Question:** implement value equality for a class. Interviewers ask this to see whether you know the parts.

```csharp
public sealed class Money : IEquatable<Money>
{
    public Money(decimal amount, string currency)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(currency);
        Amount = amount;
        Currency = currency.ToUpperInvariant();
    }

    public decimal Amount { get; }
    public string Currency { get; }

    public bool Equals(Money? other) =>
        other is not null && Amount == other.Amount && Currency == other.Currency;

    public override bool Equals(object? obj) => Equals(obj as Money);

    public override int GetHashCode() => HashCode.Combine(Amount, Currency);

    public static bool operator ==(Money? left, Money? right) =>
        left is null ? right is null : left.Equals(right);

    public static bool operator !=(Money? left, Money? right) => !(left == right);
}
```

- **`IEquatable<Money>`** gives a typed version. For a struct, it also avoids boxing.
- **`sealed`** avoids a hard problem: with subclasses, symmetry is easy to break.
- **The properties cannot change**, so the hash code stays the same while the object is a key.
- **Both methods use the same fields.** This is the rule people break when they add a field later.

Do not save a hash code in a database or a file. For strings, it is different each time the program starts.

## Records do this for you

```csharp
public record Address(string Street, string City);
```

This one line creates:

- A constructor and properties that can only be set during creation
- `Equals`, `GetHashCode`, `==` and `!=`, based on the values
- `ToString`, showing all the properties
- `with`, to make a changed copy
- Deconstruction: `var (street, city) = address;`

| | `class` | `record` | `readonly record struct` |
|---|---|---|---|
| Equality | Reference | Value | Value |
| Stored as | Reference | Reference | Value, copied on assignment |
| Good for | Services, things with identity | Data passed between parts | Small values, such as an ID or a coordinate |

A plain `struct` also compares by value, but it has no `==`, and its built-in `Equals` can be slow. A `record struct` fixes both. **Without `readonly`, its properties can be changed.**

## Four traps with records

### 1. Collections compare by reference

```csharp
public record Basket(string Owner, List<string> Items);
```

Two baskets with the same owner and the same items are **not equal**, because the two lists are different objects. If you need this comparison, write it yourself:

```csharp
public sealed record Order(string Owner, IReadOnlyList<string> Items)
{
    public bool Equals(Order? other) =>
        other is not null && Owner == other.Owner && Items.SequenceEqual(other.Items);

    public override int GetHashCode()
    {
        var hash = new HashCode();
        hash.Add(Owner);
        foreach (string item in Items) hash.Add(item);
        return hash.ToHashCode();
    }
}
```

The compiler still creates `==` and `Equals(object)`, and they use your method.

### 2. `with` makes a shallow copy

The copy shares the same list. Adding an item to one changes both. Use an [immutable collection](../collections-linq/sharing-collections.md) inside records.

### 3. `with` skips your checks

`with` copies the object and then sets properties. **It does not run your constructor.** A check there can be avoided:

```csharp
public record UnsafeDiscount
{
    public UnsafeDiscount(decimal percent)
    {
        if (percent is < 0 or > 100) throw new ArgumentOutOfRangeException(nameof(percent));
        Percent = percent;
    }

    public decimal Percent { get; init; }
}
```

`discount with { Percent = 500 }` works, and creates an invalid object. Put the check in the property instead. The `field` keyword from C# 14 keeps this short:

```csharp
public record SafeDiscount
{
    public SafeDiscount(decimal percent) => Percent = percent;

    public decimal Percent
    {
        get;
        init => field = value is >= 0 and <= 100
            ? value
            : throw new ArgumentOutOfRangeException(nameof(value));
    }
}
```

Now the constructor and `with` both use the same check. If you do not need `with` for this property, use `{ get; }` with no `init`.

### 4. ToString shows everything

`record Login(string User, string Password)` writes the password into your logs when someone logs the object. Keep secrets out of records, or override `ToString`.

## Entities: compare by ID

Do not use a record for something with an identity that changes over time, such as a customer in Entity Framework Core. Changing the name would make it "a different customer", and its hash code would change while it is in a set.

Use a class. Reference equality is often enough, because a `DbContext` gives you one object for each row. If you do compare by ID, remember that **new objects may all have the ID 0** until they are saved.

## Different rules in one place

Sometimes you need another rule only once. **Pass a comparer** instead of changing the type:

```csharp
public record Person(string Name, string Email);

public static class People
{
    public static List<Person> WithoutDuplicateEmails(IEnumerable<Person> people) =>
        people.DistinctBy(person => person.Email, StringComparer.OrdinalIgnoreCase).ToList();
}
```

## The tests

```csharp
public record Login(string User, string Password);
public readonly record struct OrderId(int Value);

public class EqualityTests
{
    [Fact]
    public void Operator_uses_the_declared_type() =>
        Assert.Equal((false, true), TwoStrings.CompareAsObjects());

    [Fact]
    public void Money_follows_the_contract()
    {
        Money a = new(5, "eur"), b = new(5.00m, "EUR"), other = new(5, "USD");
        Money? none = null;

        Assert.True(a == b && b == a && a.Equals((object)b));
        Assert.Equal(a.GetHashCode(), b.GetHashCode());
        Assert.True(a != other && a != none && none == null);
        Assert.False(a.Equals("5 EUR"));
        Assert.Single(new HashSet<Money> { a, b });
    }

    [Fact]
    public void Records_compare_their_values()
    {
        var home = new Address("Main 1", "Oslo");
        Assert.True(home == new Address("Main 1", "Oslo"));
        Assert.Equal(new Address("Main 1", "Bergen"), home with { City = "Bergen" });
        Assert.Equal("Oslo", home.City); // the original has not changed
        Assert.True(new OrderId(1) == new OrderId(1));
    }

    [Fact]
    public void Lists_in_records_need_care()
    {
        var basket = new Basket("Sam", ["book"]);
        Assert.NotEqual(basket, new Basket("Sam", ["book"]));

        Basket copy = basket with { Owner = "Kim" };
        copy.Items.Add("pen");
        Assert.Equal(2, basket.Items.Count); // the list is shared

        Order first = new("Sam", ["book", "pen"]), second = new("Sam", ["book", "pen"]);
        Assert.True(first == second);
        Assert.Equal(first.GetHashCode(), second.GetHashCode());
        Assert.NotEqual(first, new Order("Sam", ["pen", "book"]));
    }

    [Fact]
    public void With_can_skip_checks_in_the_constructor()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => new UnsafeDiscount(500));
        Assert.Equal(500, (new UnsafeDiscount(10) with { Percent = 500 }).Percent); // invalid!

        Assert.Throws<ArgumentOutOfRangeException>(() => new SafeDiscount(500));
        Assert.Throws<ArgumentOutOfRangeException>(() => new SafeDiscount(10) with { Percent = 500 });
        Assert.Equal(20, (new SafeDiscount(10) with { Percent = 20 }).Percent);
    }

    [Fact]
    public void ToString_shows_every_property() =>
        Assert.Contains("secret", new Login("sam", "secret").ToString());

    [Fact]
    public void A_comparer_changes_the_rule_in_one_place()
    {
        Person[] people = [new("Sam", "sam@example.com"), new("Sammy", "SAM@example.com")];
        Assert.Equal("Sam", Assert.Single(People.WithoutDuplicateEmails(people)).Name);
    }
}
```

## Common mistakes

- **Changing `Equals` and forgetting `GetHashCode`.** The compiler warns you. Do not ignore it.
- **Changing an object while it is a dictionary key.** It can no longer be found.
- **Comparing `double` values with `==`.** `0.1 + 0.2 == 0.3` is false. Use `decimal` for money, or allow a small difference.
- **Using a record for everything.** A service with dependencies has no use for value equality.

## What to say in an interview

1. "This represents a value, so I would use a record. A customer has an identity, so it would be a class."
2. "Equal objects need equal hash codes, because the dictionary uses the hash code to choose where to look."
3. "Record equality does not look inside a list, and `with` copies only the reference to it."

## Practice

- Write `Money` from memory in ten minutes, including `==` and the hash code.
- Explain what goes wrong if `GetHashCode` always returns 1. Then explain why it is still **correct**.

Back to [Types and Values](./index.md) · Related: [Choosing a Collection](../collections-linq/choosing-collections.md)
