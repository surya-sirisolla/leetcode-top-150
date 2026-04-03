# Spiral Matrix

| Field | Value |
|-------|-------|
| **LeetCode** | [#54. Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) |
| **Difficulty** | Medium |
| **Topic** | Matrix |

## Intuition

Traverse the matrix layer by layer from the outside in. Maintain four boundaries (top, bottom, left, right) and peel off one full ring each iteration: go right across the top row, down the right column, left across the bottom row, and up the left column, then shrink the boundaries inward.

## Approach

1. Initialize `top = 0`, `bottom = rows - 1`, `left = 0`, `right = cols - 1`.
2. While `top <= bottom` and `left <= right`:
   - Traverse right: `col` from `left` to `right` on row `top`, then `top++`.
   - Traverse down: `row` from `top` to `bottom` on col `right`, then `right--`.
   - If `top <= bottom`, traverse left: `col` from `right` to `left` on row `bottom`, then `bottom--`.
   - If `left <= right`, traverse up: `row` from `bottom` to `top` on col `left`, then `left++`.
3. Return the collected elements.

## Pseudocode

```
function spiralOrder(matrix):
    result = []
    top = 0, bottom = rows - 1
    left = 0, right = cols - 1

    while top <= bottom and left <= right:
        for col from left to right:
            result.add(matrix[top][col])
        top++

        for row from top to bottom:
            result.add(matrix[row][right])
        right--

        if top <= bottom:
            for col from right to left:
                result.add(matrix[bottom][col])
            bottom--

        if left <= right:
            for row from bottom to top:
                result.add(matrix[row][left])
            left++

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Every cell is visited exactly once |
| **Space** | O(1) | Excluding the output list, only boundary variables are used |

## Key Pattern Takeaway

> Use four boundary variables to peel the matrix in concentric layers, checking boundary conditions before each reverse traversal to handle non-square matrices.

## Edge Cases

- Single row matrix (only left-to-right traversal)
- Single column matrix (only top-to-bottom traversal)
- 1x1 matrix (single element)
- Non-square matrix like 3x5 (boundary checks prevent double-counting)
