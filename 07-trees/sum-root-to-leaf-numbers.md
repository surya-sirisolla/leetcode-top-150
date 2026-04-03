# Sum Root to Leaf Numbers

| Field | Value |
|-------|-------|
| **LeetCode** | [#129. Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

Each root-to-leaf path represents a number where digits are concatenated top to bottom (e.g., 1->2->3 = 123). As we traverse, we build the number by multiplying the running total by 10 and adding the current node's value. When we reach a leaf, we add that number to our total sum.

## Approach

1. Start a DFS from the root with a running number of 0.
2. At each node, update the running number: currentNum = currentNum * 10 + node.val.
3. If the node is a leaf, return currentNum.
4. Otherwise, return the sum of recursive calls on left and right children.

## Pseudocode

```
function sumNumbers(root):
    return dfs(root, 0)

function dfs(node, currentNum):
    if node is null:
        return 0
    currentNum = currentNum * 10 + node.val
    if node.left is null and node.right is null:
        return currentNum
    return dfs(node.left, currentNum) + dfs(node.right, currentNum)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Visit every node exactly once |
| **Space** | O(h) | Recursion stack depth equals tree height |

## Key Pattern Takeaway

> Pass a running accumulated value down through recursive calls and collect results at the leaves.

## Edge Cases

- Single node tree (the number is just root.val)
- Tree with nodes containing value 0
- Deep tree where the accumulated number could be large (problem guarantees it fits)
