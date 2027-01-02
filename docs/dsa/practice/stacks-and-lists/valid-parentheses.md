---
title: Valid Parentheses
sidebar_label: Valid Parentheses (20)
sidebar_position: 1
---

**Problem:** you get a string with only the characters `(`, `)`, `{`, `}`, `[` and `]`. Decide whether the brackets are valid. Every opener must be closed by the same type, in the right order.

[LeetCode 20](https://leetcode.com/problems/valid-parentheses/), Easy. The pattern is covered in [Stacks and queues](../../stacks-queues/fundamentals.md).

```text
"()[]{}"  ->  true
"(]"      ->  false
"{[]}"    ->  true
"([)]"    ->  false
```

## Ask first

- Does the string contain only brackets? (Yes. Ask what to do with other characters, if it does not.)
- Is an empty string valid? (Yes.)
- Do I need to report where it fails, or only true or false?

## Brute force

Keep removing matching pairs `()`, `[]` and `{}` from the string until nothing changes. The string is valid if it ends up empty.

- **Time:** O(n²), because each removal rebuilds the string.
- **Space:** O(n).

## Key insight

The bracket that must be closed first is the **most recent** one that is still open. That is last in, first out, which is a **stack**.

- Opening bracket: push it.
- Closing bracket: the stack must not be empty, and the popped top must be the matching opener.
- At the end: the stack must be empty.

A queue is wrong because it gives the **oldest** opener, and that fails for nested brackets like `{[]}`.

There are three ways to be invalid: the wrong type (`(]`), a closer with nothing open (`)`), and openers left at the end (`(`). An odd length can never pair up, so you can return false at once.

## Walkthrough

Trace on `{[]}`:

| char | action | stack after |
|---|---|---|
| `{` | push | `{` |
| `[` | push | `{ [` |
| `]` | pop `[`, it matches | `{` |
| `}` | pop `{`, it matches | empty |

The stack is empty at the end, so the answer is true. Now `([)]`: push `(`, push `[`, then `)` pops `[`, which is not `(`, so the answer is false.

## Solution

```csharp
public static bool IsValid(string s)
{
    if (s.Length % 2 != 0)
        return false; // an odd length can never pair up

    var pairs = new Dictionary<char, char> { [')'] = '(', [']'] = '[', ['}'] = '{' };
    var stack = new Stack<char>();

    foreach (char c in s)
    {
        if (pairs.TryGetValue(c, out char opener))
        {
            if (stack.Count == 0 || stack.Pop() != opener)
                return false;
        }
        else
        {
            stack.Push(c);
        }
    }

    return stack.Count == 0;
}
```

The full file, with tests, is [ValidParentheses.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/Strings/ValidParentheses.cs).

## Complexity

- **Time: O(n).** Each character is pushed and popped at most once.
- **Space: O(n)** for the stack, for a string of only openers.

## Edge cases

| Case | Expected |
|---|---|
| Empty string | true |
| `"("` | false, an opener is left |
| `")"` | false, a closer with nothing open |
| `"(()"` | false, the stack is not empty at the end |
| `"{[]}"` | true, nested |
| `"([)]"` | false, wrong order |

## Say it aloud

> "I need to check that every bracket is closed by the same type, in the right order. Can the string contain other characters? I will assume only brackets, and that an empty string is valid.
>
> The most recent unclosed opener must be the first one closed. That is last in, first out, so I use a stack. When I see an opener, I push it. When I see a closer, the stack must not be empty, and the top must be the matching opener, so I pop and compare. At the end, the stack must be empty, otherwise some openers were never closed.
>
> A queue would be wrong, because it gives the oldest opener, and that fails on nested brackets. Time is O(n) and space is O(n). I can also return false at once for an odd length. Let me test an empty string, a lone closer, and `(()`."

## Common mistakes

- **Using a queue or a list as a queue.** It gives the wrong order.
- **Popping from an empty stack** when a closer comes first.
- **Forgetting the final empty check**, so `(` passes.
- **Comparing counts only.** `([)]` has matching counts but is invalid.
- **Not handling the mapping in one place**, which leads to long `if` chains.

## Follow-ups

- **Generate Parentheses (22):** backtracking that builds only valid strings.
- **Longest Valid Parentheses (32):** a stack of indexes, or two counters.
- **Minimum Add to Make Parentheses Valid (921):** a counter is enough.
- **Valid Parenthesis String (678):** a wildcard `*`, tracked as a range of open counts.
