---
title: Parsing and Simulation with a Stack
sidebar_position: 3
---

Use a stack when the newest unfinished item must be dealt with first. Brackets, nested text, file paths and calculations all work this way.

## When to use it

Look for these signs in the question:

- Things open and close, or sit inside each other.
- A new item can cancel or change the previous one.
- You must return to an earlier state after finishing an inner part.

## Matching: Valid Parentheses

**Question:** is every bracket closed by the right type, in the right order?

When a bracket opens, push the closing bracket you now expect. When one closes, it must match the top of the stack.

```csharp
public static bool IsValid(string s)
{
    var expected = new Stack<char>();

    foreach (char c in s)
    {
        switch (c)
        {
            case '(': expected.Push(')'); break;
            case '[': expected.Push(']'); break;
            case '{': expected.Push('}'); break;
            default:
                if (!expected.TryPop(out char want) || want != c) return false;
                break;
        }
    }

    return expected.Count == 0;
}
```

There are three ways to fail, and you should test each one:

| Input | Problem |
|---|---|
| `(]` | Wrong type |
| `)` | Nothing was open |
| `(` | Never closed, found by the final check |

Counting is not enough when there are several types. `([)]` has equal counts but is not valid.

**Cost:** O(n) time, O(n) space.

## Nested text: Decode String

**Question:** expand `3[a2[c]]` into `accaccacc`.

At `[`, save the text and the count so far, then start fresh. At `]`, go back to the saved state and add the repeated part.

```csharp
public static string DecodeString(string s)
{
    var saved = new Stack<(StringBuilder Text, int Count)>();
    var current = new StringBuilder();
    int count = 0;

    foreach (char c in s)
    {
        if (char.IsAsciiDigit(c))
        {
            count = count * 10 + (c - '0');
        }
        else if (c == '[')
        {
            saved.Push((current, count));
            current = new StringBuilder();
            count = 0;
        }
        else if (c == ']')
        {
            var (outer, times) = saved.Pop();
            for (int i = 0; i < times; i++) outer.Append(current);
            current = outer;
        }
        else
        {
            current.Append(c);
        }
    }

    return current.ToString();
}
```

**Cost:** the time and space depend on the length of the **output**, which can be far longer than the input. Say this in the interview. For input from outside users, limit the output size, because a short string can expand enough to use up all the memory.

## Paths: Simplify Path

**Question:** shorten a Unix path. `/a/./b/../c/` becomes `/a/c`.

Split on `/` and handle each part. A `..` cancels the previous folder.

```csharp
public static string SimplifyPath(string path)
{
    var folders = new List<string>(); // used as a stack

    foreach (string part in path.Split('/'))
    {
        if (part is "" or ".") continue;

        if (part != "..") folders.Add(part);
        else if (folders.Count > 0) folders.RemoveAt(folders.Count - 1);
    }

    return "/" + string.Join('/', folders);
}
```

A `List<T>` that only changes at its end works as a stack, and it reads out in the right order.

**Security note:** the same logic matters when a user supplies a file name. Input such as `../../secrets` can escape the intended folder, which is called path traversal. In real code, resolve the full path with the platform's own library, then check that it is still inside the allowed folder.

**Cost:** O(n) time, O(n) space.

## Calculations

### Postfix notation

**Question:** evaluate `["2", "1", "+", "3", "*"]`, which means (2 + 1) × 3.

In postfix notation, also called reverse Polish notation, the operator comes after its values. Push numbers, and when you reach an operator, combine the top two.

```csharp
public static int EvaluatePostfix(string[] tokens)
{
    var values = new Stack<int>();

    foreach (string token in tokens)
    {
        if (int.TryParse(token, out int number))
        {
            values.Push(number);
            continue;
        }

        int right = values.Pop(); // the second value comes off first
        int left = values.Pop();
        values.Push(token switch
        {
            "+" => left + right,
            "-" => left - right,
            "*" => left * right,
            "/" => left / right,
            _ => throw new ArgumentException($"Unknown operator: {token}")
        });
    }

    return values.Pop();
}
```

