---
title: Encoding and Decoding Strings
sidebar_position: 9
---

Encoding turns data into a single string so it can be stored or sent. Decoding must recover exactly the original, whatever characters it contains.

## When it comes up

- Turning a list of strings into one string and back.
- Compressing repeated characters.
- Saving a structure such as a tree as text.
- Follow-up discussions about network messages and file formats.

## Why a simple separator fails

Joining with a comma seems to work until the data contains a comma:

| Original list | Joined | Problem |
|---|---|---|
| `["a,b", "c"]` | `a,b,c` | Same output as the next row |
| `["a", "b", "c"]` | `a,b,c` | Same output as the row above |

Once two inputs share the same output, no decoder can tell them apart. Choosing a rarer character only makes the bug rarer.

There are two reliable fixes:

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| **Length prefix** | Write each item's length before it | Decoder can jump straight to the next item | Length must be known first |
| **Escaping** | Mark any separator that is part of the data | Easy to read, and works on a stream | Every character must be checked |

## Worked problem: Encode and Decode Strings

**Question:** write a pair of functions that convert a list of strings to one string and back.

Write each item as its length, a `#`, and then the text. `["hi", "a#b"]` becomes `2#hi3#a#b`.

```csharp
public static string Encode(IList<string> items)
{
    var result = new StringBuilder();

    foreach (string item in items)
        result.Append(item.Length).Append('#').Append(item);

    return result.ToString();
}

public static IList<string> Decode(string text)
{
    var items = new List<string>();
    int i = 0;

    while (i < text.Length)
    {
        int hash = text.IndexOf('#', i);
        int length = int.Parse(text.AsSpan(i, hash - i));

        items.Add(text.Substring(hash + 1, length));
        i = hash + 1 + length;
    }

    return items;
}
```

**Why a `#` inside the data is safe:** the decoder looks for `#` only where a length is expected. It then reads that exact number of characters without inspecting them.

**Why the `#` is needed at all:** without it, an item that starts with a digit is ambiguous. `12ab` could mean a length of 1 or 12.

An empty string becomes `0#`, so a list holding one empty string differs from an empty list.

**Cost:** O(n) time for each direction, where n is the total number of characters. The output uses O(n) space.

## The same task with escaping

End each item with `,`. Put `\` before any `,` or `\` that belongs to the data.

```csharp
public static string EncodeEscaped(IList<string> items)
{
    var result = new StringBuilder();

    foreach (string item in items)
    {
        foreach (char c in item)
        {
            if (c is ',' or '\\') result.Append('\\');
            result.Append(c);
        }
        result.Append(',');
    }

    return result.ToString();
}

public static IList<string> DecodeEscaped(string text)
{
    var items = new List<string>();
    var current = new StringBuilder();

    for (int i = 0; i < text.Length; i++)
    {
        if (text[i] == '\\')
        {
            i++; // take the next character as it is
            current.Append(text[i]);
        }
        else if (text[i] == ',')
        {
            items.Add(current.ToString());
            current.Clear();
        }
        else
        {
            current.Append(text[i]);
        }
    }

    return items;
}
```

The escape character must itself be escaped. Forgetting this is the most common bug in this approach.

## Worked problem: String Compression

**Question:** replace each run of repeated characters with the character and its count, in place. Leave out the count when it is 1. Return the new length.

`a a b b b c` becomes `a 2 b 3 c`, and the function returns 5.

Use one pointer to read and one to [write](./two-pointers.md).

```csharp
public static int Compress(char[] chars)
{
    int write = 0, read = 0;

    while (read < chars.Length)
    {
        char current = chars[read];
        int runStart = read;
        while (read < chars.Length && chars[read] == current) read++;

        chars[write++] = current;

        int count = read - runStart;
        if (count > 1)
            foreach (char digit in count.ToString())
                chars[write++] = digit;
    }

    return write;
}
```

**Why writing never overtakes reading:** a run of 2 or more needs at least as many cells as its character plus the digits of its count. A run of 2 becomes 2 characters, and a run of 10 becomes 3.

**Cost:** O(n) time, O(1) extra space.

This method is called **run-length encoding**. It works well on data with long runs, such as simple images, and does little for ordinary text.

## Common mistakes

- **Relying on a character that "will never appear".** Ask what the input can contain, and assume anything.
- **Reading only one digit** of a length or count. Test with 10 or more.
- **Losing empty strings.** Test `[]`, `[""]` and `["", ""]`. All three must decode correctly.
- **Mixing characters and bytes.** A length in `char` values differs from a length in UTF-8 bytes. For network messages, state which one you mean.
- **Trusting the input.** Real decoders should check that the length is valid and within the remaining data. The code above assumes its input came from `Encode`.

## What to say in an interview

1. "Can the strings contain any character, including my separator?"
2. "I will use a length prefix, so the decoder never has to inspect the data."
3. State the property to test: decoding an encoded list always returns the original list.
4. Test empty lists, empty strings, separators in the data, and items longer than 9 characters.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Encode and Decode Strings | Medium | Length prefix |
| String Compression | Medium | Writing in place |
| Decode String | Medium | Nested input, using a [stack](../stacks-queues/index.md) |
| Encode and Decode TinyURL | Medium | Mapping to short keys |
| Serialize and Deserialize Binary Tree | Hard | Encoding structure as well as values |

Previous: [Palindromes and String Parsing](./palindromes-and-parsing.md) · Next: [Advanced Array Techniques](./advanced-techniques.md)
