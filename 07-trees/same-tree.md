# Same Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#100. Same Tree](https://leetcode.com/problems/same-tree/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

Two trees are the same if their root values are equal and their left and right subtrees are also the same. We check both trees simultaneously node by node. If both are null at the same position, they match; if only one is null or values differ, they don't.

## Approach

1. If both nodes are null, return true (both subtrees are empty).
2. If one is null and the other is not, return false.
3. If values of the two nodes differ, return false.
4. Recursively check left subtrees and right subtrees; both must return true.

## Pseudocode

```
function isSameTree(p, q):
    if p is null and q is null:
        return true
    if p is null or q is null:
        return false
    if p.val != q.val:
        return false
    return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node in the smaller tree at most once |
| **Space** | O(h) | Recursion stack equals the height of the tree |

## Key Pattern Takeaway

> Parallel traversal of two trees is a fundamental pattern: recurse on both trees simultaneously comparing at each step.

## Edge Cases

- Both trees are null (should return true)
- One tree is null, the other is not (should return false)
- Trees with the same structure but different values
