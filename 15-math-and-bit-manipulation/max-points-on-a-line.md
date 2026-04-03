# Max Points on a Line

| Field | Value |
|-------|-------|
| **LeetCode** | [#149. Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/) |
| **Difficulty** | Hard |
| **Topic** | Math |

## Intuition

Two points define a line, so for each point, we calculate the slope it forms with every other point. Points sharing the same slope (relative to the anchor point) are collinear. We use a hash map to group points by slope and find the maximum group size.

## Approach

1. For each point i, create a slope-to-count hash map.
2. For every other point j, compute the slope from i to j.
3. To avoid floating point issues, represent slope as a reduced fraction (dy/gcd, dx/gcd) and handle vertical lines separately.
4. Track the maximum count for each anchor point, add 1 (for the anchor itself).
5. Return the global maximum.

## Pseudocode

```
function maxPoints(points):
    if len(points) <= 2:
        return len(points)
    maxCount = 0

    for i in range(len(points)):
        slopeMap = {}
        for j in range(i + 1, len(points)):
            dx = points[j].x - points[i].x
            dy = points[j].y - points[i].y
            g = gcd(dx, dy)
            dx, dy = dx / g, dy / g
            // Normalize sign so (-1, 2) and (1, -2) are same
            if dx < 0:
                dx, dy = -dx, -dy
            else if dx == 0:
                dy = abs(dy)
            slope = (dy, dx)
            slopeMap[slope] += 1
        maxCount = max(maxCount, max(slopeMap.values()) + 1)
    return maxCount
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | For each point we compare with every other point |
| **Space** | O(n) | Slope hash map for each anchor point |

## Key Pattern Takeaway

> To check collinearity, fix one point and group all others by slope using a hash map with reduced-fraction keys to avoid floating point errors.

## Edge Cases

- All points are the same (all on one line)
- Only 1 or 2 points (answer is the number of points)
- Vertical lines (dx = 0, handle separately)
- Duplicate points (all count toward the same line)
