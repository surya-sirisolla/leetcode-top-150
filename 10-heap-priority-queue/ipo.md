# IPO

| Field | Value |
|-------|-------|
| **LeetCode** | [#502. IPO](https://leetcode.com/problems/ipo/) |
| **Difficulty** | Hard |
| **Topic** | Heap / Priority Queue |

## Intuition

This is a greedy problem: at each step, pick the most profitable project you can currently afford. Use a min-heap to track projects by their capital requirement and a max-heap to quickly find the highest-profit project among those you can afford with your current capital.

## Approach

1. Pair each project's capital and profit together, then push all pairs into a min-heap sorted by capital.
2. For up to k rounds, pop all projects from the min-heap whose capital requirement is less than or equal to current capital, and push their profits into a max-heap.
3. If the max-heap is empty, stop (no affordable projects left). Otherwise pop the top profit and add it to current capital.
4. Return the final capital after at most k selections.

## Pseudocode

```
function findMaximizedCapital(k, w, profits, capital):
    minCapHeap = min-heap of (capital[i], profits[i]) for all i
    maxProfitHeap = max-heap

    for i from 0 to k-1:
        while minCapHeap is not empty and minCapHeap.peek().capital <= w:
            maxProfitHeap.push(minCapHeap.pop().profit)

        if maxProfitHeap is empty:
            break

        w += maxProfitHeap.pop()

    return w
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log n) | Each project is pushed/popped from heaps at most once; each operation is O(log n) |
| **Space** | O(n) | Both heaps together store all n projects |

## Key Pattern Takeaway

> Use two heaps (min-heap for unlocking items by threshold, max-heap for greedily picking the best available) when you need to repeatedly select the best option from a growing pool.

## Edge Cases

- Starting capital is 0 and no project has 0 capital requirement (return 0)
- k is larger than the number of projects
- All projects have the same capital requirement
- Only one project is available