The order matters for subtraction and division. The first value popped is the **right** one.

### Basic Calculator II

**Question:** evaluate text such as `3+2*2` with `+`, `-`, `*` and `/`, but no brackets.

Multiplication and division must happen first. Handle them immediately, and leave additions and subtractions on the stack as signed numbers to add up at the end.

```csharp
public static int Calculate(string s)
{
    var terms = new Stack<int>();
    int number = 0;
    char operation = '+'; // the operator before the current number

    for (int i = 0; i < s.Length; i++)
    {
        char c = s[i];
        if (char.IsAsciiDigit(c)) number = number * 10 + (c - '0');

        bool isLast = i == s.Length - 1;
        if ((!char.IsAsciiDigit(c) && c != ' ') || isLast)
        {
            switch (operation)
            {
                case '+': terms.Push(number); break;
                case '-': terms.Push(-number); break;
                case '*': terms.Push(terms.Pop() * number); break;
                case '/': terms.Push(terms.Pop() / number); break;
            }
            operation = c;
            number = 0;
        }
    }

    return terms.Sum();
}
```

For `3+2*2`:

| Reached | Operator applied | Stack |
|---|---|---|
| `+` | `+` to 3 | 3 |
| `*` | `+` to 2 | 3, 2 |
| End | `*` to 2 | 3, 4 |
| Total | | 7 |

**The most common bug** is losing the last number, because no operator follows it. The `isLast` check handles that, even when the text ends with a space.

**Follow-ups:** only the last term is ever changed, so two variables can replace the stack for O(1) space. For brackets, save the state at `(` and restore it at `)`, just like Decode String.

**Cost:** O(n) time, O(n) space.

## Simulation: Asteroid Collision

**Question:** each number is an asteroid. Its size is the absolute value, and its sign is the direction: positive moves right, negative moves left. When two meet, the smaller one is destroyed, or both if they are equal. What remains?

A collision needs one moving right **followed by** one moving left. Keep the survivors on a stack, and let each new left-moving asteroid fight the top.

```csharp
public static int[] Collide(int[] asteroids)
{
    var survivors = new List<int>(); // used as a stack

    foreach (int asteroid in asteroids)
    {
        bool alive = true;

        while (alive && asteroid < 0 && survivors.Count > 0 && survivors[^1] > 0)
        {
            int top = survivors[^1];
            alive = top < -asteroid; // the new one survives only if it is larger
            if (top <= -asteroid) survivors.RemoveAt(survivors.Count - 1);
        }

        if (alive) survivors.Add(asteroid);
    }

    return survivors.ToArray();
}
```

**Cost:** O(n) time, because each asteroid is added and removed at most once. O(n) space.

## Common mistakes

- **Popping from an empty stack** when the input starts with a closing bracket.
- **Forgetting the final check** that nothing is left open.
- **Reading only one digit** of a number such as `12[a]`.
- **Swapping the two values** for `-` and `/`.
- **Expecting division to round down.** C# drops the decimal part, so `-7 / 2` is `-3`. Python's `//` gives `-4`.

## What to say in an interview

1. "The most recent open item must close first, so I will use a stack."
2. Say what each stack entry means before you write code.
3. "Can I assume the input is valid, or should I report errors?"
4. Test empty input, one item, deep nesting, and input that ends unexpectedly.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Valid Parentheses | Easy | Matching |
| Simplify Path | Medium | Canceling the previous item |
| Evaluate Reverse Polish Notation | Medium | Order of values |
| Decode String | Medium | Saving and restoring state |
| Asteroid Collision | Medium | Fighting the top of the stack |
| Basic Calculator II | Medium | Operator precedence |
| Basic Calculator | Hard | Brackets and signs |

Previous: [Stack and Queue Fundamentals](./fundamentals.md) · Next: [Monotonic Stack and Deque](./monotonic-stack.md)
