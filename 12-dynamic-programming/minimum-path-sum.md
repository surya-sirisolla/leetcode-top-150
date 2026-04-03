# Minimum Path Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

You can only move right or down, so each cell's minimum path sum is its own value plus the smaller of the cell above and the cell to the left. Fill the grid from top-left to bottom-right, and the answer is at the bottom-right corner.

## Approach

1. Initialize the first cell as is. Fill the first row by accumulating sums left to right. Fill the first column by accumulating sums top to bottom.
2. For each remaining cell (i, j), set `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`.
3. Return dp[m-1][n-1].
4. Optionally, modify the grid in place to use O(1) extra space, or use a 1D array for O(n) space.

## Pseudocode

```
function minPathSum(grid):
    m = rows, n = cols

    for i from 0 to m-1:
        for j from 0 to n-1:
            if i == 0 and j == 0:
                continue
            else if i == 0:
                grid[i][j] += grid[i][j-1]
            else if j == 0:
                grid[i][j] += grid[i-1][j]
            else:
                grid[i][j] += min(grid[i-1][j], grid[i][j-1])

    return grid[m-1][n-1]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Visit every cell exactly once |
| **Space** | O(1) | Modify grid in place (or O(n) with a separate 1D DP array) |

## Key Pattern Takeaway

> For grid path problems with restricted movement (right/down only), fill cells with the optimal value from their possible predecessors.

## Edge Cases

- Grid is a single cell (return that value)
- Grid is a single row or single column (only one path exists)
- Grid contains zeros
- All values are the same
