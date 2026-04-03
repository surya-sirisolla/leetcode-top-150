# Lowest Common Ancestor of a Binary Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

The lowest common ancestor (LCA) of two nodes p and q is the deepest node that has both p and q as descendants. If we search for p and q recursively, the LCA is the node where one target is found in the left subtree and the other in the right subtree. If a node itself is p or q, it could be the LCA.

## Approach

1. Base case: if node is null, return null. If node is p or q, return node.
2. Recursively search the left subtree for p or q.
3. Recursively search the right subtree for p or q.
4. If both left and right return non-null, this node is the LCA.
5. Otherwise, return whichever side is non-null (or null if both are null).

## Pseudocode

```
function lowestCommonAncestor(node, p, q):
    if node is null or node == p or node == q:
        return node
    left = lowestCommonAncestor(node.left, p, q)
    right = lowestCommonAncestor(node.right, p, q)
    if left is not null and right is not null:
        return node
    return left if left is not null else right
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | May visit every node in the worst case |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> LCA uses a bottom-up recursive approach: propagate found targets upward and the merge point (both sides non-null) is the answer.

## Edge Cases

- One node is the ancestor of the other (LCA is the ancestor node itself)
- Both nodes are the same node
- Nodes are in different subtrees of the root
- p and q are guaranteed to exist in the tree
