# Game of Life

| Field | Value |
|-------|-------|
| **LeetCode** | [#289. Game of Life](https://leetcode.com/problems/game-of-life/) |
| **Difficulty** | Medium |
| **Topic** | Matrix |

## Intuition

All cells must update simultaneously, but modifying cells in-place would corrupt neighbor counts for cells not yet processed. The trick is to encode transitions using extra states: use `2` to mean "was alive, now dead" and `3` to mean "was dead, now alive." This way, the original state is still recoverable (`state % 2` gives the original, or `state & 1`), and after all updates, we finalize by mapping to `0` or `1`.

## Approach

1. For each cell, count its live neighbors (checking all 8 directions, using `value % 2` to read original state).
2. Apply the rules using intermediate states:
   - Live cell with < 2 or > 3 live neighbors: set to `2` (alive -> dead).
   - Dead cell with exactly 3 live neighbors: set to `3` (dead -> alive).
   - Otherwise, leave unchanged.
3. Second pass: convert all cells: `matrix[i][j] %= 2` -- this maps `0->0`, `1->1`, `2->0`, `3->1`.

## Pseudocode

```
function gameOfLife(board):
    m = rows, n = cols
    directions = [(-1,-1),(-1,0),(-1,1),(0,-1),(0,1),(1,-1),(1,0),(1,1)]

    for i from 0 to m - 1:
        for j from 0 to n - 1:
            liveNeighbors = 0
            for (dr, dc) in directions:
                r = i + dr
                c = j + dc
                if 0 <= r < m and 0 <= c < n:
                    if board[r][c] % 2 == 1:   // was originally alive
                        liveNeighbors++

            if board[i][j] == 1:               // currently alive
                if liveNeighbors < 2 or liveNeighbors > 3:
                    board[i][j] = 2            // alive -> dead
            else:                               // currently dead
                if liveNeighbors == 3:
                    board[i][j] = 3            // dead -> alive

    // Finalize
    for i from 0 to m - 1:
        for j from 0 to n - 1:
            board[i][j] %= 2
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Each cell is visited once, with up to 8 neighbor checks (constant) |
| **Space** | O(1) | In-place with encoded states, no copy of the board needed |

## Key Pattern Takeaway

> Encode state transitions as extra integer values to perform simultaneous in-place updates while preserving original state for neighbor reads.

## Edge Cases

- 1x1 board (single cell always dies due to underpopulation)
- All cells are dead (board stays dead unless the problem states otherwise)
- All cells are alive (corner/edge cells die, interior cells may survive)
- Board with a stable configuration like a 2x2 block of live cells
