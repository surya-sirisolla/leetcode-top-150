# Insert Interval

| Field | Value |
|-------|-------|
| **LeetCode** | [#57. Insert Interval](https://leetcode.com/problems/insert-interval/) |
| **Difficulty** | Medium |
| **Topic** | Intervals |

## Intuition

Given a sorted, non-overlapping list of intervals, we need to insert a new interval and merge if necessary. The intervals naturally split into three groups: (1) intervals entirely before the new one, (2) intervals that overlap with the new one (these get merged), and (3) intervals entirely after the new one. We handle each group in order.

## Approach

1. Add all intervals that end before the new interval starts (no overlap) to the result.
2. Merge all intervals that overlap with the new interval by updating the new interval's start to `min(start)` and end to `max(end)`.
3. Add the merged new interval to the result.
4. Add all remaining intervals (they start after the new interval ends) to the result.

## Pseudocode

```
function insert(intervals, newInterval):
    result = []
    i = 0
    n = len(intervals)

    // 1. Add all intervals that come before newInterval
    while i < n and intervals[i].end < newInterval.start:
        result.append(intervals[i])
        i += 1

    // 2. Merge overlapping intervals with newInterval
    while i < n and intervals[i].start <= newInterval.end:
        newInterval.start = min(newInterval.start, intervals[i].start)
        newInterval.end = max(newInterval.end, intervals[i].end)
        i += 1
    result.append(newInterval)

    // 3. Add all intervals that come after
    while i < n:
        result.append(intervals[i])
        i += 1

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the intervals list |
| **Space** | O(n) | Result list stores up to n + 1 intervals |

## Key Pattern Takeaway

> When inserting into a sorted interval list, split the problem into three phases: before, overlap (merge), and after. This avoids re-sorting and keeps the solution linear.

## Edge Cases

- New interval goes at the very beginning or very end
- New interval overlaps all existing intervals (merge into one)
- New interval doesn't overlap with anything (just insert in place)
- Empty intervals list (return list with just the new interval)
- New interval is completely contained within an existing interval
