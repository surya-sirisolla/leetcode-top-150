# Maximum Depth of Binary Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

The depth of a binary tree is the longest path from the root to any leaf. We can solve this recursively: the depth of any node is 1 plus the maximum depth of its left and right subtrees. If the node is null, the depth is 0.

## Approach

1. Base case: if the current node is null, return 0.
2. Recursively find the max depth of the left subtree.
3. Recursively find the max depth of the right subtree.
4. Return 1 + max(leftDepth, rightDepth).

## Pseudocode

```
function maxDepth(node):
    if node is null:
        return 0
    leftDepth = maxDepth(node.left)
    rightDepth = maxDepth(node.right)
    return 1 + max(leftDepth, rightDepth)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node exactly once |
| **Space** | O(h) | Recursion stack depth equals tree height (O(n) worst case for skewed tree) |

## Key Pattern Takeaway

> Recursive tree problems often decompose into "solve for left, solve for right, combine results."

## Edge Cases

- Empty tree (root is null) should return 0
- Single node tree should return 1
- Completely skewed tree (all left or all right children)
