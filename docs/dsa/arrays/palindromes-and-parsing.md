---
title: Palindromes and String Parsing
sidebar_position: 8
---

These questions look simple, which is the point. Interviewers use them to see whether you find the edge cases before they do.

## Palindromes

A palindrome reads the same in both directions. There are two approaches:

| Task | Approach |
|---|---|
| **Check** whether a string is a palindrome | Move inward from both ends |
| **Find** palindromes inside a string | Move outward from each center |

### Checking: Valid Palindrome

**Question:** ignoring case and anything that is not a letter or digit, is the string a palindrome?

```csharp
public static bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;

    while (left < right)
    {
        if (!char.IsLetterOrDigit(s[left])) left++;
        else if (!char.IsLetterOrDigit(s[right])) right--;
        else
        {
            if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right]))
                return false;
            left++;
            right--;
        }
    }

    return true;
}
```

**Cost:** O(n) time, O(1) space. Building a cleaned, reversed copy also works but uses O(n) space.

### Finding: Longest Palindromic Substring

**Question:** return the longest substring that is a palindrome.

Checking every substring costs O(n³). Instead, treat each position as a center and expand while both sides match.

A palindrome of odd length, such as `aba`, has one character at its center. One of even length, such as `abba`, has its center between two characters. Try both at every position.

```csharp
public static string LongestPalindrome(string s)
{
    int start = 0, length = 0;

    for (int center = 0; center < s.Length; center++)
    {
        Expand(center, center);     // odd length
        Expand(center, center + 1); // even length
    }

    return s.Substring(start, length);

    void Expand(int left, int right)
    {
        while (left >= 0 && right < s.Length && s[left] == s[right])
        {
            left--;
            right++;
        }

        // The loop stops one step past the palindrome on each side.
        int found = right - left - 1;
        if (found > length)
        {
            length = found;
            start = left + 1;
        }
    }
}
```

**Cost:** O(n²) time, because there are about 2n centers and each can expand up to n steps. O(1) extra space.

Manacher's algorithm solves this in O(n). It is worth mentioning, but interviewers rarely expect you to write it.

## String parsing

Parsing means reading text and turning it into a value. A reliable method is to keep one index and handle each part of the input in order.

### Worked problem: String to Integer (atoi)

**Question:** convert text to a 32-bit integer, using these rules:

1. Skip leading spaces.
2. Read an optional `+` or `-`.
3. Read digits until something else appears.
4. If the result is out of range, return the nearest limit.
5. If there are no digits, return 0.

```csharp
public static int ParseInt(string s)
{
    int i = 0;
    while (i < s.Length && s[i] == ' ') i++;

    int sign = 1;
    if (i < s.Length && (s[i] == '+' || s[i] == '-'))
    {
        if (s[i] == '-') sign = -1;
        i++;
    }

    int value = 0;
    while (i < s.Length && s[i] >= '0' && s[i] <= '9')
    {
        int digit = s[i] - '0';

        // Check before multiplying, because afterward is too late.
        if (value > (int.MaxValue - digit) / 10)
            return sign == 1 ? int.MaxValue : int.MinValue;

        value = value * 10 + digit;
        i++;
    }

    return sign * value;
}
```

| Input | Result | Rule tested |
|---|---|---|
| `"   -42"` | -42 | Spaces, then a sign |
| `"4193 with words"` | 4193 | Stops at the first non-digit |
| `"words 987"` | 0 | No digits at the start |
| `"+-12"` | 0 | Only one sign is allowed |
| `"2147483648"` | 2147483647 | One above the largest value |
| `"-2147483648"` | -2147483648 | The smallest value |

**Cost:** O(n) time, O(1) space.

### How the overflow check works

We need `value × 10 + digit` to stay within `int.MaxValue`. Calculating it first could overflow, so rearrange it to `value > (int.MaxValue - digit) / 10`, which cannot.

The smallest `int` is one further from zero than the largest. So -2147483648 trips the check too, but the limit returned is exactly the right answer.

Using a `long` is simpler, but a long enough input can overflow that too unless you stop early. Many interviewers will ask for a version without it.

## Common mistakes

- **Forgetting even-length palindromes.** Always test `"bb"`.
- **Checking for overflow too late.** C# wraps around silently by default, so the bad value looks normal.
- **Using `char.IsDigit` to parse.** It also accepts digits from other scripts, and subtracting `'0'` from those gives a wrong value.
- **Reading past the end.** Check `i < s.Length` before every `s[i]`.
- **Coding before the rules are clear.** Ask about spaces, signs, decimals and invalid input first.

## What to say in an interview

1. For parsing: "Let me list the input rules and edge cases before I write anything."
2. For palindromes: "Each palindrome has a center, so I will expand from all of them."
3. Explain how you prevent overflow, without waiting to be asked.
4. Test an empty string, one character, only spaces, and the largest and smallest values.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Valid Palindrome | Easy | Skipping characters |
| Valid Palindrome II | Easy | Allowing one removal |
| Longest Palindromic Substring | Medium | Expanding from centers |
| Palindromic Substrings | Medium | Counting with the same method |
| String to Integer (atoi) | Medium | Rules and overflow |
| Valid Number | Hard | Tracking state while parsing |

Previous: [Matrix Traversal](./matrix-traversal.md) · Next: [Encoding and Decoding Strings](./encoding-and-decoding.md)
