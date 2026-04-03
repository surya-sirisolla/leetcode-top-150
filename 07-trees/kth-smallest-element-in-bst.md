# Kth Smallest Element in a BST

| Field | Value |
|-------|-------|
| **LeetCode** | [#230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

Inorder traversal of a BST visits nodes in ascending order. The kth smallest element is simply the kth node visited during inorder traversal. We can stop early once we have visited k nodes, without traversing the entire tree.

## Approach

1. Perform an iterative inorder traversal using a stack.
2. Push all left children onto the stack.
3. Pop a node, decrement k.
4. If k reaches 0, this node's value is the answer.
5. Otherwise, move to the right subtree and continue.

## Pseudocode

```
function kthSmallest(root, k):
    stack = []
    current = root
    while true:
        while current is not null:
            stack.push(current)
            current = current.left
        current = stack.pop()
        k -= 1
        if k == 0:
            return current.val
        current = current.right
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(h + k) | Go down to leftmost node (h), then visit k nodes |
| **Space** | O(h) | Stack holds at most h nodes |

## Key Pattern Takeaway

> For "kth element in BST" problems, use iterative inorder traversal with early termination for optimal performance.

## Edge Cases

- k = 1 (return the smallest element, the leftmost node)
- k = n (return the largest element, the rightmost node)
- Single node tree with k = 1
