# Word Search

| Field | Value |
|-------|-------|
| **LeetCode** | [#79. Word Search](https://leetcode.com/problems/word-search/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

We need to determine if a word exists in a grid by tracing adjacent cells (up, down, left, right) without reusing any cell. This is a classic backtracking problem: start from every cell that matches the first character, then DFS through neighbors matching subsequent characters. If we hit a dead end, backtrack and try another direction.

## Approach

1. Iterate through every cell in the grid.
2. If the cell matches the first character of the word, start DFS from there.
3. In DFS, check if the current cell matches the current character. If all characters are matched, return true.
4. Mark the current cell as visited (e.g., replace with '#'), then explore all 4 neighbors for the next character.
5. After exploring, restore the cell's original value (backtrack).
6. Return true if any path succeeds, false otherwise.

## Pseudocode

```
function exist(board, word):
    for i in range(rows):
        for j in range(cols):
            if dfs(board, word, i, j, 0):
                return true
    return false

function dfs(board, word, i, j, index):
    if index == len(word):
        return true
    if i < 0 or j < 0 or i >= rows or j >= cols:
        return false
    if board[i][j] != word[index]:
        return false

    temp = board[i][j]
    board[i][j] = '#'     // mark visited

    found = dfs(board, word, i+1, j, index+1) or
            dfs(board, word, i-1, j, index+1) or
            dfs(board, word, i, j+1, index+1) or
            dfs(board, word, i, j-1, index+1)

    board[i][j] = temp    // restore (backtrack)
    return found
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n * 4^L) | Start from each cell, explore 4 directions up to word length L |
| **Space** | O(L) | Recursion depth equals word length |

## Key Pattern Takeaway

> For path-finding in a grid with no-revisit constraints, use DFS with in-place marking for visited cells and restore on backtrack.

## Edge Cases

- Word longer than total cells in the grid -- impossible
- Word is a single character
- All cells have the same character
- Word requires using cells at the grid boundary
- First character doesn't exist in the grid (early termination)
