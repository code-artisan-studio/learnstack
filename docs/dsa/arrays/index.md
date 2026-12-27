---
title: Arrays and Strings
sidebar_position: 1
---

Most coding rounds start here. The goal is to recognize which pattern turns a nested loop into a single pass.

**Before you start:** None. Start here.

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Array and string fundamentals](./fundamentals.md)** | Memory layout, dynamic array resizing, string immutability, in-place edits | Rotate Array; Move Zeroes |
| **[Two pointers](./two-pointers.md)** | Moving pointers inward or in the same direction, and handling duplicates | 3Sum; Container With Most Water |
| **[Sliding window](./sliding-window.md)** | Fixed and variable windows, and when shrinking the window is valid | Longest Substring Without Repeating Characters; Minimum Window Substring |
| **[Prefix sums](./prefix-sums.md)** | Range sums in constant time, and prefix/suffix products | Range Sum Query - Immutable; Product of Array Except Self |
| **[Kadane's algorithm](./kadanes-algorithm.md)** | Best subarray ending at each index, and the variants built on it | Maximum Subarray; Maximum Product Subarray |
| **[Matrix traversal](./matrix-traversal.md)** | Spiral order, in-place rotation, row-major access and cache locality | Spiral Matrix; Rotate Image; Set Matrix Zeroes |
| **[Palindromes and string parsing](./palindromes-and-parsing.md)** | Expanding around a center, and handling signs, spaces and overflow | Longest Palindromic Substring; String to Integer (atoi) |
| **[Encoding and decoding strings](./encoding-and-decoding.md)** | Length prefixes, delimiters and escaping | Encode and Decode Strings; String Compression |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Difference arrays](./advanced-techniques.md)** | Applying many range updates in linear time | Corporate Flight Bookings; Car Pooling |
| **[Cyclic placement](./advanced-techniques.md)** | Using the array itself as an index to save space | First Missing Positive |
| **String matching** | KMP prefix function and Rabin-Karp rolling hash | Find the Index of the First Occurrence in a String |
| **[2D prefix sums](./advanced-techniques.md)** | Constant-time sums over a rectangle | Range Sum Query 2D - Immutable |
| **[Majority voting](./advanced-techniques.md)** | Finding a dominant value in constant space | Majority Element; Majority Element II |
| **Memory copy routines** | Overlapping buffers, copy direction and alignment | Implement memcpy and memmove |
| **Text layout** | Careful simulation with many edge cases | Text Justification; Zigzag Conversion |

## You are ready when you can

- Choose between two pointers, a sliding window and prefix sums, and explain why
- Explain why a sliding window for a target sum fails when the array has negative numbers
- Solve in place when asked to remove the extra array
