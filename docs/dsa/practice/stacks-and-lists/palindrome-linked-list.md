---
title: Palindrome Linked List
sidebar_label: Palindrome Linked List (234)
sidebar_position: 2
---

**Problem:** you get the head of a singly linked list. Return true if its values read the same forwards and backwards.

[LeetCode 234](https://leetcode.com/problems/palindrome-linked-list/), Easy. The patterns are covered in [Fast and slow pointers](../../linked-lists/fast-and-slow-pointers.md) and [Fundamentals and reversal](../../linked-lists/fundamentals-and-reversal.md).

```text
[1,2,2,1]  ->  true
[1,2]      ->  false
[1,2,1]    ->  true
```

LeetCode's `ListNode` has a `val` and a `next`:

```csharp
public class ListNode
{
    public int val;
    public ListNode? next;
    public ListNode(int val = 0, ListNode? next = null) { this.val = val; this.next = next; }
}
```

## Ask first

- Can the list be empty? (An empty list or one node is a palindrome.)
- May I change the list, if I put it back afterwards?
- Is O(n) extra space fine, or do you want O(1)?

## Brute force

Copy the values into a list and compare from both ends with two indexes.

- **Time:** O(n).
- **Space:** O(n).

This is a good first answer. Say it, then offer the O(1) space version.

## Key insight

You cannot walk a singly linked list backwards, so make the second half **readable backwards**:

1. **Find the middle** with a slow and a fast pointer. Slow moves 1 step, fast moves 2. When fast reaches the end, slow is at the middle.
2. **Reverse** the list from the middle onward.
3. **Compare** from the head and from the reversed half together. Stop when the reversed half ends. Any mismatch means false.
4. **Reverse the second half again** to leave the caller's list as it was.

For an odd length, slow lands on the middle node, and it is compared with itself, which is harmless. You reverse only the second half because the first half is already in the order you read it. The two halves are then compared node by node.

## Walkthrough

Trace on `[1,2,2,1]`:

| step | slow | fast | note |
|---|---|---|---|
| start | index 0 | index 0 | |
| 1 | index 1 | index 2 | |
| 2 | index 2 | past the end | stop: slow is at the second half |

Reverse from index 2: the second half `2 → 1` becomes `1 → 2`. Compare with the head:

| first half | reversed second half | equal? |
|---|---|---|
| 1 | 1 | yes |
| 2 | 2 | yes |

The reversed half ends, so the answer is true. Then reverse it back.

## Solution

```csharp
public static bool IsPalindrome(ListNode? head)
{
    if (head?.next == null)
        return true;

    ListNode? slow = head;
    ListNode? fast = head;
    while (fast != null && fast.next != null)
    {
        slow = slow!.next;
        fast = fast.next.next;
    }

    var reversedHead = Reverse(slow);
    bool result = true;

    for (ListNode? a = head, b = reversedHead; b != null; a = a!.next, b = b.next)
    {
        if (a!.val != b.val)
        {
            result = false;
            break;
        }
    }

    Reverse(reversedHead); // restore the list
    return result;
}

private static ListNode? Reverse(ListNode? head)
{
    ListNode? prev = null;
    while (head != null)
    {
        var next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }

    return prev;
}
```

The full file, with the list-copy version and tests, is [PalindromeLinkedList.cs](https://github.com/kesavanpotti-dharshan/LeetCodeChallenges/blob/main/src/Solutions/LinkedLists/PalindromeLinkedList.cs).

## Complexity

- **Time: O(n).** Find the middle, reverse, compare, reverse back: a few passes.
- **Space: O(1)** for the pointer version. The list-copy version is O(n).

## Edge cases

| Case | Expected |
|---|---|
| Empty list | true |
| One node | true |
| Two nodes, equal or different | true or false |
| Odd length, `[1,2,1]` | true |
| Even length, `[1,2,2,1]` | true |
| Not a palindrome, `[1,2,3]` | false |

## Say it aloud

> "I need to check whether the list reads the same in both directions. Can it be empty? I will say an empty list or a single node is a palindrome.
>
> The simple way is to copy the values into an array and compare from both ends. That is O(n) time and O(n) space.
>
> To use O(1) space, I find the middle with a slow and a fast pointer. I reverse the second half in place. Then I walk from the head and from the reversed half at the same time and compare values. If everything matches until the second half ends, it is a palindrome. For an odd length, the middle node is compared with itself, which is fine.
>
> Reversing changes the list, so I reverse the second half again before I return, and the caller gets the list back as it was. Time is O(n) and space is O(1). I will test an empty list, one node, and both odd and even lengths."

## Common mistakes

- **Not restoring the list** after reversing.
- **Moving the fast pointer wrongly:** the loop must check `fast != null && fast.next != null`.
- **Comparing against the whole reversed list** instead of stopping when the reversed half ends.
- **Forgetting the one-node and empty cases.**
- **Confusing the slow and fast pointers**, so slow does not land in the middle.

## Follow-ups

- **Reverse Linked List (206):** the reversal building block.
- **Middle of the Linked List (876):** the slow and fast pointers.
- **Reorder List (143):** find the middle, reverse the second half, then merge.
- **Palindrome Number (9):** the same comparison idea on digits.
