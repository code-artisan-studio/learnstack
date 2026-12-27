---
title: Numbers and Probability
sidebar_position: 2
---

Math questions in interviews rarely need advanced math. They test careful handling of digits, limits and chance. A few standard techniques cover most of them.

## Working with digits

Two operations take a number apart:

- `n % 10` gives the last digit.
- `n / 10` removes it.

### Reverse Integer

**Question:** reverse the digits of a 32-bit integer. Return 0 if the result does not fit.

```csharp
public static int ReverseInteger(int x)
{
    int result = 0;

    while (x != 0)
    {
        int digit = x % 10; // negative when x is negative
        x /= 10;

        if (result > int.MaxValue / 10 || result < int.MinValue / 10) return 0;
        result = result * 10 + digit;
    }

    return result;
}
```

**Is that check complete?** It does not test the last digit when `result` equals the limit exactly. It is still safe here: a 10-digit input starts with 1 or 2, so the final digit added is at most 2, and the limits end in 7 and 8. In general code, check the digit too, as in [atoi](../arrays/palindromes-and-parsing.md).

In C#, `-123 % 10` is `-3`, so negative numbers work without extra code. In Python, `%` behaves differently.

## Fast powers

**Question:** calculate x to the power n in O(log n) steps.

Multiplying n times is too slow. Note that x⁸ needs only three squarings: x², x⁴, x⁸. Go through the bits of n, and multiply in the powers you need.

```csharp
public static double Power(double x, int n)
{
    long exponent = Math.Abs((long)n);
    double result = 1;

    while (exponent > 0)
    {
        if (exponent % 2 == 1) result *= x;
        x *= x;
        exponent /= 2;
    }

    return n < 0 ? 1 / result : result;
}
```

**Why `long`?** The smallest `int` has no positive match, so `Math.Abs(int.MinValue)` throws an exception. This is the edge case interviewers look for.

For an integer square root, use [binary search](../searching/binary-search.md) to find the largest value whose square is not too big. Compare using `long`, or divide instead of multiplying.

## Divisors and primes

### Greatest common divisor

Euclid's method: the greatest common divisor (GCD) of a and b is the same as that of b and `a % b`.

```csharp
public static int Gcd(int a, int b)
{
    while (b != 0) (a, b) = (b, a % b);
    return a;
}
```

**Cost:** O(log(min(a, b))) time.

The least common multiple is `a / Gcd(a, b) * b`. Divide first to avoid overflow.

### Count Primes

**Question:** how many primes are smaller than n?

The Sieve of Eratosthenes crosses out the multiples of each prime.

```csharp
public static int CountPrimes(int n)
{
    if (n < 3) return 0;

    var composite = new bool[n];
    int count = 0;

    for (int i = 2; i < n; i++)
    {
        if (composite[i]) continue;

        count++;
        for (long multiple = (long)i * i; multiple < n; multiple += i)
            composite[multiple] = true;
    }

    return count;
}
```

**Why start at i × i?** Smaller multiples were already crossed out by smaller primes.

**Cost:** O(n log log n) time, O(n) space. To test only one number, try divisors up to its square root.

## Counting

| Question | Formula | Example |
|---|---|---|
| Orders of n items | n! | 3 items: 6 |
| Ordered choices of k from n | n! / (n - k)! | 2 of 4: 12 |
| Unordered choices of k from n | n! / (k! × (n - k)!) | 2 of 4: 6 |
| Subsets of n items | 2ⁿ | 3 items: 8 |

Calculate "n choose k" without factorials, which overflow quickly:

```csharp
public static long Choose(int n, int k)
{
    if (k < 0 || k > n) return 0;
    k = Math.Min(k, n - k);

    long result = 1;
    for (int i = 1; i <= k; i++)
        result = result * (n - k + i) / i; // always divides exactly

    return result;
}
```

**Example:** a robot in a 3 × 7 grid moves right 6 times and down 2 times. The number of paths is "8 choose 2", which is 28.

## Probability essentials

