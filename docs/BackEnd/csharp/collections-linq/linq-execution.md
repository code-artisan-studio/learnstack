---
title: How LINQ Runs
sidebar_position: 5
---

A LINQ query is a **description of work**, not a result. Knowing when it runs, and **where** it runs, explains most LINQ bugs, including the one that loads a whole table into memory.

## Deferred execution

```csharp
public static class Deferred
{
    public static (int Before, int After) CountTwice()
    {
        var numbers = new List<int> { 1, 2, 3 };
        IEnumerable<int> large = numbers.Where(n => n > 1); // nothing has run yet

        int before = large.Count();  // runs now
        numbers.Add(4);
        int after = large.Count();   // runs again, and sees the new item
        return (before, after);
    }
}
```

The answer is `(2, 3)`. The query keeps a link to the list, not a copy of its items.

| Runs later | Runs at once |
|---|---|
| `Where`, `Select`, `OrderBy`, `GroupBy`, `Take`, `Distinct` | `ToList`, `ToArray`, `ToDictionary`, `Count`, `Sum`, `First`, `Any` |

**A simple rule:** if the method returns a sequence, it waits. If it returns a value or a filled collection, it runs.

### One item at a time

Items pass through the whole chain one by one. With `source.Where(A).Select(B).First()`, the first match ends everything, and the rest of the source is never read.

`OrderBy` and `GroupBy` are different. They must read **everything** before giving their first item.

## Running twice by accident

```csharp
// Wrong: this runs the query up to three times.
if (orders.Any())
    Log(orders.Count(), orders.Sum(o => o.Total));
```

If `orders` comes from a database, that is three queries, and the data can change between them. **If you need the result more than once, call `ToList()` once.**

The analyzer rule CA1851 can find possible cases. It is not enabled by default.

Do not add `ToList()` after every step, though. Each one creates a copy that you may not need.

## Captured variables

```csharp
public static class Captured
{
    public static int Count(int[] numbers)
    {
        int limit = 1;
        IEnumerable<int> query = numbers.Where(n => n > limit);
        limit = 100;          // the query uses this value
        return query.Count(); // because it runs here
    }
}
```

The lambda captures the **variable**, not its value at that moment. For `[1, 2, 3]`, the answer is 0.

## IEnumerable and IQueryable

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Holds | Code that runs in your process | A description that can be translated, for example to SQL |
| Filters run | **In your memory** | **In the database** |
| Your lambda is | A compiled function | An expression tree |

With Entity Framework Core, these two methods look almost the same:

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public bool Active { get; set; }
}

public class Shop(DbContextOptions<Shop> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}

public static class ProductQueries
{
    /// <summary>The filter becomes part of the SQL.</summary>
    public static IQueryable<Product> ActiveInDatabase(Shop shop) =>
        shop.Products.Where(product => product.Active);

    /// <summary>The return type changes everything after it: later filters run in memory.</summary>
    public static IEnumerable<Product> ActiveInMemory(Shop shop) =>
        shop.Products.Where(product => product.Active);
}
```

Now a caller adds `.Where(p => p.Id == 5)`:

- With the first, the database returns **one row**.
- With the second, the database returns **every active product**, and the program throws away all but one.

The compiler chooses the method from the **declared type**. Nothing fails, and with ten test rows, nobody notices.

**Other causes of the same problem:** calling `ToList()` or `AsEnumerable()` too early, or passing a `Func<Product, bool>` where an `Expression<Func<Product, bool>>` is needed.

### Should a repository return IQueryable?

| Return | For | Against |
|---|---|---|
| `IQueryable` | Callers can add filters and paging | Database details spread everywhere, and any caller can write a slow query |
| A finished list | Clear, testable, and controlled | More methods to write |

I prefer to return finished results from specific methods, such as `FindActiveAsync(page, size)`. Keep `IQueryable` inside the data layer.

See also [Projections](../../dotnet/EF%20Core/projections.md) and [the N+1 problem](../../dotnet/EF%20Core/n1-problem.md).

## Does LINQ cost much?

Each step adds a small object and a function call for each item. For most code, this does not matter. A database call takes far longer.

Consider a plain loop when:

- **A measurement** shows that the code is a real bottleneck
- It runs millions of times a second, such as inside a parser
- You need several results from one pass

Recent .NET versions have made LINQ much faster, so old advice may be wrong. Measure your case with BenchmarkDotNet.

**The larger cost is usually the wrong algorithm**, such as `Any` or `First` inside `Where`, not LINQ itself.

## The tests

The SQL tests use a real SQLite database in memory, and record the commands sent to it:

```csharp
public class LinqExecutionTests
{
    [Fact]
    public void Queries_run_late_and_run_again()
    {
        Assert.Equal((2, 3), Deferred.CountTwice());
        Assert.Equal(0, Captured.Count([1, 2, 3]));
    }

    [Fact]
    public void Items_pass_through_one_at_a_time()
    {
        var read = new List<int>();
        IEnumerable<int> source = Enumerable.Range(1, 100).Select(n => { read.Add(n); return n; });

        Assert.Equal(4, source.Where(n => n % 2 == 0).Select(n => n * 2).First());
        Assert.Equal([1, 2], read);

        read.Clear();
        _ = source.OrderBy(n => n).First(n => n > 0);
        Assert.Equal(100, read.Count); // sorting reads everything
    }

    [Fact]
    public void The_return_type_decides_where_the_filter_runs()
    {
        using var connection = new SqliteConnection("Data Source=:memory:");
        connection.Open();
        var commands = new List<string>();
        var options = new DbContextOptionsBuilder<Shop>().UseSqlite(connection)
            .LogTo(commands.Add, [RelationalEventId.CommandExecuted]).Options;

        using (var setup = new Shop(options))
        {
            setup.Database.EnsureCreated();
            setup.Products.AddRange(Enumerable.Range(1, 50).Select(i =>
                new Product { Name = $"p{i}", Price = i, Active = true }));
            setup.SaveChanges();
        }

        (int loaded, string sql) Run(Func<Shop, IEnumerable<Product>> query)
        {
            using var shop = new Shop(options);
            commands.Clear();
            Assert.Equal("p5", query(shop).Single().Name);
            return (shop.ChangeTracker.Entries().Count(), Assert.Single(commands));
        }

        var database = Run(shop => ProductQueries.ActiveInDatabase(shop).Where(p => p.Id == 5));
        var memory = Run(shop => ProductQueries.ActiveInMemory(shop).Where(p => p.Id == 5));

        Assert.Equal(1, database.loaded);
        Assert.Equal(50, memory.loaded); // every active product was loaded
        Assert.Contains("\"Id\" = 5", database.sql);
        Assert.DoesNotContain("\"Id\" = 5", memory.sql);
    }
}
```

## Common mistakes

- **Returning a query that uses a closed `DbContext`.** It runs after the context is gone, and throws. Call `ToListAsync` first.
- **Adding to a list while a query over it is running.** It throws.
- **Calling your own method inside a database query.** It cannot be translated to SQL, so EF Core throws in most cases.
- **Expecting an exception at the line with `Where`.** It appears at `ToList`, when the query runs.

## What to say in an interview

1. "`Where` only describes the work. It runs when I call `ToList` or loop."
2. "The method returns `IEnumerable`, so this second filter runs in memory after loading the table. Returning `IQueryable` would put it in the SQL."
3. "I need the result twice, so I will store it in a list once."

Previous: [LINQ Essentials](./linq.md) · Next: [Sharing Collections Safely](./sharing-collections.md)
