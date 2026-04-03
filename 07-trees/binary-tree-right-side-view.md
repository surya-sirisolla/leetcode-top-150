# Binary Tree Right Side View

| Field | Value |
|-------|-------|
| **LeetCode** | [#199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

The right side view of a binary tree shows the last node visible at each level when viewed from the right. We can use BFS (level order traversal) and take the last node at each level, or use DFS visiting right children first and recording the first node we see at each new depth.

## Approach

1. Use BFS with a queue, processing level by level.
2. For each level, iterate through all nodes at that level.
3. The last node in each level is the one visible from the right side.
4. Add that node's value to the result list.

## Pseudocode

```
function rightSideView(root):
    if root is null:
        return []
    result = []
    queue = [root]
    while queue is not empty:
        levelSize = len(queue)
        for i in range(levelSize):
            node = queue.dequeue()
            if i == levelSize - 1:
                result.add(node.val)
            if node.left: queue.enqueue(node.left)
            if node.right: queue.enqueue(node.right)
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node once |
| **Space** | O(w) | Queue holds at most the widest level (up to n/2 for a complete tree) |

## Key Pattern Takeaway

> "View from one side" problems are level-order traversals where you pick the first or last node of each level.

## Edge Cases

- Empty tree (return empty list)
- Single node (return [root.val])
- Left-skewed tree (the right side view is every node since each is the only node at its level)
