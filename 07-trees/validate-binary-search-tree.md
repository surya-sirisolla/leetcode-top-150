# Validate Binary Search Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

A valid BST requires every node to be within a valid range: its value must be greater than all ancestors in its left path and less than all ancestors in its right path. We pass down the allowed min and max bounds as we recurse. Alternatively, an inorder traversal of a valid BST is strictly increasing.

## Approach

1. Define a helper function with parameters: node, lower bound, upper bound.
2. Base case: if node is null, return true.
3. If node.val is not strictly between lower and upper bounds, return false.
4. Recursively validate the left subtree with updated upper bound (node.val).
5. Recursively validate the right subtree with updated lower bound (node.val).

## Pseudocode

```
function isValidBST(root):
    return validate(root, -infinity, +infinity)

function validate(node, low, high):
    if node is null:
        return true
    if node.val <= low or node.val >= high:
        return false
    return validate(node.left, low, node.val)
        and validate(node.right, node.val, high)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node once in the worst case |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Pass valid range boundaries (low, high) down the recursion to enforce BST constraints at every node, not just between parent and child.

## Edge Cases

- Single node (always valid)
- Tree where a node satisfies parent constraint but violates grandparent constraint
- Nodes with Integer.MIN_VALUE or Integer.MAX_VALUE (use long or null for bounds)
- Duplicate values (BST typically requires strict inequality)
