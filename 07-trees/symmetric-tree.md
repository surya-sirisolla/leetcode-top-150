# Symmetric Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

A tree is symmetric if the left subtree is a mirror reflection of the right subtree. This means the left child of the left subtree must equal the right child of the right subtree, and vice versa. We use a helper that compares two nodes in mirror positions.

## Approach

1. If the root is null, return true.
2. Create a helper function that takes two nodes (left and right mirrors).
3. If both are null, return true. If only one is null, return false.
4. Check that their values are equal.
5. Recursively check: left.left with right.right AND left.right with right.left.

## Pseudocode

```
function isSymmetric(root):
    if root is null:
        return true
    return isMirror(root.left, root.right)

function isMirror(left, right):
    if left is null and right is null:
        return true
    if left is null or right is null:
        return false
    return left.val == right.val
        and isMirror(left.left, right.right)
        and isMirror(left.right, right.left)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is visited once |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Mirror comparison uses crossed recursive calls: compare outer children together and inner children together.

## Edge Cases

- Empty tree (symmetric by definition)
- Single node (symmetric)
- Tree that is structurally symmetric but has different values
