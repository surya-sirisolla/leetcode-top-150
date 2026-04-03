# Count Complete Tree Nodes

| Field | Value |
|-------|-------|
| **LeetCode** | [#222. Count Complete Tree Nodes](https://leetcode.com/problems/count-complete-tree-nodes/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

A complete binary tree has all levels fully filled except possibly the last, which is filled from left to right. If the left height equals the right height, the tree is a perfect binary tree with 2^h - 1 nodes. Otherwise, we recursively count nodes in the left and right subtrees. This gives us better than O(n) performance.

## Approach

1. Compute the height going all the way left (leftHeight).
2. Compute the height going all the way right (rightHeight).
3. If leftHeight == rightHeight, the tree is perfect: return 2^h - 1.
4. Otherwise, recursively count: 1 + countNodes(left) + countNodes(right).

## Pseudocode

```
function countNodes(root):
    if root is null:
        return 0
    leftHeight = getLeftHeight(root)
    rightHeight = getRightHeight(root)
    if leftHeight == rightHeight:
        return (2 ^ leftHeight) - 1
    return 1 + countNodes(root.left) + countNodes(root.right)

function getLeftHeight(node):
    h = 0
    while node: h += 1; node = node.left
    return h

function getRightHeight(node):
    h = 0
    while node: h += 1; node = node.right
    return h
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log^2 n) | At each level of recursion (log n levels), we compute height in O(log n) |
| **Space** | O(log n) | Recursion depth equals tree height |

## Key Pattern Takeaway

> Exploit the structural property of complete binary trees: if left and right heights match, it is a perfect subtree with a known node count formula.

## Edge Cases

- Empty tree (return 0)
- Perfect binary tree (single height check resolves it)
- Tree with only one node missing from the last level
