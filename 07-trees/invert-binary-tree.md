# Invert Binary Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

Inverting a binary tree means swapping every left child with its corresponding right child, at every level. Recursively, we swap the left and right children of the current node, then invert each subtree.

## Approach

1. Base case: if the node is null, return null.
2. Swap the left and right children of the current node.
3. Recursively invert the left subtree (which was originally the right).
4. Recursively invert the right subtree (which was originally the left).
5. Return the current node.

## Pseudocode

```
function invertTree(node):
    if node is null:
        return null
    swap(node.left, node.right)
    invertTree(node.left)
    invertTree(node.right)
    return node
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node exactly once |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Tree transformation problems often follow a pattern of "do something at current node, then recurse on children."

## Edge Cases

- Empty tree (null root)
- Single node (no children to swap)
- Already symmetric tree (inverting produces the same tree)
