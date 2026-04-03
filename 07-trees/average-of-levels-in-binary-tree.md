# Average of Levels in Binary Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#637. Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

We need the average value of nodes at each level. This is a straightforward level-order (BFS) traversal. Process all nodes at each level, sum their values, and divide by the count to get the average.

## Approach

1. Initialize a queue with the root node.
2. While the queue is not empty, determine the number of nodes at the current level.
3. Process all nodes at this level: sum their values and enqueue their children.
4. Compute the average (sum / count) and add it to the result.
5. Repeat until all levels are processed.

## Pseudocode

```
function averageOfLevels(root):
    result = []
    queue = [root]
    while queue is not empty:
        levelSize = len(queue)
        levelSum = 0
        for i in range(levelSize):
            node = queue.dequeue()
            levelSum += node.val
            if node.left: queue.enqueue(node.left)
            if node.right: queue.enqueue(node.right)
        result.add(levelSum / levelSize)
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node once |
| **Space** | O(w) | Queue holds at most the widest level |

## Key Pattern Takeaway

> Level-order BFS with level-size tracking is the standard approach for any "per-level" computation.

## Edge Cases

- Single node tree
- Tree with only left or only right children
- Large node values that might cause integer overflow (use long/double for sum)
