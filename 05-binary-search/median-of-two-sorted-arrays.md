# Median of Two Sorted Arrays

| Field | Value |
|-------|-------|
| **LeetCode** | [#4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) |
| **Difficulty** | Hard |
| **Topic** | Binary Search |

## Intuition

Finding the median means partitioning the combined elements into two equal halves. Instead of merging both arrays (O(n+m)), we binary search on the shorter array to find the correct partition point. At the right partition, all elements on the left side are smaller than all elements on the right side. The median is derived from the boundary elements of this partition.

## Approach

1. Ensure `nums1` is the shorter array (swap if needed) for efficiency.
2. Binary search on `nums1`. Let `i` be the partition index in `nums1` and `j = (n+m+1)/2 - i` in `nums2`.
3. Define boundary values:
   - `maxLeft1 = nums1[i-1]` (or -infinity if i == 0)
   - `minRight1 = nums1[i]` (or +infinity if i == len(nums1))
   - `maxLeft2 = nums2[j-1]` (or -infinity if j == 0)
   - `minRight2 = nums2[j]` (or +infinity if j == len(nums2))
4. Valid partition when `maxLeft1 <= minRight2` AND `maxLeft2 <= minRight1`.
5. If valid:
   - Odd total: median = `max(maxLeft1, maxLeft2)`
   - Even total: median = `(max(maxLeft1, maxLeft2) + min(minRight1, minRight2)) / 2`
6. If `maxLeft1 > minRight2`, search left: `right = i - 1`.
7. Else search right: `left = i + 1`.

## Pseudocode

```
function findMedianSortedArrays(nums1, nums2):
    if len(nums1) > len(nums2):
        swap(nums1, nums2)

    n = len(nums1), m = len(nums2)
    left = 0, right = n
    half = (n + m + 1) / 2

    while left <= right:
        i = (left + right) / 2       // partition in nums1
        j = half - i                   // partition in nums2

        maxLeft1  = -INF if i == 0 else nums1[i - 1]
        minRight1 = +INF if i == n else nums1[i]
        maxLeft2  = -INF if j == 0 else nums2[j - 1]
        minRight2 = +INF if j == m else nums2[j]

        if maxLeft1 <= minRight2 and maxLeft2 <= minRight1:
            if (n + m) is odd:
                return max(maxLeft1, maxLeft2)
            else:
                return (max(maxLeft1, maxLeft2) + min(minRight1, minRight2)) / 2.0
        else if maxLeft1 > minRight2:
            right = i - 1
        else:
            left = i + 1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log(min(n, m))) | Binary search on the shorter array |
| **Space** | O(1) | Only boundary variables and pointers |

## Key Pattern Takeaway

> Binary search on partition index of the smaller array to split two sorted arrays into two equal halves is the key to O(log(min(n,m))) median finding.

## Edge Cases

- One array is empty (median is purely from the other array)
- Arrays of length 1 each
- All elements of one array are smaller than all elements of the other
- Even vs odd total length (affects median calculation)
- Arrays with duplicate values
