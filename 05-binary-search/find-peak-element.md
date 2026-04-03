# Find Peak Element

| Field | Value |
|-------|-------|
| **LeetCode** | [#162. Find Peak Element](https://leetcode.com/problems/find-peak-element/) |
| **Difficulty** | Medium |
| **Topic** | Binary Search |

## Intuition

A peak element is greater than its neighbors. Since `nums[-1]` and `nums[n]` are treated as negative infinity, a peak is guaranteed to exist. At any index, if the right neighbor is larger, a peak must exist to the right (the sequence is going up). If the left neighbor is larger, a peak must exist to the left. This lets us binary search by always moving toward the uphill side.

## Approach

1. Set `left = 0`, `right = nums.length - 1`.
2. While `left < right`:
   - Compute `mid`.
   - If `nums[mid] < nums[mid + 1]`, a peak exists to the right: `left = mid + 1`.
   - Otherwise, a peak exists at `mid` or to the left: `right = mid`.
3. When `left == right`, that index is a peak. Return it.

## Pseudocode

```
function findPeakElement(nums):
    left = 0
    right = nums.length - 1

    while left < right:
        mid = left + (right - left) / 2
        if nums[mid] < nums[mid + 1]:
            left = mid + 1
        else:
            right = mid

    return left
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Search space halves each iteration |
| **Space** | O(1) | Only pointer variables |

## Key Pattern Takeaway

> Binary search works on non-sorted arrays when there's a directional property (uphill/downhill) that guarantees the answer lies on one side.

## Edge Cases

- Single element: it is the peak by definition
- Strictly increasing array: last element is the peak
- Strictly decreasing array: first element is the peak
- Multiple peaks: any one valid peak is an acceptable answer
