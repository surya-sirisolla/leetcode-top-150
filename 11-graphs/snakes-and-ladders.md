# Snakes and Ladders

| Field | Value |
|-------|-------|
| **LeetCode** | [#909. Snakes and Ladders](https://leetcode.com/problems/snakes-and-ladders/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

This is a shortest path problem on an unweighted graph. Each square on the board is a node, and from any square you can move to up to 6 next squares (rolling a die). BFS naturally finds the minimum number of moves. The tricky part is converting the board's Boustrophedon (zigzag) layout into a linear index.

## Approach

1. Flatten the board from its zigzag layout into a 1D array so that square number maps to board value.
2. Use BFS starting from square 1, targeting square n*n.
3. For each current square, try all 6 possible die rolls (next = curr + 1 to curr + 6).
4. If the destination square has a snake or ladder (value != -1), jump to that value.
5. Track visited squares to avoid revisiting. Return the number of moves when you reach square n*n.

## Pseudocode

```
function snakesAndLadders(board):
    n = board.length
    // flatten the zigzag board into 1D array (index 1 to n*n)
    flat = flattenBoard(board)

    queue = [(1, 0)]    // (square, moves)
    visited = {1}

    while queue not empty:
        curr, moves = queue.pop()
        for die in 1..6:
            next = curr + die
            if next > n * n: continue
            if flat[next] != -1:
                next = flat[next]   // take snake or ladder
            if next == n * n: return moves + 1
            if next not in visited:
                visited.add(next)
                queue.append((next, moves + 1))

    return -1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | At most n^2 squares, each visited once with 6 edges |
| **Space** | O(n^2) | Visited set and queue can hold up to n^2 entries |

## Key Pattern Takeaway

> BFS on an unweighted graph gives the shortest path; the main challenge is correctly mapping a 2D zigzag board to a 1D index.

## Edge Cases

- Board where square 1 itself has a snake or ladder
- Multiple snakes/ladders in sequence (only the first destination matters per BFS step)
- Impossible to reach the end -- return -1
- Minimum board size (2x2)
