# Find Minimum in Rotated Sorted Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) |
| **Difficulty** | Medium |
| **Topic** | Binary Search |

## Intuition

In a rotated sorted array, the minimum element is the point where the rotation happened -- the only place where a number is smaller than its predecessor. Using binary search, we compare `mid` with `right`: if `nums[mid] > nums[right]`, the minimum is in the right half (the rotation break is there); otherwise, it's in the left half including mid.

## Approach

1. Initialize `left = 0`, `right = n - 1`.
2. While `left < right`:
   - Compute `mid = left + (right - left) / 2`.
   - If `nums[mid] > nums[right]`: the minimum is in `[mid+1, right]`, so set `left = mid + 1`.
   - Else: the minimum is in `[left, mid]`, so set `right = mid`.
3. When `left == right`, `nums[left]` is the minimum.

## Pseudocode

```
function findMin(nums):
    left = 0, right = len(nums) - 1

    while left < right:
        mid = left + (right - left) / 2

        if nums[mid] > nums[right]:
            left = mid + 1      // min is in right half
        else:
            right = mid          // min could be mid itself

    return nums[left]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Binary search halving each iteration |
| **Space** | O(1) | Only pointer variables |

## Key Pattern Takeaway

> Comparing `mid` with `right` (not `left`) reliably determines which half contains the rotation break point in a rotated sorted array.

## Edge Cases

- Array is not rotated (already sorted, minimum is first element)
- Array of length 1 or 2
- Rotation at the last element (e.g., [2, 1])
- All elements are distinct (guaranteed by problem constraints)
