# Rotate Image

| Field | Value |
|-------|-------|
| **LeetCode** | [#48. Rotate Image](https://leetcode.com/problems/rotate-image/) |
| **Difficulty** | Medium |
| **Topic** | Matrix |

## Intuition

Rotating a matrix 90 degrees clockwise in-place can be decomposed into two simple operations: first transpose the matrix (swap rows and columns), then reverse each row. This avoids the complexity of rotating four cells at a time layer by layer.

## Approach

1. **Transpose**: For each cell `(i, j)` where `j > i`, swap `matrix[i][j]` with `matrix[j][i]`.
2. **Reverse each row**: For each row, reverse it in place (swap elements from both ends moving inward).
3. The matrix is now rotated 90 degrees clockwise.

## Pseudocode

```
function rotate(matrix):
    n = len(matrix)

    // Step 1: Transpose
    for i from 0 to n - 1:
        for j from i + 1 to n - 1:
            swap(matrix[i][j], matrix[j][i])

    // Step 2: Reverse each row
    for i from 0 to n - 1:
        reverse(matrix[i])
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | Transpose visits n*(n-1)/2 cells, reversing rows visits n*n/2 cells |
| **Space** | O(1) | All swaps are done in-place, no extra matrix needed |

## Key Pattern Takeaway

> Decompose matrix rotation into transpose + row reversal (clockwise) or transpose + column reversal (counterclockwise) for clean in-place solutions.

## Edge Cases

- 1x1 matrix (no changes needed)
- 2x2 matrix (smallest non-trivial case, good for manual verification)
- Matrix with all identical values (result is the same matrix)
- Rotating 4 times should return to the original matrix