- **Both A and B**, when independent: multiply.
- **A or B**, when they cannot both happen: add.
- **At least one:** calculate 1 minus the chance of none. This is often the easiest route.
- **Expected value:** multiply each result by its chance, then add them up.
- **Waiting time:** if something happens with chance p each time, it takes 1/p tries on average.

**Example:** what is the chance of at least one 6 in four rolls of a die? The chance of none is (5/6)⁴, about 0.48. So the answer is about 0.52.

**Why engineers need this:** suppose a request calls 100 servers, and each is slow 1% of the time. The chance that at least one is slow is 1 - 0.99¹⁰⁰, about 63%. Rare delays become common at scale.

### The birthday problem

With 365 days, only 23 people are needed for a better than even chance that two share a birthday. In general, random collisions become likely after about √N items, not N.

So a random 32-bit ID, with about 4 billion values, is likely to repeat after only about 77,000 items. That is why unique IDs use around 128 bits.

## Fair random choices

### Shuffle an Array

**Question:** shuffle so that every order is equally likely.

The Fisher-Yates method: for each position from the end, swap with a random position **at or before** it.

```csharp
public static void Shuffle(int[] nums)
{
    for (int i = nums.Length - 1; i > 0; i--)
    {
        int j = Random.Shared.Next(i + 1); // 0 to i, including i
        (nums[i], nums[j]) = (nums[j], nums[i]);
    }
}
```

**Why not swap with any position?** That gives nⁿ equally likely results, which cannot be divided evenly among n! orders. Some orders would come up more often.

Sorting with a random comparison is also unfair, and may break the sort. In .NET 8 and later, use `Random.Shared.Shuffle`.

### Reservoir sampling

**Question:** choose k random items from a stream of unknown length, using O(k) memory.

Keep the first k. For item number i after that, keep it with chance k/i, replacing a random saved one.

```csharp
public static List<int> Sample(IEnumerable<int> stream, int k)
{
    var chosen = new List<int>(k);
    int seen = 0;

    foreach (int item in stream)
    {
        seen++;
        if (chosen.Count < k)
        {
            chosen.Add(item);
            continue;
        }

        int slot = Random.Shared.Next(seen); // 0 to seen - 1
        if (slot < k) chosen[slot] = item;
    }

    return chosen;
}
```

**Why is it fair for k = 1?** Item i is chosen with chance 1/i. It then survives item i + 1 with chance i/(i + 1), and so on. Multiplied together, everything cancels except 1/n.

This is useful for sampling logs or traces.

### Weighted choice

To choose an index in proportion to its weight, build [prefix sums](../arrays/prefix-sums.md), pick a random number below the total, and [binary search](../searching/binary-search.md) for the first prefix sum greater than it. Load balancers and A/B tests use this idea.

### Random is not secure

`Random` is predictable. Never use it for passwords, tokens or keys. Use `RandomNumberGenerator` in C#.

## Common mistakes

- **Ignoring the smallest `int`.** Its positive version does not fit.
- **Comparing `double` values with `==`.** Check that the difference is small instead.
- **Dividing whole numbers by accident.** `1 / 2` is 0.
- **Multiplying first, then dividing,** when the product can overflow.

## What to say in an interview

1. "What range can the input have? Can it be zero or negative?"
2. "It is easier to calculate the chance that it never happens."
3. "I will check for overflow before multiplying."
4. Test 0, 1, negative values, and the smallest and largest `int`.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Happy Number | Easy | Digits, and [finding a cycle](../linked-lists/fast-and-slow-pointers.md) |
| Sqrt(x) | Easy | Binary search |
| Reverse Integer | Medium | Overflow |
| Pow(x, n) | Medium | Repeated squaring |
| Count Primes | Medium | Sieve |
| Multiply Strings | Medium | Digit by digit |
| Shuffle an Array | Medium | Fair shuffling |
| Random Pick with Weight | Medium | Prefix sums and binary search |

Next: [Bit Manipulation and Geometry](./bits-and-geometry.md)
