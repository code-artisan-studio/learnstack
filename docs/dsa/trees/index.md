---
title: Trees, Heaps and Tries
sidebar_position: 1
---

Tree questions test recursion: what each call returns, and how results combine. Heaps and tries are included here because both are trees.

**Before you start:** [Stacks and Queues](../stacks-queues/index.md), comfort with recursion

## Core topics

Learn these first. They cover the patterns you are most likely to need in a coding round.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Depth-first traversal](./traversals.md)** | Preorder, inorder and postorder, both recursive and iterative | Binary Tree Inorder Traversal |
| **[Breadth-first traversal](./traversals.md)** | Processing a tree level by level | Binary Tree Level Order Traversal; Binary Tree Right Side View |
| **[Depth, balance and diameter](./recursive-patterns.md)** | Returning one value while tracking another | Maximum Depth of Binary Tree; Diameter of Binary Tree |
| **[Path problems](./recursive-patterns.md)** | Carrying state down and combining results on the way up | Path Sum II; Binary Tree Maximum Path Sum |
| **[Binary search trees](./binary-search-trees.md)** | Validation, insert, delete and sorted order | Validate Binary Search Tree; Kth Smallest Element in a BST |
| **[Lowest common ancestor](./recursive-patterns.md)** | Solving it for a general tree and for a search tree | Lowest Common Ancestor of a Binary Tree |
| **[Heaps and priority queues](./heaps.md)** | Heap operations, top-k, two heaps and merging sorted inputs | Kth Largest Element in a Stream; K Closest Points to Origin; Find Median from Data Stream |
| **[Tries](./tries.md)** | Prefix lookup, wildcard search and pruning a board search | Implement Trie (Prefix Tree); Design Add and Search Words Data Structure; Word Search II |
| **[Comparing and transforming trees](./recursive-patterns.md)** | Walking two trees together, and changing structure in place | Same Tree; Subtree of Another Tree; Invert Binary Tree |
| **[N-ary trees](./traversals.md)** | Extending traversals to any number of children | N-ary Tree Level Order Traversal; Maximum Depth of N-ary Tree |

## Advanced topics

Move on to these once the core topics feel routine, or when preparing for harder rounds.

| Topic | What you will learn | Practice questions |
|---|---|---|
| **[Construction and serialization](./construction-and-serialization.md)** | Rebuilding a tree from traversals or text | Serialize and Deserialize Binary Tree; Construct Binary Tree from Preorder and Inorder Traversal |
| **[Self-balancing trees](./binary-search-trees.md)** | The purpose of AVL and red-black trees, and how rotations work | Explain why sorted maps use balanced trees |
| **[B-trees](./binary-search-trees.md)** | Why databases and file systems use wide nodes | Explain how a database index lookup works |
| **Range query trees** | Segment trees and Fenwick trees | Range Sum Query - Mutable |
| **Constant-space traversal** | Morris traversal using temporary links | Recover Binary Search Tree |

## You are ready when you can

- State what a recursive call returns before writing it
- Write level-order traversal and iterative inorder traversal from memory
- Choose between a heap, a balanced tree and a sorted array
