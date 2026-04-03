# Merge Intervals

| Field | Value |
|-------|-------|
| **LeetCode** | [#56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) |
| **Difficulty** | Medium |
| **Topic** | Intervals |

## Intuition

To merge overlapping intervals, first sort them by start time. Then, overlapping intervals will be adjacent in the sorted order. We iterate through and greedily merge: if the current interval overlaps with the last one in our result (its start is less than or equal to the previous end), we extend the previous interval's end. Otherwise, we start a new merged interval.

## Approach

1. Sort the intervals by their start time.
2. Initialize a result list with the first interval.
3. For each subsequent interval, compare it with the last interval in the result.
4. If they overlap (`current.start <= last.end`), merge by updating `last.end = max(last.end, current.end)`.
5. If they don't overlap, append the current interval to the result.
6. Return the result.

## Pseudocode

```
function merge(intervals):
    sort intervals by start time

    merged = [intervals[0]]

    for i from 1 to len(intervals) - 1:
        last = merged[len(merged) - 1]
        current = intervals[i]

        if current.start <= last.end:
            last.end = max(last.end, current.end)
        else:
            merged.append(current)

    return merged
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log n) | Dominated by the sort step |
| **Space** | O(n) | Result list can hold up to n intervals in the worst case (no overlaps) |

## Key Pattern Takeaway

> Sort intervals by start time, then linearly merge overlapping ones by comparing each interval's start against the previous interval's end.

## Edge Cases

- Single interval (return it as-is)
- All intervals overlap (merge into one)
- No intervals overlap (return the sorted list unchanged)
- One interval fully contains another (e.g., [1,10] and [3,5])
- Intervals with identical start times
