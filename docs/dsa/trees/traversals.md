---
title: Tree Traversals
sidebar_position: 2
---

A traversal visits every node in a tree. Almost every tree question is a traversal with a little extra work at each node, so knowing these well makes the rest much easier.

## Words to know

All the binary tree lessons use this node:

```csharp
public class TreeNode(int val = 0, TreeNode? left = null, TreeNode? right = null)
{
    public int Val = val;
    public TreeNode? Left = left;
    public TreeNode? Right = right;
}
```

| Term | Meaning |
|---|---|
| **Root** | The top node |
| **Leaf** | A node with no children |
| **Depth** of a node | Steps from the root down to it |
| **Height** of a tree | Steps from the root to the deepest leaf |
| **Balanced** | The left and right heights differ by at most 1 at every node |

A balanced tree with n nodes has a height of about log n. In the worst case, every node has one child and the height is n. State both when you give the cost of a recursive solution.

## Depth-first orders

Depth-first search (DFS) goes down one side fully before the other. The three orders differ only in **when the node itself is handled**.

For this tree:

```text
      4
     / \
    2   6
   / \
  1   3
```

| Order | Sequence | Result | Typical use |
|---|---|---|---|
| **Preorder** | Node, left, right | 4 2 1 3 6 | Copying or saving a tree |
| **Inorder** | Left, node, right | 1 2 3 4 6 | Sorted order in a [binary search tree](./binary-search-trees.md) |
| **Postorder** | Left, right, node | 1 3 2 6 4 | When a node needs its children's answers |

```csharp
public static void Inorder(TreeNode? node, List<int> result)
{
    if (node == null) return;

    Inorder(node.Left, result);
    result.Add(node.Val); // move this line up for preorder, or down for postorder
    Inorder(node.Right, result);
}
```

**How to choose:** if information flows **down** from parents, use preorder. If the answer is built **up** from children, use postorder.

**Cost:** O(n) time. O(h) space for the call stack, where h is the height.

## Inorder without recursion

This is a very common follow-up. Go left as far as possible, saving each node. Then take one from the stack and move to its right side.

```csharp
public static List<int> InorderIterative(TreeNode? root)
{
    var result = new List<int>();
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
        result.Add(current.Val);
        current = current.Right;
    }

    return result;
}
```

It can stop at any point, which makes it ideal for finding the kth smallest item or for building an iterator.

## Preorder without recursion

Push the right child first, so that the left one comes off the stack first.

```csharp
public static List<int> PreorderIterative(TreeNode? root)
{
    var result = new List<int>();
    var stack = new Stack<TreeNode>();
    if (root != null) stack.Push(root);

    while (stack.TryPop(out TreeNode? node))
    {
        result.Add(node.Val);
        if (node.Right != null) stack.Push(node.Right);
        if (node.Left != null) stack.Push(node.Left);
    }

    return result;
}
```

## Level by level

Breadth-first search (BFS) uses a queue. To keep the levels apart, record the queue's size **before** processing each level.

```csharp
public static IList<IList<int>> LevelOrder(TreeNode? root)
{
    var levels = new List<IList<int>>();
    var queue = new Queue<TreeNode>();
    if (root != null) queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int size = queue.Count; // the number of nodes on this level
        var level = new List<int>(size);

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();
            level.Add(node.Val);
            if (node.Left != null) queue.Enqueue(node.Left);
            if (node.Right != null) queue.Enqueue(node.Right);
        }

        levels.Add(level);
    }

    return levels;
}
```

**Cost:** O(n) time. O(w) space, where w is the widest level. In a full tree, the last level holds about half of all nodes.

Many questions need only a small change:

| Question | Change |
|---|---|
| Right side view | Keep only the last node of each level |
| Zigzag order | Reverse every second level |
| Average of each level | Add up and divide by `size` |
| Minimum depth | Stop at the first leaf |

## DFS or BFS?

| Situation | Better choice | Reason |
|---|---|---|
| Closest node or minimum depth | BFS | It can stop early |
| Paths from root to leaf | DFS | The current path is already on the stack |
| Answers built from children | DFS, postorder | Children finish first |
| Very deep, narrow tree | BFS, or DFS with your own stack | Recursion may overflow |
| Very wide tree | DFS | The queue would be large |

## Trees with many children

File systems, menus and organization charts are **n-ary** trees, where a node has a list of children. The same methods apply: loop over the children instead of using left and right.

```csharp
public class NaryNode(int val)
{
    public int Val = val;
    public List<NaryNode> Children = [];
}

public static int MaxDepthNary(NaryNode? root)
{
    if (root == null) return 0;

    int deepest = 0;
    foreach (NaryNode child in root.Children)
        deepest = Math.Max(deepest, MaxDepthNary(child));

    return deepest + 1;
}
```

Inorder has no clear meaning here, because there is no single "middle" between many children.

## Common mistakes

- **Reading `queue.Count` in the loop condition** while adding children. The number changes, so save it first.
- **Forgetting an empty tree.**
- **Saying O(log n) space without a condition.** It is true only if the tree is balanced.
- **Mixing up depth and height**, or counting nodes when the question counts edges. Ask which one is meant.

## What to say in an interview

1. "I need each child's answer first, so I will use postorder."
2. "Time is O(n). Space is O(h), which is log n if balanced and n in the worst case."
3. "If the tree could be very deep, I would use my own stack."
4. Test an empty tree, one node, and a tree where every node has only one child.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Binary Tree Inorder Traversal | Easy | Both versions |
| Maximum Depth of N-ary Tree | Easy | Many children |
| Binary Tree Level Order Traversal | Medium | Level size |
| Binary Tree Right Side View | Medium | Small change to BFS |
| Binary Tree Zigzag Level Order Traversal | Medium | Small change to BFS |
| Binary Search Tree Iterator | Medium | Pausing a traversal |

Next: [Recursive Tree Patterns](./recursive-patterns.md)
