# Triangle

| Field | Value |
|-------|-------|
| **LeetCode** | [#120. Triangle](https://leetcode.com/problems/triangle/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

Starting from the bottom of the triangle and working upward, each cell's minimum path sum is its own value plus the smaller of the two adjacent cells below it. By the time we reach the top, the apex contains the minimum total path sum.

## Approach

1. Start with the bottom row as the initial DP values.
2. For each row above (from second-to-last up to the top), update each cell to be its value plus the minimum of the two adjacent cells in the row below.
3. Modify the DP array in place (or use a 1D array of size equal to the bottom row).
4. The answer is dp[0] after processing all rows.

## Pseudocode

```
function minimumTotal(triangle):
    dp = copy of last row of triangle

    for row from len(triangle) - 2 down to 0:
        for col from 0 to row:
            dp[col] = triangle[row][col] + min(dp[col], dp[col + 1])

    return dp[0]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | We visit every cell in the triangle once, total cells = n*(n+1)/2 |
| **Space** | O(n) | A single 1D array the size of the bottom row |

## Key Pattern Takeaway

> Bottom-up DP on a triangle/pyramid structure lets you collapse each row into the one above, reducing space to O(n) while finding optimal paths.

## Edge Cases

- Triangle has only one row (return that single element)
- All elements are negative
- Triangle has two rows (pick the smaller of the bottom two, add to top)
- Very large triangle (space optimization matters)
