# Find K Pairs with Smallest Sums

| Field | Value |
|-------|-------|
| **LeetCode** | [#373. Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) |
| **Difficulty** | Medium |
| **Topic** | Heap / Priority Queue |

## Intuition

Both arrays are sorted, so the smallest possible sum is nums1[0] + nums2[0]. The next candidates come from incrementing one index at a time. We use a min-heap to always expand the next smallest sum without generating all possible pairs upfront.

## Approach

1. Push the pair (nums1[0] + nums2[j], 0, j) for j from 0 to min(k, len(nums2))-1 into a min-heap. This seeds the heap with the smallest possible sums using nums1[0].
2. Pop the smallest sum from the heap. Add the pair (nums1[i], nums2[j]) to the result.
3. If i+1 is within bounds of nums1, push (nums1[i+1] + nums2[j], i+1, j) into the heap -- this explores the next row.
4. Repeat until we have k pairs or the heap is empty.

## Pseudocode

```
function kSmallestPairs(nums1, nums2, k):
    result = []
    minHeap = new MinHeap()

    for j from 0 to min(k, len(nums2)) - 1:
        minHeap.push((nums1[0] + nums2[j], 0, j))

    while k > 0 and minHeap is not empty:
        (sum, i, j) = minHeap.pop()
        result.append([nums1[i], nums2[j]])
        k -= 1

        if i + 1 < len(nums1):
            minHeap.push((nums1[i+1] + nums2[j], i+1, j))

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(k log k) | We do at most k pops and k pushes, each costing O(log k) since heap size is bounded by k |
| **Space** | O(k) | The heap holds at most k elements at any time |

## Key Pattern Takeaway

> When finding the k smallest/largest from a sorted matrix or pair of sorted arrays, use a min-heap to lazily expand candidates one step at a time instead of generating all combinations.

## Edge Cases

- k is larger than the total number of possible pairs
- One or both arrays have only one element
- Arrays contain negative numbers (sums can be negative)
- Duplicate values in either array
