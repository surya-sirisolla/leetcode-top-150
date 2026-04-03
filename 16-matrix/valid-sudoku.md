# Valid Sudoku

| Field | Value |
|-------|-------|
| **LeetCode** | [#36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) |
| **Difficulty** | Medium |
| **Topic** | Matrix |

## Intuition

We don't need to solve the Sudoku -- just verify that no digit repeats within any row, column, or 3x3 sub-box. Use three groups of hash sets to track seen digits: one set per row, one per column, and one per sub-box. The sub-box index for cell `(r, c)` is `(r // 3) * 3 + (c // 3)`.

## Approach

1. Create 9 sets for rows, 9 for columns, and 9 for sub-boxes.
2. Iterate through every cell `(r, c)`:
   - Skip cells with `'.'`.
   - Compute `boxIndex = (r // 3) * 3 + (c // 3)`.
   - If the digit is already in `rows[r]`, `cols[c]`, or `boxes[boxIndex]`, return `false`.
   - Otherwise, add it to all three sets.
3. If no conflicts found, return `true`.

## Pseudocode

```
function isValidSudoku(board):
    rows = array of 9 empty sets
    cols = array of 9 empty sets
    boxes = array of 9 empty sets

    for r from 0 to 8:
        for c from 0 to 8:
            val = board[r][c]
            if val == '.': continue

            boxIndex = (r / 3) * 3 + (c / 3)

            if val in rows[r] or val in cols[c] or val in boxes[boxIndex]:
                return false

            rows[r].add(val)
            cols[c].add(val)
            boxes[boxIndex].add(val)

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | The board is always 9x9 = 81 cells (fixed size) |
| **Space** | O(1) | At most 27 sets each holding up to 9 values (all bounded by constants) |

## Key Pattern Takeaway

> Map 2D sub-region indices to a flat index using `(row / blockSize) * blockSize + (col / blockSize)` to validate constraints across rows, columns, and blocks simultaneously.

## Edge Cases

- Board has very few filled cells (still valid if no conflicts)
- Duplicate in a sub-box but not in the same row or column
- All cells are empty `'.'` (valid by definition)
