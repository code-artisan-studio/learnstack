---
title: Binary Search Trees
sidebar_position: 4
---

A binary search tree (BST) keeps its values in order. Everything on the left of a node is smaller, and everything on the right is larger. That lets you skip half of a balanced tree at every step.

These examples use the `TreeNode` class from [Tree Traversals](./traversals.md), and assume all values are different.

## What the order gives you

| Operation | Balanced | Worst case |
|---|---|---|
| Search, insert, delete | O(log n) | O(n) |
| Smallest or largest | O(log n) | O(n) |
| All values in order | O(n) | O(n) |

The worst case happens when values are added in sorted order. Every node then has one child, and the tree is really a linked list.

**An inorder traversal of a BST gives sorted values.** This fact solves a surprising number of questions.

## Validating a BST

**Question:** is this a valid binary search tree?

Comparing each node only with its direct children is the classic mistake:

```text
      5
     / \
    3   8
       / \
      4   9
```

The 4 is correctly smaller than 8, but it is on the right side of 5, so the tree is invalid. Each node must fit a **range** set by all of its ancestors.

```csharp
public static bool IsValidBst(TreeNode? root)
{
    return InRange(root, long.MinValue, long.MaxValue);

    static bool InRange(TreeNode? node, long low, long high)
    {
        if (node == null) return true;
        if (node.Val <= low || node.Val >= high) return false;

        return InRange(node.Left, low, node.Val)
            && InRange(node.Right, node.Val, high);
    }
}
```

Using `long` for the limits allows a node to hold the smallest or largest `int`.

**Another way:** run an inorder traversal and check that each value is larger than the one before.

**Cost:** O(n) time, O(h) space.

## Kth smallest value

**Question:** return the kth smallest value.

An inorder traversal visits values from smallest to largest, so stop at the kth.

```csharp
public static int KthSmallestInBst(TreeNode? root, int k)
{
    var stack = new Stack<TreeNode>();
    TreeNode? current = root;

    while (current != null || stack.Count > 0)
    {
        while (current != null)
        {
            stack.Push(current);
            current = current.Left;
        }

        current = stack.Pop();
        if (--k == 0) return current.Val;
        current = current.Right;
    }

    throw new ArgumentOutOfRangeException(nameof(k));
}
```

**Cost:** O(h + k) time, O(h) space.

**Follow-up: what if the tree changes often and this is called many times?** Store the size of each subtree in its node. You can then choose left or right by comparing `k` with the left size, which takes O(h).

## Inserting and deleting

Inserting is simple: search for the value, and add it where the search falls off the tree.

```csharp
public static TreeNode Insert(TreeNode? node, int value)
{
    if (node == null) return new TreeNode(value);

    if (value < node.Val) node.Left = Insert(node.Left, value);
    else if (value > node.Val) node.Right = Insert(node.Right, value);

    return node;
}
```

Deleting has three cases:

| The node has | What to do |
|---|---|
| No children | Remove it |
| One child | Replace it with that child |
| Two children | Copy in the smallest value from its right side, then delete that value there |

```csharp
public static TreeNode? Delete(TreeNode? node, int value)
{
    if (node == null) return null;

    if (value < node.Val) node.Left = Delete(node.Left, value);
    else if (value > node.Val) node.Right = Delete(node.Right, value);
    else
    {
        if (node.Left == null) return node.Right; // covers no children too
        if (node.Right == null) return node.Left;

        TreeNode next = node.Right;
        while (next.Left != null) next = next.Left;

        node.Val = next.Val;
        node.Right = Delete(node.Right, next.Val);
    }

    return node;
}
```

**Why the smallest value on the right?** It is the next value in order. It is larger than everything on the left and smaller than everything else on the right, so the order still holds.

## Lowest common ancestor in a BST

Start at the root. If both values are smaller, go left. If both are larger, go right. Otherwise they split here, and this is the answer.

```csharp
public static TreeNode? BstAncestor(TreeNode? node, int p, int q)
{
    while (node != null)
    {
        if (p < node.Val && q < node.Val) node = node.Left;
        else if (p > node.Val && q > node.Val) node = node.Right;
        else return node;
    }

    return null;
}
```

**Cost:** O(h) time, O(1) space. That beats the O(n) [general version](./recursive-patterns.md).

## Building a balanced tree

**Question:** turn a sorted array into a balanced BST.

Use the middle item as the root, then do the same for each half.

```csharp
public static TreeNode? FromSorted(int[] nums)
{
    return Build(0, nums.Length - 1);

    TreeNode? Build(int start, int end)
    {
        if (start > end) return null;

        int middle = start + (end - start) / 2;
        return new TreeNode(nums[middle], Build(start, middle - 1), Build(middle + 1, end));
    }
}
```

## Self-balancing trees

Real libraries never use a plain BST, because sorted input would ruin it. They use trees that fix their own shape after each change.

The basic repair is a **rotation**, which lifts one node and lowers another without changing the order:

```text
    3              2
   /              / \
  2       →      1   3
 /
1
```

| Tree | Balance | Commonly used for |
|---|---|---|
| **AVL** | Strict, so lookups are slightly faster | Data that is read far more than it changes |
| **Red-black** | Looser, so updates need fewer rotations | Library types such as C# `SortedSet` and Java `TreeMap` |
| **B-tree** | Many keys in each node | Databases and file systems |

You are very unlikely to have to write one of these. Know why they exist and what they guarantee: O(log n) for every operation.

### Why databases use B-trees

Reading from disk is slow and happens in blocks. A binary tree with a billion keys is about 30 levels deep, which could mean 30 reads.

A B-tree node fills a whole block and can hold hundreds of keys. With about 500 children per node, a billion keys need only about 4 levels, and the top ones usually stay in memory.

Most databases use a variation called a **B+ tree**. It keeps rows or row pointers only in the leaves and links the leaves together, which makes range queries fast.

## BST or hash table?

Choose a balanced BST when you need order: sorted output, ranges, the nearest value, or the smallest and largest. Otherwise a [hash table](../hashing/hash-table-internals.md) is faster on average.

## Common mistakes

- **Checking only direct children** when validating.
- **Using `int` limits** when a node may hold the smallest or largest `int`.
- **Saying O(log n) without "if balanced".**
- **Forgetting to use the returned node.** Write `node.Left = Delete(node.Left, value)`, or the change is lost.
- **Not asking about duplicates.**

## What to say in an interview

1. "Inorder traversal of a BST is sorted, so I can use that."
2. "Each node must fit a range that comes from all its ancestors."
3. "This is O(h), which is log n only if the tree is balanced."
4. Test one node, a one-sided tree, and deleting the root.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Convert Sorted Array to Binary Search Tree | Easy | Middle as root |
| Validate Binary Search Tree | Medium | Ranges |
| Kth Smallest Element in a BST | Medium | Inorder, stopping early |
| Lowest Common Ancestor of a Binary Search Tree | Medium | Using the order |
| Delete Node in a BST | Medium | Three cases |
| Recover Binary Search Tree | Medium | Finding values out of order |

Previous: [Recursive Tree Patterns](./recursive-patterns.md) · Next: [Heaps](./heaps.md)
