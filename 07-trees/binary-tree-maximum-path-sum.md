# Binary Tree Maximum Path Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) |
| **Difficulty** | Hard |
| **Topic** | Trees |

## Intuition

A path can start and end at any node. At each node, we have two decisions: (1) the max path that passes through this node (left + node + right) could be the global answer, and (2) the max contribution this node can offer to its parent is node + max(left, right) since a path cannot fork. We track the global max separately while returning single-branch max contributions upward.

## Approach

1. Initialize a global variable maxSum to negative infinity.
2. Define a recursive function that returns the max "gain" a node can contribute to its parent.
3. Recursively get left gain and right gain (clamp negatives to 0 since we can skip a subtree).
4. Update maxSum with node.val + leftGain + rightGain (path through this node).
5. Return node.val + max(leftGain, rightGain) to the parent.

## Pseudocode

```
function maxPathSum(root):
    maxSum = -infinity

    function maxGain(node):
        if node is null:
            return 0
        leftGain = max(0, maxGain(node.left))
        rightGain = max(0, maxGain(node.right))
        // path through this node
        maxSum = max(maxSum, node.val + leftGain + rightGain)
        // return max single-branch contribution
        return node.val + max(leftGain, rightGain)

    maxGain(root)
    return maxSum
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node exactly once |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Separate "global answer" (can use both branches) from "return value" (must pick one branch) -- this dual-tracking pattern appears in many tree path problems.

## Edge Cases

- All negative values (answer is the least negative single node)
- Single node tree
- Tree where the best path does not go through the root
- Nodes with value 0
