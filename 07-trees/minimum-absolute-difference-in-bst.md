# Minimum Absolute Difference in BST

| Field | Value |
|-------|-------|
| **LeetCode** | [#530. Minimum Absolute Difference in BST](https://leetcode.com/problems/minimum-absolute-difference-in-bst/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

An inorder traversal of a BST visits nodes in sorted ascending order. The minimum absolute difference must occur between two consecutive values in this sorted order. We perform an inorder traversal and track the previous node's value to compute differences on the fly.

## Approach

1. Perform an inorder traversal (left, root, right).
2. Keep track of the previously visited node's value.
3. At each node, compute the difference between the current value and the previous value.
4. Update the minimum difference if the current difference is smaller.
5. Return the minimum difference after traversal.

## Pseudocode

```
function getMinimumDifference(root):
    minDiff = infinity
    prev = null

    function inorder(node):
        if node is null:
            return
        inorder(node.left)
        if prev is not null:
            minDiff = min(minDiff, node.val - prev)
        prev = node.val
        inorder(node.right)

    inorder(root)
    return minDiff
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node once during inorder traversal |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Inorder traversal of a BST gives sorted order; use a "prev" pointer to compare consecutive elements for min/max difference problems.

## Edge Cases

- Two-node tree (only one pair to compare)
- All nodes have the same value (difference is 0, though problem states distinct values)
- Skewed BST (still works since inorder is sorted)
