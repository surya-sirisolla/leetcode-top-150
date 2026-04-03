# Construct Binary Tree from Inorder and Postorder Traversal

| Field | Value |
|-------|-------|
| **LeetCode** | [#106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

In postorder traversal, the last element is always the root. In inorder traversal, elements to the left of the root form the left subtree and elements to the right form the right subtree. We pick roots from the end of postorder and split using inorder, building right subtree before left (since postorder processes left, right, root).

## Approach

1. Build a hashmap from inorder values to their indices.
2. Start from the last element of postorder (the overall root).
3. Find the root's position in inorder to determine subtree boundaries.
4. Recursively build the right subtree first (it appears later in postorder).
5. Then recursively build the left subtree.

## Pseudocode

```
function buildTree(inorder, postorder):
    inorderMap = {val: idx for idx, val in inorder}
    postIdx = len(postorder) - 1

    function build(inLeft, inRight):
        if inLeft > inRight:
            return null
        rootVal = postorder[postIdx]
        postIdx -= 1
        root = new TreeNode(rootVal)
        inMid = inorderMap[rootVal]
        root.right = build(inMid + 1, inRight)   // right first!
        root.left = build(inLeft, inMid - 1)
        return root

    return build(0, len(inorder) - 1)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node created once with O(1) lookups |
| **Space** | O(n) | Hashmap plus O(h) recursion stack |

## Key Pattern Takeaway

> Postorder gives roots in reverse (root, right, left when read backwards), so build the right subtree before the left.

## Edge Cases

- Single node tree
- Completely left-skewed or right-skewed tree
- Two-node tree (verify parent-child relationship is correct)
