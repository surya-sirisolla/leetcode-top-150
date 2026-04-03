# Set Matrix Zeroes

| Field | Value |
|-------|-------|
| **LeetCode** | [#73. Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) |
| **Difficulty** | Medium |
| **Topic** | Matrix |

## Intuition

If any cell is zero, its entire row and column must become zero. The trick to O(1) space is using the first row and first column of the matrix itself as markers. Before doing so, record whether the first row and first column originally contain any zeros, since their marker cells will be overwritten.

## Approach

1. Check if the first row or first column contains any zeros (store in boolean flags).
2. Use the rest of the matrix: for each cell `(i, j)` where `i > 0` and `j > 0`, if `matrix[i][j] == 0`, set `matrix[i][0] = 0` and `matrix[0][j] = 0`.
3. Iterate through inner cells again: if `matrix[i][0] == 0` or `matrix[0][j] == 0`, set `matrix[i][j] = 0`.
4. If the first row flag is true, zero out the entire first row.
5. If the first column flag is true, zero out the entire first column.

## Pseudocode

```
function setZeroes(matrix):
    m = rows, n = cols
    firstRowZero = any(matrix[0][j] == 0 for j in 0..n-1)
    firstColZero = any(matrix[i][0] == 0 for i in 0..m-1)

    // Mark using first row and column
    for i from 1 to m - 1:
        for j from 1 to n - 1:
            if matrix[i][j] == 0:
                matrix[i][0] = 0
                matrix[0][j] = 0

    // Zero out cells based on markers
    for i from 1 to m - 1:
        for j from 1 to n - 1:
            if matrix[i][0] == 0 or matrix[0][j] == 0:
                matrix[i][j] = 0

    // Handle first row and column
    if firstRowZero:
        for j from 0 to n - 1:
            matrix[0][j] = 0

    if firstColZero:
        for i from 0 to m - 1:
            matrix[i][0] = 0
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Two full passes through the matrix |
| **Space** | O(1) | Uses the matrix's own first row and column as storage |

## Key Pattern Takeaway

> Repurpose the input data structure's existing space (e.g., first row/column) as markers to avoid allocating extra storage.

## Edge Cases

- No zeros in the matrix (nothing changes)
- Entire matrix is zeros (stays all zeros)
- Zero only in the first row or first column (flag logic is critical)
- 1x1 matrix containing zero (entire matrix becomes zero -- it already is)
