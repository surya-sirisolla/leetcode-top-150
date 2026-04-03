# Unique Paths II

| Field | Value |
|-------|-------|
| **LeetCode** | [#63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

This is like the classic unique paths problem, but obstacles block certain cells. A cell with an obstacle contributes 0 paths. For all other cells, the number of paths is the sum of paths from the cell above and the cell to the left.

## Approach

1. If the start or end cell has an obstacle, return 0 immediately.
2. Set dp[0][0] = 1. Fill the first row and first column: each cell is 1 if no obstacle and the previous cell was reachable, otherwise 0.
3. For each remaining cell, if it has an obstacle set dp[i][j] = 0. Otherwise dp[i][j] = dp[i-1][j] + dp[i][j-1].
4. Return dp[m-1][n-1].

## Pseudocode

```
function uniquePathsWithObstacles(grid):
    if grid[0][0] == 1 or grid[m-1][n-1] == 1:
        return 0

    m = rows, n = cols
    dp = 2D array of size m x n, all zeros
    dp[0][0] = 1

    for i from 1 to m-1:
        dp[i][0] = dp[i-1][0] if grid[i][0] == 0 else 0

    for j from 1 to n-1:
        dp[0][j] = dp[0][j-1] if grid[0][j] == 0 else 0

    for i from 1 to m-1:
        for j from 1 to n-1:
            if grid[i][j] == 1:
                dp[i][j] = 0
            else:
                dp[i][j] = dp[i-1][j] + dp[i][j-1]

    return dp[m-1][n-1]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Visit every cell once |
| **Space** | O(m * n) | DP table (can be optimized to O(n) with a 1D array) |

## Key Pattern Takeaway

> Grid path-counting with obstacles follows the same additive DP as the basic version, but obstacle cells are forced to 0 paths.

## Edge Cases

- Obstacle at start or end (return 0)
- Entire row or column blocked (no paths through)
- 1x1 grid with no obstacle (return 1)
- No obstacles at all (reduces to standard unique paths)
- Obstacle blocks the only possible path
