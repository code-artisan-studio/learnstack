---
title: Iterators and Async Streams
sidebar_position: 3
---

An iterator produces items **one at a time, when asked**. You can process a file larger than your memory, or a sequence that never ends. All of LINQ is built on this idea.

## What foreach really does

`foreach` works with two interfaces:

- `IEnumerable<T>`: something you can loop over. It creates an enumerator.
- `IEnumerator<T>`: one position in one loop, with `MoveNext()` and `Current`.

```csharp
public static class ForEachByHand
{
    public static int Sum(IEnumerable<int> numbers)
    {
        int sum = 0;
        using IEnumerator<int> position = numbers.GetEnumerator();
        while (position.MoveNext())
            sum += position.Current;
        return sum;
    }
}
```

The `using` matters. It releases files or connections, even if the loop stops early.

## yield return

Writing an enumerator by hand is long. With `yield return`, the compiler does it for you:

```csharp
public static class Sequences
{
    public static IEnumerable<long> Fibonacci()
    {
        long current = 0, next = 1;
        while (true) // safe: it runs only as far as the caller asks
        {
            yield return current;
            (current, next) = (next, current + next);
        }
    }

    public static IEnumerable<string> Lines(TextReader reader, Action onClosed)
    {
        try
        {
            while (reader.ReadLine() is { } line)
                yield return line;
        }
        finally
        {
            onClosed(); // also runs when the caller stops early
        }
    }
}
```

**The method does not run when you call it.** It runs when someone starts looping, stops at each `yield return`, and continues at the next request.

| Caller | Iterator |
|---|---|
| Calls `Fibonacci()` | Nothing runs yet |
| Asks for the first item | Runs until `yield return`, gives 0, stops |
| Asks for the second | Continues from there, gives 1, stops |
| Leaves the loop | Runs any `finally` block, and ends |

## The late check trap

Because nothing runs at the call, **a check at the top does not run either**. The error appears later, far from the mistake.

Split the method: check in a normal method, then call the iterator.

```csharp
public static class Paging
{
    public static IEnumerable<T[]> InPages<T>(this IEnumerable<T> source, int size)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(size); // runs at the call
        return Iterate(source, size);

        static IEnumerable<T[]> Iterate(IEnumerable<T> source, int size)
        {
            var page = new List<T>(size);
            foreach (T item in source)
            {
                page.Add(item);
                if (page.Count < size) continue;

                yield return page.ToArray();
                page.Clear();
            }

            if (page.Count > 0) yield return page.ToArray(); // the last, shorter page
        }
    }
}
```

This is a common interview question. Two details to point out:

- **Each page is a new array.** Returning the same list again would change pages that the caller has kept.
- **The last page may be shorter.** Forgetting it is the usual bug.

.NET includes this as `Chunk`. Say so, then write your own if asked.

## Async streams

What if getting the next item needs waiting, such as reading pages from a web service? `IAsyncEnumerable<T>` combines `yield return` with `await`.

**Question:** a service returns 100 orders at a time, with a token for the next page. Give the caller one simple sequence.

```csharp
public record Page<T>(IReadOnlyList<T> Items, string? NextToken);

public class OrderClient(Func<string?, CancellationToken, Task<Page<string>>> getPage)
{
    public async IAsyncEnumerable<string> GetAllAsync(
        [EnumeratorCancellation] CancellationToken stop = default)
    {
        string? token = null;
        do
        {
            Page<string> page = await getPage(token, stop);
            foreach (string order in page.Items)
                yield return order;
            token = page.NextToken;
        }
        while (token is not null);
    }
}
```

The caller uses `await foreach`:

```csharp
public static class OrderSearch
{
    public static async Task<string?> FindFirstAsync(OrderClient client, string start, CancellationToken stop)
    {
        await foreach (string order in client.GetAllAsync(stop))
            if (order.StartsWith(start, StringComparison.Ordinal))
                return order; // later pages are never requested
        return null;
    }
}
```

- **Memory stays small**, because only one page is held at a time.
- **Stopping early saves requests.**
- `[EnumeratorCancellation]` connects a token given with `WithCancellation` to this parameter.

**Compare the three return types:**

| Type | The caller gets |
|---|---|
| `Task<List<T>>` | Everything at once, after waiting for all of it |
| `IEnumerable<T>` | One item at a time, blocking the thread while waiting |
| `IAsyncEnumerable<T>` | One item at a time, without blocking |

## The tests

```csharp
public class IteratorTests
{
    [Fact]
    public void An_endless_sequence_is_safe_when_you_take_a_part()
    {
        Assert.Equal([0, 1, 1, 2, 3, 5, 8], Sequences.Fibonacci().Take(7));
        Assert.Equal(6, ForEachByHand.Sum([1, 2, 3]));
    }

    [Fact]
    public void Stopping_early_still_closes_the_file()
    {
        bool closed = false;
        var reader = new StringReader("one\ntwo\nthree");

        Assert.Equal("one", Sequences.Lines(reader, () => closed = true).First());

        Assert.True(closed);
        Assert.Equal("two", reader.ReadLine()); // only one line was read
    }

    [Fact]
    public void Pages_are_separate_and_the_last_may_be_short()
    {
        int[][] pages = Enumerable.Range(1, 7).InPages(3).ToArray();
        Assert.Equal([[1, 2, 3], [4, 5, 6], [7]], pages);
        Assert.Empty(Array.Empty<int>().InPages(3));
    }

    [Fact]
    public void A_wrong_size_fails_at_the_call()
    {
        // The result is never used, so only a check outside the iterator can throw.
        Assert.Throws<ArgumentOutOfRangeException>(() => { _ = new[] { 1 }.InPages(0); });
    }

    [Fact]
    public async Task Pages_are_requested_only_when_needed()
    {
        var requested = new List<string?>();
        var client = new OrderClient((token, _) =>
        {
            requested.Add(token);
            return Task.FromResult(token switch
            {
                null => new Page<string>(["a1", "a2"], "p2"),
                "p2" => new Page<string>(["b1"], "p3"),
                _ => new Page<string>(["c1"], null)
            });
        });

        Assert.Equal("b1", await OrderSearch.FindFirstAsync(client, "b", default));
        Assert.Equal([null, "p2"], requested);

        requested.Clear();
        Assert.Null(await OrderSearch.FindFirstAsync(client, "z", default));
        Assert.Equal(3, requested.Count);
    }
}
```

## Common mistakes

- **Looping twice over an iterator.** The whole method runs again. See [How LINQ Runs](./linq-execution.md).
- **Returning an iterator over a closed resource.** If a `using` is in the calling method, the file is closed before the first item is read.
- **Returning null instead of an empty sequence.** `foreach` over null throws.
- **Using `yield return` for a small list** that is already in memory. Return the list.

## What to say in an interview

1. "This returns items as they are needed, so memory does not grow with the input."
2. "Checks inside an iterator run late, so I put them in a separate method."
3. "The next page needs a network call, so I would return `IAsyncEnumerable`."

Previous: [Choosing a Collection](./choosing-collections.md) · Next: [LINQ Essentials](./linq.md)
