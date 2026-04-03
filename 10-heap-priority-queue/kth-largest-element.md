# Kth Largest Element in an Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| **Difficulty** | Medium |
| **Topic** | Heap / Priority Queue |

## Intuition

Instead of sorting the entire array, we can use a min-heap of size k to efficiently track the k largest elements. The root of this heap is always the kth largest element because every element below it in the heap is among the top k.

## Approach

1. Build a min-heap and add the first k elements from the array.
2. For each remaining element, compare it with the heap root (the smallest of the k largest so far).
3. If the current element is larger than the root, pop the root and push the current element.
4. After processing all elements, the root of the heap is the kth largest element.

## Pseudocode

```
function findKthLargest(nums, k):
    minHeap = new MinHeap()

    for num in nums:
        minHeap.push(num)
        if minHeap.size() > k:
            minHeap.pop()

    return minHeap.peek()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log k) | Each of n elements may trigger a heap push/pop costing O(log k) |
| **Space** | O(k) | The heap stores at most k elements |

## Key Pattern Takeaway

> Use a min-heap of size k to find the kth largest element -- the heap root always holds the answer.

## Edge Cases

- k equals the array length (answer is the minimum element)
- k equals 1 (answer is the maximum element)
- Array contains duplicate values
- Array has only one element
