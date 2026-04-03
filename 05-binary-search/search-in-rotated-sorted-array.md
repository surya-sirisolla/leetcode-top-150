# Search in Rotated Sorted Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) |
| **Difficulty** | Medium |
| **Topic** | Binary Search |

## Intuition

A rotated sorted array has two sorted halves. At each step of binary search, one half is always sorted. We check if the target lies within the sorted half. If it does, we search there; otherwise, we search the other half. This lets us eliminate half the array each iteration just like normal binary search.

## Approach

1. Initialize `left = 0`, `right = n - 1`.
2. While `left <= right`:
   - Compute `mid = left + (right - left) / 2`.
   - If `nums[mid] == target`, return `mid`.
   - Determine which half is sorted:
     - If `nums[left] <= nums[mid]` (left half is sorted):
       - If `nums[left] <= target < nums[mid]`, search left: `right = mid - 1`.
       - Else search right: `left = mid + 1`.
     - Else (right half is sorted):
       - If `nums[mid] < target <= nums[right]`, search right: `left = mid + 1`.
       - Else search left: `right = mid - 1`.
3. Return -1 if not found.

## Pseudocode

```
function search(nums, target):
    left = 0, right = len(nums) - 1

    while left <= right:
        mid = left + (right - left) / 2

        if nums[mid] == target:
            return mid

        if nums[left] <= nums[mid]:      // Left half is sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:                             // Right half is sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Standard binary search halving |
| **Space** | O(1) | Only pointers used |

## Key Pattern Takeaway

> In a rotated sorted array, always identify which half is sorted first, then check if the target falls in that sorted range.

## Edge Cases

- Array not rotated at all (normal sorted array)
- Array of length 1
- Target is at the rotation pivot point
- Target does not exist in the array
- Rotation at the very beginning or end
