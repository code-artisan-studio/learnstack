---
title: LINQ Essentials
sidebar_position: 4
---

LINQ lets you say **what** you want from a collection instead of writing **how** to loop. Used well, it is shorter and clearer. Interviewers like it for data questions, as long as you know what each step costs.

## The methods you need most

| Need | Method |
|---|---|
| Keep some items | `Where` |
| Change each item | `Select` |
| Flatten lists inside a list | `SelectMany` |
| Sort | `OrderBy`, `ThenBy`, and `OrderByDescending` |
| Group | `GroupBy`, or `ToLookup` |
| Count for each key | `CountBy` (.NET 9 and later) |
| Combine two lists | `Join`, `LeftJoin` (.NET 10 and later), `Zip` |
| The item with the largest value | `MaxBy`, `MinBy` |
| Test | `Any`, `All`, `Contains` |
| Remove duplicates | `Distinct`, `DistinctBy` |
| Split into groups of a fixed size | `Chunk` |

## Asking for one item

| Method | No match | Several matches |
|---|---|---|
| `First` | Throws | The first one |
| `FirstOrDefault` | The default, such as `null` or `0` | The first one |
| `Single` | Throws | **Throws** |
| `SingleOrDefault` | The default | **Throws** |

**Use `Single` when more than one would be a bug**, such as finding a user by ID. It shows problems instead of hiding them.

Be careful with numbers: `FirstOrDefault` on an `int` list returns `0`, which may look like a real value.

## Worked problem: top products in each category

**Question:** from a list of sales, find the three products with the highest revenue in each category.

Say the steps aloud before writing:

1. Add up the revenue for each product.
2. Group the products by category.
3. Sort each group and take three.

```csharp
public record Sale(string Category, string Product, int Quantity, decimal Price);

public record ProductRevenue(string Category, string Product, decimal Revenue);

public static class SalesReport
{
    public static Dictionary<string, List<ProductRevenue>> TopProducts(IEnumerable<Sale> sales, int count) =>
        sales
            .GroupBy(sale => (sale.Category, sale.Product))
            .Select(group => new ProductRevenue(
                group.Key.Category,
                group.Key.Product,
                group.Sum(sale => sale.Quantity * sale.Price)))
            .GroupBy(product => product.Category)
            .ToDictionary(
                category => category.Key,
                category => category
                    .OrderByDescending(product => product.Revenue)
                    .ThenBy(product => product.Product) // a fixed order for equal revenue
                    .Take(count)
                    .ToList());
}
```

**Cost:** O(n) for adding up, plus sorting the products in each category: O(n + p log p) for p products.

**Points to mention**

- A **tuple works as a key**, because tuples compare by value.
- **`ThenBy` makes the result predictable** when two products are equal. Without it, tests may fail at random.
- **Follow-up:** with millions of products and a small `count`, `Take` after `OrderBy` is already optimized to avoid a full sort. For data that does not fit in memory, use a [heap](../../../dsa/trees/heaps.md) of size `count`.

## Worked problem: customers without orders

**Question:** list every customer with their number of orders, including those with none.

`Join` keeps only matches, so customers without orders disappear. `GroupJoin` keeps them all:

```csharp
public record Customer(int Id, string Name);
public record Order(int Id, int CustomerId, decimal Total);

public static class CustomerReport
{
    public static List<(string Name, int Orders, decimal Total)> Summary(
        IEnumerable<Customer> customers, IEnumerable<Order> orders) =>
        customers
            .GroupJoin(orders,
                customer => customer.Id,
                order => order.CustomerId,
                (customer, own) => (customer, own: own.ToList()))
            .Select(row => (row.customer.Name, row.own.Count, row.own.Sum(order => order.Total)))
            .ToList();

    public static List<string> WithoutOrders(IEnumerable<Customer> customers, IEnumerable<Order> orders)
    {
        HashSet<int> buyers = orders.Select(order => order.CustomerId).ToHashSet();
        return customers.Where(customer => !buyers.Contains(customer.Id))
            .Select(customer => customer.Name).ToList();
    }
}
```

**The trap in the second method** is `customers.Where(c => !orders.Any(o => o.CustomerId == c.Id))`. It is short and correct, but it searches all orders for each customer: O(n × m). Building the set first makes it O(n + m).

## GroupBy, ToLookup and ToDictionary

| | `GroupBy` | `ToLookup` | `ToDictionary` |
|---|---|---|---|
| Runs | When you loop | At once | At once |
| Several values for a key | Yes | Yes | **Throws** |
| Missing key | | An empty sequence | Throws |

A `Lookup` is useful when you read groups by key many times.

## The tests

```csharp
public class LinqTests
{
    [Fact]
    public void Finds_the_top_products_in_each_category()
    {
        Sale[] sales =
        [
            new("books", "atlas", 1, 30), new("books", "novel", 2, 10), new("books", "novel", 1, 10),
            new("books", "diary", 1, 5), new("toys", "robot", 1, 50)
        ];

        var top = SalesReport.TopProducts(sales, 2);

        // Atlas and novel both have 30, so the name decides.
        Assert.Equal(["atlas", "novel"], top["books"].Select(p => p.Product));
        Assert.Equal(30, top["books"][1].Revenue);
        Assert.Single(top["toys"]);
        Assert.Empty(SalesReport.TopProducts([], 2));
    }

    [Fact]
    public void Customers_without_orders_are_kept()
    {
        Customer[] customers = [new(1, "Sam"), new(2, "Kim")];
        Order[] orders = [new(10, 1, 20), new(11, 1, 5)];

        Assert.Equal([("Sam", 2, 25m), ("Kim", 0, 0m)], CustomerReport.Summary(customers, orders));
        Assert.Equal(["Kim"], CustomerReport.WithoutOrders(customers, orders));
    }

    [Fact]
    public void Methods_for_one_item_differ()
    {
        int[] numbers = [5, 7, 7];

        Assert.Equal(7, numbers.First(n => n > 5));
        Assert.Throws<InvalidOperationException>(() => numbers.Single(n => n > 5));
        Assert.Equal(0, numbers.FirstOrDefault(n => n > 100));
        Assert.Throws<InvalidOperationException>(() => numbers.First(n => n > 100));
    }

    [Fact]
    public void Grouping_methods_differ()
    {
        string[] words = ["apple", "avocado", "banana"];

        ILookup<char, string> lookup = words.ToLookup(word => word[0]);
        Assert.Equal(2, lookup['a'].Count());
        Assert.Empty(lookup['z']);
        Assert.Throws<ArgumentException>(() => words.ToDictionary(word => word[0]));
        Assert.Equal(2, words.CountBy(word => word[0]).Single(pair => pair.Key == 'a').Value);
        Assert.True(Array.Empty<int>().All(n => n > 0)); // true for an empty list
    }
}
```

## Common mistakes

- **`Count() > 0` to check for items.** `Any()` can stop at the first one.
- **`OrderBy(...).First()` to find the largest or smallest.** `MaxBy` and `MinBy` say what you mean.
- **`OrderBy` twice.** The second replaces the first. Use `ThenBy`.
- **`Max` or `Average` on an empty list of numbers.** They throw. `Sum` returns 0.
- **Changing things inside `Select`.** Use a normal loop for actions.
- **One very long query.** Name the steps, or write a loop.

## What to say in an interview

1. "I will group by category and product first, then rank within each category."
2. "I use `Single`, because two users with one ID would be a bug that I want to see."
3. "The version with `Any` inside `Where` is O(n × m), so I will build a `HashSet` first."

Previous: [Iterators and Async Streams](./iterators.md) · Next: [How LINQ Runs](./linq-execution.md)
