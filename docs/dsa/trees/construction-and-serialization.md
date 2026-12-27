---
title: Building and Serializing Trees
sidebar_position: 7
---

These questions ask you to turn a tree into a list or text, and back again. The key is knowing what information is needed to rebuild the exact same shape.

These examples use the `TreeNode` class from [Tree Traversals](./traversals.md).

## What is enough to rebuild a tree?

| You have | Can you rebuild it? |
|---|---|
| Preorder and inorder | Yes, if all values are different |
| Postorder and inorder | Yes, if all values are different |
| Preorder and postorder | Not always. With one child, you cannot tell left from right |
| Only preorder | Not for a general tree. Yes for a [binary search tree](./binary-search-trees.md) |
| Preorder **with markers for empty children** | Yes, even with repeated values |

One traversal tells you the order of the nodes. You also need to know where each subtree ends.

## From preorder and inorder

**Question:** rebuild a binary tree from its preorder and inorder lists.

- The **first** preorder value is the root.
- Find it in the inorder list. Everything before it belongs to the left side, and everything after it to the right.
- Repeat for each side.

For preorder `4 2 1 3 6` and inorder `1 2 3 4 6`: the root is 4, the left side is `1 2 3`, and the right side is `6`.

Searching the inorder list each time would make this O(n²). Store the positions in a map instead.

```csharp
public static TreeNode? BuildTree(int[] preorder, int[] inorder)
{
    var position = new Dictionary<int, int>();
    for (int i = 0; i < inorder.Length; i++) position[inorder[i]] = i;

    int next = 0; // the next root to use from preorder
    return Build(0, inorder.Length - 1);

    TreeNode? Build(int start, int end)
    {
        if (start > end) return null;

        var root = new TreeNode(preorder[next++]);
        int middle = position[root.Val];

        root.Left = Build(start, middle - 1); // must come before the right side
        root.Right = Build(middle + 1, end);
        return root;
    }
}
```

**Why must the left side be built first?** Preorder lists the entire left side before the right side, and `next` moves through it in that order.

For postorder, start from the **end** of the list and build the **right** side first.

**Cost:** O(n) time, O(n) space.

## Serialize and deserialize

**Question:** turn a tree into a string, and turn that string back into the same tree.

Write the tree in preorder, and write `#` for every missing child. Those markers record the shape, so no second traversal is needed.

```text
    1
   / \
  2   3        →   1,2,#,#,3,4,#,#,#
     /
    4
```

```csharp
public static string Serialize(TreeNode? root)
{
    var parts = new List<string>();
    Write(root);
    return string.Join(',', parts);

    void Write(TreeNode? node)
    {
        if (node == null)
        {
            parts.Add("#");
            return;
        }

        parts.Add(node.Val.ToString());
        Write(node.Left);
        Write(node.Right);
    }
}

public static TreeNode? Deserialize(string text)
{
    string[] parts = text.Split(',');
    int next = 0;
    return Read();

    TreeNode? Read()
    {
        string part = parts[next++];
        if (part == "#") return null;

        // The order must match the one used when writing.
        return new TreeNode(int.Parse(part)) { Left = Read(), Right = Read() };
    }
}
```

The reader follows the writer step by step: node, left, right. Whenever you design a format, check that the two match in this way.

**Why the comma?** Without it, `12` could be one node or two. This is the same issue as in [Encoding and Decoding Strings](../arrays/encoding-and-decoding.md).

**Cost:** O(n) time and space for both. A tree with n nodes has n + 1 empty children, so the text has 2n + 1 parts.

### Preorder or level order?

| | Preorder | Level order |
|---|---|---|
| Code | Shorter, using recursion | Longer, using a queue |
| Very deep trees | May overflow the call stack | Safe |
| Reading by eye | Harder | Easier, level by level |

If the tree could be very deep, choose level order or use your own stack.

### Smaller output for a search tree

For a binary search tree, preorder values alone are enough, because the order tells you which side each value belongs to. No markers are needed. This is a common follow-up.

## Using text to compare subtrees

**Question:** find all subtrees that appear more than once.

Give each subtree a text form that is the same only for identical subtrees, then count them in a map.

```csharp
public static IList<TreeNode> FindDuplicates(TreeNode? root)
{
    var seen = new Dictionary<string, int>();
    var result = new List<TreeNode>();
    Describe(root);
    return result;

    string Describe(TreeNode? node)
    {
        if (node == null) return "#";

        string key = $"{node.Val},{Describe(node.Left)},{Describe(node.Right)}";
        int count = seen[key] = seen.GetValueOrDefault(key) + 1;
        if (count == 2) result.Add(node); // report each duplicate only once

        return key;
    }
}
```

**Cost:** up to O(n²) time and space on a one-sided tree, because the texts grow long. To reach O(n), give each different subtree a number, and build keys from the two child numbers and the value.

The same idea, using hashes in place of text, is how Git detects unchanged folders and how Merkle trees compare large data sets.

## In real systems

An interviewer may ask how this would work in production:

- **Versions:** include a version number, so the format can change later.
- **Untrusted input:** limit the size and depth, and handle invalid text without crashing. The code above assumes valid input.
- **Safe formats:** use JSON or Protocol Buffers. Avoid formats that can create any type of object from the data, because attackers can use them to run code. .NET removed `BinaryFormatter` for this reason.
- **Shared nodes and cycles:** a tree has none, but a [graph](../graphs/index.md) does. Give each node an ID and store the connections separately.

## Common mistakes

- **Leaving out the markers** for missing children.
- **Building the right side first** from preorder.
- **Assuming one digit per value**, or forgetting negative numbers.
- **Relying on different values** without asking.
- **Copying parts of the array** at every step. That works but costs O(n²). Pass start and end positions instead.

## What to say in an interview

1. "The first preorder value is the root, and its inorder position splits the rest."
2. "A map of positions brings this from O(n²) to O(n)."
3. "Markers for empty children store the shape, so one traversal is enough."
4. Test an empty tree, one node, a one-sided tree, and negative or repeated values.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Construct Binary Tree from Preorder and Inorder Traversal | Medium | Splitting by the root |
| Construct Binary Tree from Inorder and Postorder Traversal | Medium | Working from the end |
| Serialize and Deserialize BST | Medium | Leaving out the markers |
| Find Duplicate Subtrees | Medium | Subtrees as keys |
| Serialize and Deserialize Binary Tree | Hard | Matching reader and writer |

Previous: [Tries](./tries.md) · Back to [Trees, Heaps and Tries](./index.md)
