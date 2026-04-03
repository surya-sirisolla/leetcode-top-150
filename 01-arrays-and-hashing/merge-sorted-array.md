# Merge Sorted Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) |
| **Difficulty** | Easy |
| **Topic** | Arrays & Hashing |

## Intuition

Since both arrays are already sorted and `nums1` has extra space at the end, we can fill `nums1` from the back. By comparing the largest unused elements from both arrays and placing the bigger one at the current end position, we avoid overwriting elements we still need.

## Approach

1. Start three pointers: `p1` at index `m - 1` (last real element in nums1), `p2` at `n - 1` (last element in nums2), and `p` at `m + n - 1` (last index of nums1).
2. While both `p1` and `p2` are valid, compare `nums1[p1]` and `nums2[p2]`. Place the larger value at `nums1[p]` and decrement the corresponding pointer.
3. If any elements remain in `nums2`, copy them into the front of `nums1`.

## Pseudocode

```
function merge(nums1, m, nums2, n):
    p1 = m - 1
    p2 = n - 1
    p = m + n - 1

    while p1 >= 0 and p2 >= 0:
        if nums1[p1] > nums2[p2]:
            nums1[p] = nums1[p1]
            p1 -= 1
        else:
            nums1[p] = nums2[p2]
            p2 -= 1
        p -= 1

    // Copy remaining elements from nums2
    while p2 >= 0:
        nums1[p] = nums2[p2]
        p2 -= 1
        p -= 1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m + n) | Each element is visited once |
| **Space** | O(1) | Merging in-place within nums1 |

## Key Pattern Takeaway

> When merging into a pre-allocated array, fill from the back to avoid overwriting unprocessed elements.

## Edge Cases

- `n == 0`: nums2 is empty, nums1 is already the answer
- `m == 0`: all elements come from nums2
- All elements in nums2 are larger or smaller than all in nums1
