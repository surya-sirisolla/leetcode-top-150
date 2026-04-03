# Construct Binary Tree from Preorder and Inorder Traversal

| Field | Value |
|-------|-------|
| **LeetCode** | [#105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

In preorder traversal, the first element is always the root. In inorder traversal, everything to the left of the root is the left subtree and everything to the right is the right subtree. We use the preorder array to pick roots and the inorder array to determine subtree boundaries.

## Approach

1. Build a hashmap from inorder values to their indices for O(1) lookup.
2. The first element in preorder is the root of the current subtree.
3. Find this root's index in inorder to split left and right subtrees.
4. Recursively build the left subtree using the next elements in preorder and the left portion of inorder.
5. Recursively build the right subtree using the remaining preorder elements and the right portion of inorder.

## Pseudocode

```
function buildTree(preorder, inorder):
    inorderMap = {val: idx for idx, val in inorder}
    preIdx = 0

    function build(inLeft, inRight):
        if inLeft > inRight:
            return null
        rootVal = preorder[preIdx]
        preIdx += 1
        root = new TreeNode(rootVal)
        inMid = inorderMap[rootVal]
        root.left = build(inLeft, inMid - 1)
        root.right = build(inMid + 1, inRight)
        return root

    return build(0, len(inorder) - 1)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is created once; hashmap gives O(1) lookups |
| **Space** | O(n) | Hashmap storage plus O(h) recursion stack |

## Key Pattern Takeaway

> Preorder gives you the root; inorder tells you the left/right split. Use a hashmap for fast index lookups.

## Edge Cases

- Single node tree
- All nodes only have left children (skewed left)
- All nodes only have right children (skewed right)
- Duplicate values are not expected (problem guarantees unique values)
