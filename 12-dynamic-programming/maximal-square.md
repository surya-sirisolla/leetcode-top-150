# Maximal Square

| Field | Value |
|-------|-------|
| **LeetCode** | [#221. Maximal Square](https://leetcode.com/problems/maximal-square/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

For each cell containing '1', the largest square with that cell as its bottom-right corner depends on the squares ending at the cell above, to the left, and diagonally above-left. The side length is 1 + the minimum of those three neighbors, because the square is limited by the smallest adjacent square.

## Approach

1. Create a DP table of size (m+1) x (n+1) initialized to 0 (the extra row/column handles boundary conditions).
2. For each cell (i, j) in the matrix with value '1', set dp[i+1][j+1] = 1 + min(dp[i][j+1], dp[i+1][j], dp[i][j]).
3. Track the maximum value in the DP table.
4. Return maxSide^2 as the area.

## Pseudocode

```
function maximalSquare(matrix):
    m = rows, n = cols
    dp = 2D array of size (m+1) x (n+1), all zeros
    maxSide = 0

    for i from 0 to m-1:
        for j from 0 to n-1:
            if matrix[i][j] == '1':
                dp[i+1][j+1] = 1 + min(dp[i][j+1],    // top
                                        dp[i+1][j],    // left
                                        dp[i][j])      // top-left
                maxSide = max(maxSide, dp[i+1][j+1])

    return maxSide * maxSide
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Visit every cell once |
| **Space** | O(m * n) | The DP table (can be optimized to O(n) with a 1D array) |

## Key Pattern Takeaway

> The maximal square at any cell equals 1 + min(top, left, top-left diagonal) -- the square is constrained by the smallest neighboring square.

## Edge Cases

- Matrix has no '1's (return 0)
- Matrix is a single cell
- Entire matrix is '1's (answer is min(m, n)^2)
- Only a single row or column of '1's (max square is 1)
- Large matrix with scattered '1's
