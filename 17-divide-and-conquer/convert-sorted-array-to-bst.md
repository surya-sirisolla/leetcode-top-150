# Convert Sorted Array to Binary Search Tree

| Field | Value |
|-------|-------|
| **LeetCode** | [#108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-bst/) |
| **Difficulty** | Easy |
| **Topic** | Divide & Conquer |

## Intuition

A sorted array is essentially the inorder traversal of a BST. To build a height-balanced BST, we pick the middle element as the root (so left and right halves have roughly equal size), then recursively do the same for the left and right subarrays. This is a classic divide and conquer pattern where the middle element naturally becomes the parent.

## Approach

1. Find the middle index of the current subarray.
2. Create a tree node with the middle element as the value.
3. Recursively build the left subtree from the left half of the array.
4. Recursively build the right subtree from the right half of the array.
5. Return the root node.

## Pseudocode

```
function sortedArrayToBST(nums):
    return build(nums, 0, nums.length - 1)

function build(nums, left, right):
    if left > right:
        return null

    mid = left + (right - left) / 2
    node = new TreeNode(nums[mid])
    node.left = build(nums, left, mid - 1)
    node.right = build(nums, mid + 1, right)
    return node
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Every element is visited exactly once to create a node |
| **Space** | O(log n) | Recursion stack depth equals the height of a balanced BST |

## Key Pattern Takeaway

> When building a balanced BST from sorted data, always pick the middle element as root to ensure equal partition of elements.

## Edge Cases

- Empty array: return null
- Single element array: return a single node with no children
- Even-length array: either of the two middle elements can be chosen as root (both produce valid balanced BSTs)
