# Flatten Binary Tree to Linked List

| Field | Value |
|-------|-------|
| **LeetCode** | [#114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

We need to flatten the tree into a linked list following preorder traversal, using the right pointers. The key insight is to process nodes in reverse preorder (right, left, root). We keep a reference to the previously processed node and set the current node's right to it, making the list build up from the tail.

## Approach

1. Use a global/outer variable `prev` initialized to null.
2. Recursively process the right subtree first, then the left subtree.
3. At each node, set node.right = prev and node.left = null.
4. Update prev = current node.
5. This builds the flattened list in reverse preorder.

## Pseudocode

```
function flatten(root):
    prev = null

    function dfs(node):
        if node is null:
            return
        dfs(node.right)
        dfs(node.left)
        node.right = prev
        node.left = null
        prev = node

    dfs(root)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node exactly once |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Processing in reverse order (reverse preorder here) and maintaining a "prev" pointer lets you build a linked list in-place without extra storage.

## Edge Cases

- Empty tree
- Single node
- Tree that is already a right-skewed linked list
- Left-skewed tree (all left children, no right children)
