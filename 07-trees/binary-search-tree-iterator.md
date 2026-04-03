# Binary Search Tree Iterator

| Field | Value |
|-------|-------|
| **LeetCode** | [#173. Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

An inorder traversal of a BST visits nodes in ascending order. Instead of doing the full traversal upfront, we simulate the recursion using an explicit stack. We push all left children onto the stack; the top of the stack is always the next smallest element. After popping, we process the right subtree.

## Approach

1. Initialize a stack. Push all left children of root onto the stack.
2. `next()`: Pop the top node (smallest). If it has a right child, push the right child and all its left descendants onto the stack. Return the popped value.
3. `hasNext()`: Return whether the stack is non-empty.

## Pseudocode

```
class BSTIterator:
    function init(root):
        stack = []
        pushAllLeft(root)

    function pushAllLeft(node):
        while node is not null:
            stack.push(node)
            node = node.left

    function next():
        node = stack.pop()
        pushAllLeft(node.right)
        return node.val

    function hasNext():
        return stack is not empty
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) amortized per call | Each node is pushed and popped exactly once across all calls |
| **Space** | O(h) | Stack holds at most h nodes (tree height) at any time |

## Key Pattern Takeaway

> Simulate recursive inorder traversal with an explicit stack by always pushing the leftmost path; this is the standard "controlled traversal" pattern.

## Edge Cases

- Empty tree (hasNext returns false immediately)
- Tree with only right children
- Calling next() when hasNext() is false (undefined behavior)
