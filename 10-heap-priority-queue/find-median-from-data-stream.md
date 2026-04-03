# Find Median from Data Stream

| Field | Value |
|-------|-------|
| **LeetCode** | [#295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) |
| **Difficulty** | Hard |
| **Topic** | Heap / Priority Queue |

## Intuition

Split the stream into two halves: a max-heap for the smaller half and a min-heap for the larger half. The median is always at the top of one or both heaps. By keeping the heaps balanced (sizes differ by at most 1), we get O(1) median access.

## Approach

1. Maintain two heaps: `maxHeap` (stores the smaller half) and `minHeap` (stores the larger half).
2. On `addNum(num)`: push to maxHeap first. Then move maxHeap's top to minHeap to ensure all elements in maxHeap are smaller than those in minHeap.
3. If minHeap becomes larger than maxHeap, move minHeap's top back to maxHeap to rebalance.
4. On `findMedian()`: if heaps are the same size, return the average of both tops. Otherwise return maxHeap's top (the larger heap).

## Pseudocode

```
class MedianFinder:
    maxHeap = new MaxHeap()   // smaller half
    minHeap = new MinHeap()   // larger half

    function addNum(num):
        maxHeap.push(num)
        minHeap.push(maxHeap.pop())

        if minHeap.size() > maxHeap.size():
            maxHeap.push(minHeap.pop())

    function findMedian():
        if maxHeap.size() > minHeap.size():
            return maxHeap.peek()
        return (maxHeap.peek() + minHeap.peek()) / 2
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) per addNum, O(1) per findMedian | Heap push/pop is O(log n); median is just peeking at the tops |
| **Space** | O(n) | All n elements are stored across the two heaps |

## Key Pattern Takeaway

> Use two heaps (max-heap for the lower half, min-heap for the upper half) to maintain a running median in a data stream efficiently.

## Edge Cases

- Only one element added (median is that element)
- Two elements added (median is their average)
- All elements are the same value
- Stream contains negative numbers
- Very large stream of numbers
