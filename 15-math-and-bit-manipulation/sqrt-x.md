# Sqrt(x)

| Field | Value |
|-------|-------|
| **LeetCode** | [#69. Sqrt(x)](https://leetcode.com/problems/sqrtx/) |
| **Difficulty** | Easy |
| **Topic** | Math |

## Intuition

Finding the integer square root of x means finding the largest integer r such that r * r <= x. Since the answer lies in the sorted range [0, x], binary search is a natural fit. We search for the boundary where mid*mid <= x but (mid+1)*(mid+1) > x.

## Approach

1. Handle the base case: if x < 2, return x.
2. Set left = 1, right = x / 2 (sqrt is always <= x/2 for x >= 4).
3. Binary search: compute mid and check mid * mid against x.
4. If mid * mid == x, return mid.
5. If mid * mid < x, move left to mid + 1 (but save mid as a candidate).
6. If mid * mid > x, move right to mid - 1.
7. Return the last valid candidate.

## Pseudocode

```
function mySqrt(x):
    if x < 2:
        return x
    left = 1
    right = x / 2
    while left <= right:
        mid = left + (right - left) / 2
        if mid * mid == x:
            return mid
        else if mid * mid < x:
            left = mid + 1
        else:
            right = mid - 1
    return right
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | Binary search halves the range each iteration |
| **Space** | O(1) | Only a few pointer variables |

## Key Pattern Takeaway

> Binary search on the answer space is a powerful technique whenever you need to find a value satisfying a monotonic condition.

## Edge Cases

- x = 0 (return 0)
- x = 1 (return 1)
- Perfect squares (e.g., x = 16 returns exactly 4)
- Large x values (use long to avoid overflow when computing mid * mid)
