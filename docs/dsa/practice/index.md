---
title: Practice Problems
sidebar_position: 1
---

The pattern pages in this section teach the ideas. These pages show how to **answer** a question out loud in an interview: what to ask, the brute force, the better idea, the costs, and what to say.

Each problem has its own page with the same parts, so you always know where to look:

| Part | What it gives you |
|---|---|
| **Problem** | The question in short form, with a link to the original |
| **Ask first** | Clarifying questions to ask before you write code |
| **Brute force** | The simple solution and its time and space cost |
| **Key insight** | The one idea that makes it faster |
| **Walkthrough** | A step-by-step trace on an example |
| **Solution** | Tested C# code |
| **Complexity** | Time and space, with the reason |
| **Edge cases** | What to test before you say "done" |
| **Say it aloud** | A short script you can practice speaking |
| **Common mistakes** | Where people lose marks |
| **Follow-ups** | Variations an interviewer may ask next |

## How to use a page

1. Read the problem and try it yourself first, for 15 to 20 minutes.
2. Read **Brute force** and **Key insight**. Close the page and try again.
3. Read the walkthrough and the solution.
4. Speak the **Say it aloud** script, in your own words, with a timer.
5. A few days later, solve it again from a blank file.

## Problems

The problem statements are written in my own words. Follow the link on each page for the official statement.

| # | Problem | Pattern | Level |
|---|---|---|---|
| 56 | [Merge Intervals](./heaps-and-intervals/merge-intervals.md) | Sort, then sweep | Medium |
| 215 | [Kth Largest Element in an Array](./heaps-and-intervals/kth-largest-element.md) | Min-heap of size k | Medium |
| 239 | [Sliding Window Maximum](./heaps-and-intervals/sliding-window-maximum.md) | Monotonic deque | Hard |
| 23 | [Merge k Sorted Lists](./heaps-and-intervals/merge-k-sorted-lists.md) | Min-heap of list fronts | Hard |
| 560 | [Subarray Sum Equals K](./arrays-and-pointers/subarray-sum-equals-k.md) | Prefix sum and hash map | Medium |
| 11 | [Container With Most Water](./arrays-and-pointers/container-with-most-water.md) | Two pointers | Medium |
| 31 | [Next Permutation](./arrays-and-pointers/next-permutation.md) | Pivot, swap, reverse | Medium |
| 7 | [Reverse Integer](./arrays-and-pointers/reverse-integer.md) | Digits and overflow check | Medium |
| 20 | [Valid Parentheses](./stacks-and-lists/valid-parentheses.md) | Stack | Easy |
| 234 | [Palindrome Linked List](./stacks-and-lists/palindrome-linked-list.md) | Slow and fast pointers, reverse | Easy |

## The solutions

Every solution has a matching file with unit tests in the [LeetCodeChallenges](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges) repository.
