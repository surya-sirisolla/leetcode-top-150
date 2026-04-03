# Path Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#112. Path Sum](https://leetcode.com/problems/path-sum/) |
| **Difficulty** | Easy |
| **Topic** | Trees |

## Intuition

We need to check if any root-to-leaf path sums to a target value. As we traverse down the tree, we subtract the current node's value from the target. When we reach a leaf node, if the remaining target equals the leaf's value, we found a valid path.

## Approach

1. Base case: if the node is null, return false.
2. If the node is a leaf (no left or right child), check if node.val equals the remaining target.
3. Recursively check the left subtree with target - node.val.
4. Recursively check the right subtree with target - node.val.
5. Return true if either subtree returns true.

## Pseudocode

```
function hasPathSum(node, target):
    if node is null:
        return false
    if node.left is null and node.right is null:
        return node.val == target
    return hasPathSum(node.left, target - node.val)
        or hasPathSum(node.right, target - node.val)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | May need to visit every node |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Subtract the current node's value from the target as you go down; check the condition only at leaf nodes.

## Edge Cases

- Empty tree with any target (return false)
- Single node: check if its value equals the target
- Negative values in the tree
- Path must end at a leaf, not an internal node
