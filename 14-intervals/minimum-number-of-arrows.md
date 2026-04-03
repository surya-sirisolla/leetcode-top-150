# Minimum Number of Arrows to Burst Balloons

| Field | Value |
|-------|-------|
| **LeetCode** | [#452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) |
| **Difficulty** | Medium |
| **Topic** | Intervals |

## Intuition

Each balloon is an interval on the x-axis, and an arrow at position `x` bursts all balloons whose interval contains `x`. We want the minimum number of arrows. This is a classic greedy interval scheduling problem: sort by end point, shoot at the earliest ending balloon, and skip all balloons that this arrow also covers. Each time a balloon is not covered, we need a new arrow.

## Approach

1. Sort the balloons by their end coordinate.
2. Shoot the first arrow at the end of the first balloon.
3. Iterate through the remaining balloons. If a balloon's start is greater than the current arrow position, it wasn't burst -- shoot a new arrow at this balloon's end.
4. If a balloon's start is at or before the current arrow position, it's already burst (skip it).
5. Return the total arrow count.

## Pseudocode

```
function findMinArrowShots(points):
    if points is empty:
        return 0

    sort points by end coordinate

    arrows = 1
    arrowPos = points[0].end

    for i from 1 to len(points) - 1:
        if points[i].start > arrowPos:
            arrows += 1
            arrowPos = points[i].end

    return arrows
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log n) | Dominated by the sort step |
| **Space** | O(1) | Only a counter and a position variable (ignoring sort space) |

## Key Pattern Takeaway

> Greedy interval problems that minimize the number of "piercing points" should sort by end coordinate and greedily place each point as late as possible (at the current earliest end).

## Edge Cases

- Single balloon (one arrow needed)
- No overlapping balloons (one arrow per balloon)
- All balloons overlap at one point (one arrow is enough)
- Balloons touching at endpoints (e.g., [1,2] and [2,3] -- one arrow at x=2 bursts both)
- Very large coordinate values (use appropriate data types)
