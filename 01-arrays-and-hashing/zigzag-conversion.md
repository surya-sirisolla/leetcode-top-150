# Zigzag Conversion

| Field | Value |
|-------|-------|
| **LeetCode** | [#6. Zigzag Conversion](https://leetcode.com/problems/zigzag-conversion/) |
| **Difficulty** | Medium |
| **Topic** | Strings & Simulation |

## Intuition

When you write a string in a zigzag pattern across `numRows` rows, characters follow a pattern: they go down row by row, then diagonally back up. Instead of building a 2D grid, we can simulate this by maintaining a list of strings (one per row) and toggling direction when we hit the top or bottom row.

## Approach

1. If `numRows == 1` or `numRows >= len(s)`, return `s` as-is.
2. Create an array of `numRows` empty strings.
3. Use a variable `currentRow = 0` and a direction flag `goingDown = false`.
4. For each character in `s`:
   - Append the character to `rows[currentRow]`.
   - If `currentRow == 0` or `currentRow == numRows - 1`, flip the direction.
   - Move `currentRow` up or down based on direction.
5. Concatenate all rows and return.

## Pseudocode

```
function convert(s, numRows):
    if numRows == 1 or numRows >= len(s):
        return s

    rows = array of numRows empty strings
    currentRow = 0
    goingDown = false

    for each char c in s:
        rows[currentRow] += c
        if currentRow == 0 or currentRow == numRows - 1:
            goingDown = !goingDown
        currentRow += 1 if goingDown else -1

    return concatenate all rows
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each character is visited exactly once |
| **Space** | O(n) | Storing characters across all rows |

## Key Pattern Takeaway

> Simulating a zigzag/bounce pattern with a direction flag and boundary toggle is simpler than computing index math directly.

## Edge Cases

- `numRows = 1` (return string as-is)
- `numRows >= len(s)` (each character on its own row, return as-is)
- `numRows = 2` (alternating characters between two rows)
- String of length 1
