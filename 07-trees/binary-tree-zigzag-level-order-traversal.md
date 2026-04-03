# Binary Tree Zigzag Level Order Traversal

| Field | Value |
|-------|-------|
| **LeetCode** | [#103. Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

This is level-order traversal but with alternating direction: left-to-right on even levels, right-to-left on odd levels. We perform standard BFS but reverse the level list on alternate levels (or use a deque to insert at the front or back depending on direction).

## Approach

1. Perform standard BFS level-order traversal.
2. Track a boolean flag for the current direction (left-to-right or right-to-left).
3. For left-to-right levels, add values normally to the level list.
4. For right-to-left levels, reverse the level list before adding to the result (or insert at the front).
5. Toggle the direction flag after each level.

## Pseudocode

```
function zigzagLevelOrder(root):
    if root is null:
        return []
    result = []
    queue = [root]
    leftToRight = true
    while queue is not empty:
        levelSize = len(queue)
        level = deque()
        for i in range(levelSize):
            node = queue.dequeue()
            if leftToRight:
                level.addBack(node.val)
            else:
                level.addFront(node.val)
            if node.left: queue.enqueue(node.left)
            if node.right: queue.enqueue(node.right)
        result.add(list(level))
        leftToRight = !leftToRight
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node once; deque insertion is O(1) |
| **Space** | O(w) | Queue holds at most the widest level |

## Key Pattern Takeaway

> Zigzag traversal is standard BFS with a direction flag; use a deque to insert at front or back to avoid a separate reverse step.

## Edge Cases

- Empty tree
- Single node (one level, left-to-right)
- Two levels (second level should be reversed)
- Skewed tree
