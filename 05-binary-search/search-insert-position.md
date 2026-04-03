# Search Insert Position

| Field | Value |
|-------|-------|
| **LeetCode** | [#35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) |
| **Difficulty** | Easy |
| **Topic** | Binary Search |

## Intuition

This is a classic binary search with a twist: if the target isn't found, we need to return where it would be inserted to keep the array sorted. Standard binary search naturally converges to this position. When the loop ends, the `left` pointer sits exactly at the insertion point.

## Approach

1. Set `left = 0` and `right = nums.length - 1`.
2. While `left <= right`, compute `mid`.
3. If `nums[mid] == target`, return `mid`.
4. If `nums[mid] < target`, move `left = mid + 1`.
5. If `nums[mid] > target`, move `right = mid - 1`.
6. When the loop ends, return `left` (the insertion index).

## Pseudocode

```
function searchInsert(nums, target):
    left = 0
    right = nums.length - 1

    while left <= right:
        mid = left + (right - left) / 2
        if nums[mid] == target:
            return mid
        else if nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return left
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Standard binary search halves the search space each step |
| **Space** | O(1) | Only a few pointer variables |

## Key Pattern Takeaway

> When binary search ends without finding the target, the `left` pointer gives the correct insertion index for maintaining sorted order.

## Edge Cases

- Target smaller than all elements: returns 0
- Target larger than all elements: returns nums.length
- Target already exists: returns its index
- Single element array: compare and return 0 or 1
