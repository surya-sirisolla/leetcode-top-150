# Construct Quad Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#427. Construct Quad Tree](https://leetcode.com/problems/construct-quad-tree/) |
| **Difficulty** | Medium |
| **Topic** | Divide & Conquer |

## Intuition

A quad tree represents a 2D grid by recursively dividing it into four quadrants. If all values in the current region are the same, we create a leaf node. Otherwise, we split the region into four equal sub-grids (top-left, top-right, bottom-left, bottom-right) and recursively build a quad tree for each. This is divide and conquer applied to 2D space.

## Approach

1. Check if all values in the current sub-grid are the same.
2. If yes, create a leaf node with that value (isLeaf = true).
3. If no, split the grid into four equal quadrants.
4. Recursively build the quad tree for each quadrant.
5. Create a non-leaf node with the four children (isLeaf = false).

## Pseudocode

```
function construct(grid):
    return build(grid, 0, 0, grid.length)

function build(grid, row, col, size):
    if allSame(grid, row, col, size):
        return new Node(grid[row][col], true, null, null, null, null)

    half = size / 2
    topLeft     = build(grid, row, col, half)
    topRight    = build(grid, row, col + half, half)
    bottomLeft  = build(grid, row + half, col, half)
    bottomRight = build(grid, row + half, col + half, half)

    return new Node(true, false, topLeft, topRight, bottomLeft, bottomRight)

function allSame(grid, row, col, size):
    val = grid[row][col]
    for i from row to row + size - 1:
        for j from col to col + size - 1:
            if grid[i][j] != val:
                return false
    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2 log n) | Each level checks all cells O(n^2), and there are O(log n) levels of recursion |
| **Space** | O(log n) | Recursion depth equals log of grid side length |

## Key Pattern Takeaway

> Quad trees apply divide and conquer to 2D grids: check uniformity, then split into four quadrants recursively.

## Edge Cases

- 1x1 grid: always a leaf node
- Entire grid has the same value: single leaf node, no recursion needed
- Checkerboard pattern: maximum recursion depth, every cell becomes its own leaf
