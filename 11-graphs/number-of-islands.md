# Number of Islands

| Field | Value |
|-------|-------|
| **LeetCode** | [#200. Number of Islands](https://leetcode.com/problems/number-of-islands/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

Think of the grid as a graph where each land cell ('1') is a node connected to its neighbors. Every time we find an unvisited land cell, we've discovered a new island -- we then "sink" (mark as visited) all connected land cells using DFS or BFS so they won't be counted again. The total number of times we trigger a traversal equals the number of islands.

## Approach

1. Iterate through every cell in the grid.
2. When a '1' is found, increment the island counter.
3. Run DFS/BFS from that cell, marking every connected '1' as '0' (visited).
4. Continue scanning; already-visited cells are now '0' and will be skipped.
5. Return the island counter.

## Pseudocode

```
function numIslands(grid):
    count = 0
    for i in range(rows):
        for j in range(cols):
            if grid[i][j] == '1':
                count += 1
                dfs(grid, i, j)
    return count

function dfs(grid, i, j):
    if i < 0 or j < 0 or i >= rows or j >= cols or grid[i][j] == '0':
        return
    grid[i][j] = '0'       // mark visited
    dfs(grid, i+1, j)
    dfs(grid, i-1, j)
    dfs(grid, i, j+1)
    dfs(grid, i, j-1)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Every cell is visited at most once |
| **Space** | O(m * n) | Worst-case recursion depth for DFS (all land) |

## Key Pattern Takeaway

> Use DFS/BFS to flood-fill and count connected components in a 2D grid.

## Edge Cases

- Grid is entirely water -- return 0
- Grid is entirely land -- return 1
- Single row or single column grid
- Islands touching only diagonally are separate islands
