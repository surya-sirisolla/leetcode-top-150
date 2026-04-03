# Surrounded Regions

| Field | Value |
|-------|-------|
| **LeetCode** | [#130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

Instead of finding which 'O' cells are surrounded, think in reverse: find the 'O' cells that are NOT surrounded. An 'O' is safe (not captured) only if it's on the border or connected to a border 'O'. So we start DFS/BFS from every border 'O', mark those as safe, and then flip every remaining 'O' to 'X'.

## Approach

1. Traverse all border cells of the grid.
2. For each border cell that is 'O', run DFS/BFS to mark it and all connected 'O' cells as safe (e.g., temporarily mark as 'S').
3. Iterate through the entire grid:
   - Convert remaining 'O' to 'X' (these are surrounded).
   - Convert 'S' back to 'O' (these are border-connected, not surrounded).

## Pseudocode

```
function solve(board):
    for each border cell (i, j):
        if board[i][j] == 'O':
            dfs(board, i, j)   // mark border-connected O's as 'S'

    for i in range(rows):
        for j in range(cols):
            if board[i][j] == 'O':
                board[i][j] = 'X'
            elif board[i][j] == 'S':
                board[i][j] = 'O'

function dfs(board, i, j):
    if out of bounds or board[i][j] != 'O':
        return
    board[i][j] = 'S'
    dfs all 4 directions
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Each cell visited at most once |
| **Space** | O(m * n) | Recursion stack in worst case |

## Key Pattern Takeaway

> When the problem asks "which cells are surrounded," flip the logic -- find the unsurrounded cells from the boundary instead.

## Edge Cases

- Board has no 'O' at all
- All 'O' cells are on the border (nothing gets flipped)
- Board is 1x1
- Entire board is 'O'
