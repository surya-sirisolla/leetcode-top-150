# Binary Tree Level Order Traversal

| Field | Value |
|-------|-------|
| **LeetCode** | [#102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

Level order traversal visits all nodes level by level, left to right. This is classic BFS using a queue. We track where each level starts and ends by recording the queue size at the beginning of each level.

## Approach

1. If root is null, return an empty list.
2. Initialize a queue with the root.
3. While the queue is not empty, record the current queue size (this is the level size).
4. Dequeue that many nodes, adding their values to a level list and enqueueing their children.
5. Add the level list to the result.

## Pseudocode

```
function levelOrder(root):
    if root is null:
        return []
    result = []
    queue = [root]
    while queue is not empty:
        levelSize = len(queue)
        level = []
        for i in range(levelSize):
            node = queue.dequeue()
            level.add(node.val)
            if node.left: queue.enqueue(node.left)
            if node.right: queue.enqueue(node.right)
        result.add(level)
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Every node is visited exactly once |
| **Space** | O(w) | Queue holds at most the widest level (up to n/2) |

## Key Pattern Takeaway

> BFS with a "level size" loop is the foundational pattern for all level-order tree problems.

## Edge Cases

- Empty tree (return [])
- Single node (return [[root.val]])
- Skewed tree (each level has exactly one node)
