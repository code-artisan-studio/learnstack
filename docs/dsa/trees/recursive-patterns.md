---
title: Recursive Tree Patterns
sidebar_position: 3
---

Most tree questions are solved by one short recursive function. The hard part is deciding what that function **returns**. Decide this before you write any code.

These examples use the `TreeNode` class from [Tree Traversals](./traversals.md).

## Three questions to ask

1. **What does a call return?** Say it in one sentence, such as "the height of this subtree".
2. **What is the answer for an empty tree?** This is your base case.
3. **How do I combine the left and right answers?**

Then trust the function. Assume it already works for the children, and write only the step for the current node.

## Pattern 1: build the answer from the children

```csharp
public static int MaxDepth(TreeNode? node) =>
    node == null ? 0 : 1 + Math.Max(MaxDepth(node.Left), MaxDepth(node.Right));

public static TreeNode? Invert(TreeNode? node)
{
    if (node == null) return null;

    (node.Left, node.Right) = (Invert(node.Right), Invert(node.Left));
    return node;
}
```

## Pattern 2: return one thing, track another

**Question:** find the diameter, which is the number of steps in the longest path between any two nodes. The path may not pass through the root.

The longest path **through** a node is its left height plus its right height. But its parent cannot use that, because a path cannot split in two. The parent needs only the longer side.

So there are two different values:

- **Return** to the parent: the height.
- **Track** separately: the best path seen so far.

```csharp
public static int Diameter(TreeNode? root)
{
    int best = 0;
    Height(root);
    return best;

    int Height(TreeNode? node)
    {
        if (node == null) return 0;

        int left = Height(node.Left);
        int right = Height(node.Right);

        best = Math.Max(best, left + right);
        return 1 + Math.Max(left, right);
    }
}
```

### The same pattern: Maximum Path Sum

**Question:** find the largest sum of any path. Values may be negative.

```csharp
public static int MaxPathSum(TreeNode root)
{
    int best = int.MinValue;
    BestDownward(root);
    return best;

    int BestDownward(TreeNode? node)
    {
        if (node == null) return 0;

        // A negative side only makes the path worse, so leave it out.
        int left = Math.Max(0, BestDownward(node.Left));
        int right = Math.Max(0, BestDownward(node.Right));

        best = Math.Max(best, node.Val + left + right);
        return node.Val + Math.Max(left, right);
    }
}
```

Once you see that this is Diameter with values in place of steps, a hard question becomes a familiar one.

Start `best` at the smallest `int`, not 0. A tree with only negative values must return the largest of them.

**Cost for both:** O(n) time, O(h) space.

## Pattern 3: stop early with a special value

**Question:** is the tree balanced at every node?

Calling a separate height function at each node repeats work and costs O(n²) on a tall tree. Instead, return the height, or -1 to mean "already unbalanced".

```csharp
public static bool IsBalanced(TreeNode? root)
{
    return Check(root) != -1;

    static int Check(TreeNode? node)
    {
        if (node == null) return 0;

        int left = Check(node.Left);
        if (left == -1) return -1;

        int right = Check(node.Right);
        if (right == -1 || Math.Abs(left - right) > 1) return -1;

        return 1 + Math.Max(left, right);
    }
}
```

**Cost:** O(n) time, O(h) space.

## Pattern 4: carry information down

**Question:** return every path from the root to a leaf whose values add up to a target.

Pass the remaining amount down, and keep the current path in one shared list. Undo your change before returning. This is **backtracking**.

```csharp
public static IList<IList<int>> PathSum(TreeNode? root, int target)
{
    var result = new List<IList<int>>();
    var path = new List<int>();
    Visit(root, target);
    return result;

    void Visit(TreeNode? node, int remaining)
    {
        if (node == null) return;

        path.Add(node.Val);
        remaining -= node.Val;

        if (node.Left == null && node.Right == null && remaining == 0)
            result.Add(new List<int>(path)); // copy, because path keeps changing

        Visit(node.Left, remaining);
        Visit(node.Right, remaining);

        path.RemoveAt(path.Count - 1); // undo
    }
}
```

Two common bugs: saving `path` without copying it, and accepting a node that is not a leaf.

## Pattern 5: walk two trees together

```csharp
public static bool IsSame(TreeNode? a, TreeNode? b)
{
    if (a == null || b == null) return a == b; // true only if both are null
    return a.Val == b.Val && IsSame(a.Left, b.Left) && IsSame(a.Right, b.Right);
}

public static bool IsSubtree(TreeNode? tree, TreeNode? part)
{
    if (part == null) return true;
    if (tree == null) return false;
    return IsSame(tree, part) || IsSubtree(tree.Left, part) || IsSubtree(tree.Right, part);
}
```

For symmetry, compare the left side of one with the right side of the other.

`IsSubtree` costs O(n × m) in the worst case. As a follow-up, you can turn both trees into text and search one inside the other, which can reach O(n + m). See [Building and Serializing Trees](./construction-and-serialization.md).

## Lowest common ancestor

**Question:** find the deepest node that has both `p` and `q` below it. A node counts as being below itself. Both are in the tree.

**What a call returns:** `p` or `q` if only one is in this subtree, their common ancestor if both are, or null if neither is.

```csharp
public static TreeNode? LowestCommonAncestor(TreeNode? node, TreeNode p, TreeNode q)
{
    if (node == null || node == p || node == q) return node;

    TreeNode? left = LowestCommonAncestor(node.Left, p, q);
    TreeNode? right = LowestCommonAncestor(node.Right, p, q);

    if (left != null && right != null) return node; // one on each side
    return left ?? right;
}
```

**Why can it stop at `p` without looking for `q` below it?** If `q` is below `p`, then `p` is the answer. If `q` is elsewhere, another branch will find it.

**Likely follow-ups:**

| Change | Approach |
|---|---|
| It is a binary search tree | Use the order to choose one side: O(h) |
| Nodes have parent pointers | The same as finding [where two lists join](../linked-lists/fast-and-slow-pointers.md) |
| `p` or `q` may be missing | Count how many were found, and check at the end |

**Cost:** O(n) time, O(h) space.

## Common mistakes

- **Starting to code before defining the return value.**
- **Returning the tracked value** instead of what the parent needs.
- **Treating a node with one child as a leaf.** A leaf has no children at all.
- **Repeating work** by calling a height function at every node.
- **Using a static or shared field** for the best answer. A second call then starts with old data. A local function avoids this.

## What to say in an interview

1. "This function returns the longest downward path from this node."
2. "The parent needs one value, and the final answer needs another, so I will track the best separately."
3. Trace a tree of three nodes, then a tree with a missing child.
4. Test an empty tree, one node, negative values, and a one-sided tree.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Maximum Depth of Binary Tree | Easy | Building from children |
| Diameter of Binary Tree | Easy | Return one, track another |
| Balanced Binary Tree | Easy | Stopping early |
| Subtree of Another Tree | Easy | Two trees together |
| Path Sum II | Medium | Backtracking |
| Lowest Common Ancestor of a Binary Tree | Medium | Meaning of the return value |
| Count Good Nodes in Binary Tree | Medium | Carrying information down |
| Binary Tree Maximum Path Sum | Hard | Return one, track another |

Previous: [Tree Traversals](./traversals.md) · Next: [Binary Search Trees](./binary-search-trees.md)
