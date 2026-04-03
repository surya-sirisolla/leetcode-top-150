# N-Queens II

| Field | Value |
|-------|-------|
| **LeetCode** | [#52. N-Queens II](https://leetcode.com/problems/n-queens-ii/) |
| **Difficulty** | Hard |
| **Topic** | Backtracking |

## Intuition

Place n queens on an n x n board so no two attack each other. Queens attack along rows, columns, and diagonals. We place one queen per row (which handles row conflicts automatically), then use sets to track which columns and diagonals are already occupied. If we successfully place queens in all rows, we've found a valid solution.

## Approach

1. Process one row at a time, trying each column for the queen.
2. Track three sets: occupied columns, occupied main diagonals (row - col), and occupied anti-diagonals (row + col).
3. If the current column and both diagonals are free, place the queen and recurse to the next row.
4. When all n rows are filled, increment the solution counter.
5. Backtrack by removing the queen and freeing the column and diagonals.

## Pseudocode

```
function totalNQueens(n):
    count = 0
    backtrack(0, n, set(), set(), set())
    return count

function backtrack(row, n, cols, diags, antiDiags):
    if row == n:
        count += 1
        return

    for col in 0..n-1:
        diag = row - col
        antiDiag = row + col
        if col in cols or diag in diags or antiDiag in antiDiags:
            continue

        cols.add(col)
        diags.add(diag)
        antiDiags.add(antiDiag)

        backtrack(row + 1, n, cols, diags, antiDiags)

        cols.remove(col)
        diags.remove(diag)
        antiDiags.remove(antiDiag)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n!) | At most n choices in row 0, n-1 in row 1, etc. |
| **Space** | O(n) | Three sets each of size at most n, plus recursion depth n |

## Key Pattern Takeaway

> Use sets to track column and diagonal conflicts; diagonals are uniquely identified by (row - col) and (row + col).

## Edge Cases

- n = 1 -- exactly 1 solution
- n = 2 or n = 3 -- 0 solutions
- n = 4 -- 2 solutions
- Large n values -- backtracking prunes most branches efficiently
