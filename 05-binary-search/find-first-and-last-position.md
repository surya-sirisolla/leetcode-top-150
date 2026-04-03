# Find First and Last Position of Element in Sorted Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) |
| **Difficulty** | Medium |
| **Topic** | Binary Search |

## Intuition

Since the array is sorted and we need O(log n), we use binary search twice: once to find the leftmost (first) occurrence and once to find the rightmost (last) occurrence. The trick is modifying standard binary search so that when we find the target, we keep searching in one direction instead of returning immediately.

## Approach

1. **Find first position**: Binary search where, upon finding `target`, we set `right = mid - 1` to keep searching left for an earlier occurrence. Record `mid` as a candidate.
2. **Find last position**: Binary search where, upon finding `target`, we set `left = mid + 1` to keep searching right for a later occurrence. Record `mid` as a candidate.
3. Return `[first, last]`. If target is not found, return `[-1, -1]`.

## Pseudocode

```
function searchRange(nums, target):
    return [findFirst(nums, target), findLast(nums, target)]

function findFirst(nums, target):
    left = 0, right = len(nums) - 1
    result = -1
    while left <= right:
        mid = left + (right - left) / 2
        if nums[mid] == target:
            result = mid
            right = mid - 1    // keep searching left
        else if nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return result

function findLast(nums, target):
    left = 0, right = len(nums) - 1
    result = -1
    while left <= right:
        mid = left + (right - left) / 2
        if nums[mid] == target:
            result = mid
            left = mid + 1     // keep searching right
        else if nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Two binary searches, each O(log n) |
| **Space** | O(1) | Only pointers and result variables |

## Key Pattern Takeaway

> To find the first/last occurrence with binary search, don't return on match -- instead save the result and keep searching in the desired direction.

## Edge Cases

- Target not present in the array (return [-1, -1])
- Target appears only once (first == last)
- All elements are the same and equal to target
- Empty array
- Target is smaller or larger than all elements
