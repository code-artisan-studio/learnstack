---
title: Matrix Traversal
sidebar_position: 7
---

Matrix questions rarely need a clever algorithm. They test whether you can manage indexes carefully and explain your boundaries.

## Basics

Most questions use `matrix[row][col]`, with row 0 at the top.

| Task | Rule |
|---|---|
| Visit the four neighbors | Add `(0, 1)`, `(1, 0)`, `(0, -1)` and `(-1, 0)` |
| Same diagonal, going down and right | `row - col` is equal |
| Same diagonal, going down and left | `row + col` is equal |
| Turn a cell into one number | `row × columns + col` |
| Turn the number back into a cell | `row = n / columns`, `col = n % columns` |

If the question is about connected regions or shortest paths in a grid, treat it as a [graph](../graphs/index.md).

### Loop order affects speed

A C# `int[,]` or a C array stores each row's items together, one row after another. This is called **row-major** order. Looping over rows on the outside and columns on the inside reads memory in sequence, which suits the processor cache.

Swapping the loops gives the same result and the same O(rows × columns) cost, but it can be much slower on a large matrix because it jumps through memory. This is a useful point to raise for systems and GPU roles.

## Worked problem: Spiral Matrix

**Question:** return all items in spiral order, starting at the top left and going clockwise.

Keep four boundaries. Walk along one side, then move that boundary inward.

```csharp
public static IList<int> SpiralOrder(int[][] matrix)
{
    var result = new List<int>();
    int top = 0, bottom = matrix.Length - 1;
    int left = 0, right = matrix[0].Length - 1;

    while (top <= bottom && left <= right)
    {
        for (int col = left; col <= right; col++) result.Add(matrix[top][col]);
        top++;

        for (int row = top; row <= bottom; row++) result.Add(matrix[row][right]);
        right--;

        if (top <= bottom)
        {
            for (int col = right; col >= left; col--) result.Add(matrix[bottom][col]);
            bottom--;
        }

        if (left <= right)
        {
            for (int row = bottom; row >= top; row--) result.Add(matrix[row][left]);
            left++;
        }
    }

    return result;
}
```

**Why the two `if` checks?** The first two walks can use up the last row or column. Without the checks, a single remaining row or column would be read twice.

**Cost:** O(rows × columns) time. O(1) extra space, not counting the output.

## Worked problem: Rotate Image

**Question:** rotate a square matrix 90 degrees clockwise, in place.

Moving four cells at a time works but is easy to get wrong. Two simple steps do the same job:

1. **Transpose:** swap rows and columns across the main diagonal.
2. **Reverse each row.**

| Start | After transpose | After reversing rows |
|---|---|---|
| `1 2 3` | `1 4 7` | `7 4 1` |
| `4 5 6` | `2 5 8` | `8 5 2` |
| `7 8 9` | `3 6 9` | `9 6 3` |

```csharp
public static void RotateClockwise(int[][] matrix)
{
    int n = matrix.Length;

    for (int row = 0; row < n; row++)
        for (int col = row + 1; col < n; col++)
            (matrix[row][col], matrix[col][row]) = (matrix[col][row], matrix[row][col]);

    foreach (int[] row in matrix)
        Array.Reverse(row);
}
```

The inner loop starts at `row + 1`. Starting at 0 would swap every pair twice and undo the work.

To rotate counterclockwise, transpose and then reverse each **column** instead.

**Cost:** O(n²) time, which is every cell once or twice. O(1) space.

## Worked problem: Set Matrix Zeroes

**Question:** if a cell is 0, set its whole row and column to 0, in place.

Setting zeros straight away fails, because new zeros look the same as original ones. Record what to clear first, then clear it.

Separate lists of rows and columns use O(rows + columns) space. To use O(1), store those markers in the first row and first column. Since they are also data, remember first whether they contained a zero.

```csharp
public static void SetZeroes(int[][] matrix)
{
    int rows = matrix.Length, cols = matrix[0].Length;
    bool clearFirstRow = matrix[0].Contains(0);
    bool clearFirstCol = matrix.Any(row => row[0] == 0);

    for (int row = 1; row < rows; row++)
        for (int col = 1; col < cols; col++)
            if (matrix[row][col] == 0)
            {
                matrix[row][0] = 0;
                matrix[0][col] = 0;
            }

    for (int row = 1; row < rows; row++)
        for (int col = 1; col < cols; col++)
            if (matrix[row][0] == 0 || matrix[0][col] == 0)
                matrix[row][col] = 0;

    if (clearFirstRow) Array.Fill(matrix[0], 0);
    if (clearFirstCol)
        foreach (int[] row in matrix) row[0] = 0;
}
```

The first row and column must be cleared **last**, because the markers are still needed until then.

**Cost:** O(rows × columns) time, O(1) space.

## Common mistakes

- **Assuming the matrix is square.** Use separate row and column counts, and test a 1 × n and an n × 1 matrix.
- **Checking bounds after reading.** Check that the row and column are valid before you use them.
- **Sharing one row by accident.** `Enumerable.Repeat(new int[n], m)` repeats the same array `m` times. Create a new array for each row.
- **Changing cells you still need to read.** Use markers, or a second pass.

## What to say in an interview

1. "Is the matrix always square? Can it be empty?"
2. "I will keep four boundaries and shrink them after each side."
3. Draw a 3 × 3 example and trace it before writing code.
4. Test one cell, one row, one column and a non-square matrix.

## Practice

| Question | Difficulty | Focus |
|---|---|---|
| Transpose Matrix | Easy | Swapping indexes |
| Spiral Matrix | Medium | Moving boundaries |
| Rotate Image | Medium | Transpose and reverse |
| Set Matrix Zeroes | Medium | Storing markers in place |
| Diagonal Traverse | Medium | Changing direction at the edges |
| Game of Life | Medium | Holding old and new state together |

Previous: [Kadane's Algorithm](./kadanes-algorithm.md) · Next: [Palindromes and String Parsing](./palindromes-and-parsing.md)
