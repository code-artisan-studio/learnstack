---
title: Reverse Integer
sidebar_label: Reverse Integer (7)
sidebar_position: 4
---

**Problem:** reverse the digits of a signed 32-bit integer. If the result does not fit in a signed 32-bit integer, return 0. Assume you cannot store larger numbers than 32 bits.

[LeetCode 7](https://leetcode.com/problems/reverse-integer/), Medium. The pattern is covered in [Numbers and probability](../../math/numbers-and-probability.md).

```text
123    ->  321
-123   ->  -321
120    ->  21
1534236469  ->  0     (the reversed number is too big)
```

## Ask first

- What should happen on overflow? (Return 0.)
- Can the input be negative? (Yes, and the sign stays.)
- Can I use 64-bit numbers? (The problem says no. Ask, because it decides the solution.)
- What about trailing zeros? (They disappear: 120 becomes 21.)

## Brute force

Convert to a string, reverse it, and parse it back, checking for overflow with a `try` or a 64-bit number.

- **Time:** O(d), where `d` is the number of digits.
- **Space:** O(d) for the string.

It works, but it depends on parsing failures, and interviewers usually want the arithmetic version.

## Key insight

Peel digits off the end with arithmetic and build the answer from the front:

- The last digit is `x % 10`.
- Remove it with `x /= 10`.
- Add it to the answer with `result = result * 10 + digit`.

The trap is **overflow**. An `int` wraps silently, so checking after the formula is too late. Check **before** you multiply:

- If `result > int.MaxValue / 10`, the next step must overflow.
- If `result == int.MaxValue / 10` and `digit > 7`, it also overflows. (`int.MaxValue` ends in 7.)
- The same checks apply for negatives, against `int.MinValue / 10` and `-8`.

Negative numbers need no special code, because in C# `-123 % 10` is `-3`, so the digits come out negative. Never negate `x`, because `-int.MinValue` overflows.

## Walkthrough

Trace on `123`:

| x before | digit | x after | result after |
|---|---|---|---|
| 123 | 3 | 12 | 3 |
| 12 | 2 | 1 | 32 |
| 1 | 1 | 0 | 321 |

Result: 321. Now `1534236469`. The digits peel off as 9, 6, 4, 6, 3, 2, 4, 3, 5, so `result` reaches `964632435` after nine steps. The last digit is 1. Because `964632435` is greater than `int.MaxValue / 10` (`214748364`), the check fires before the multiply, and the answer is 0.

## Solution

```csharp
public static int Reverse(int x)
{
    int result = 0;

    while (x != 0)
    {
        int digit = x % 10;
        x /= 10;

        if (result > int.MaxValue / 10 || (result == int.MaxValue / 10 && digit > 7))
            return 0;

        if (result < int.MinValue / 10 || (result == int.MinValue / 10 && digit < -8))
            return 0;

        result = result * 10 + digit;
    }

    return result;
}
```

If the problem allows 64-bit numbers, the simplest safe version computes in `long` and returns 0 when the result does not fit in an `int`. The full file has both versions, with tests: [ReverseInteger.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Numbers/ReverseInteger.cs).

## Complexity

- **Time: O(log x).** One step per digit, and the number of digits is about `log10(x)`.
- **Space: O(1).**

## Edge cases

| Case | Expected |
|---|---|
| Zero | 0 |
| Trailing zeros, `120` | 21 |
| Negative, `-123` | -321 |
| Reversed value overflows | 0 |
| `int.MinValue` | 0, and no crash from negating it |

## Say it aloud

> "I reverse the digits, and return 0 if the result does not fit in 32 bits. Am I allowed to use 64-bit numbers? I will assume not.
>
> The easy way is a string: reverse it and parse it. That works, but I would rather do it with arithmetic. I take the last digit with modulo ten, remove it with integer division, and build the result by multiplying by ten and adding the digit. Negative numbers work by themselves, because the remainder keeps the sign in C#. I never negate the input, because the minimum integer has no positive twin.
>
> The risk is overflow. An integer wraps silently, so I check before I multiply: if the result is already bigger than the maximum divided by ten, the next step must overflow, and I return 0. The same applies on the negative side.
>
> Time is O(number of digits) and space is O(1). I will test zero, a trailing zero, a negative number, and an overflow case."

## Common mistakes

- **Checking overflow after the multiply.** The value has already wrapped.
- **Negating a negative input** and crashing on `int.MinValue`.
- **Handling the sign by hand** when `%` and `/` already keep it.
- **Forgetting that trailing zeros vanish.**
- **Using a `long` without asking** when the problem says not to.

## Follow-ups

- **String to Integer, atoi (8):** the same overflow checks, plus parsing rules.
- **Palindrome Number (9):** reverse half of the number.
- **Integer overflow in real code:** use `checked` arithmetic, or a wider type.
