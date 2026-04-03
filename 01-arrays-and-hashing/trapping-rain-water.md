# Trapping Rain Water

| Field | Value |
|-------|-------|
| **LeetCode** | [#42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) |
| **Difficulty** | Hard |
| **Topic** | Arrays & Two Pointers |

## Intuition

Water trapped at any position depends on the minimum of the tallest bar to its left and the tallest bar to its right, minus the height at that position. Instead of precomputing left-max and right-max arrays, we can use two pointers from both ends. The pointer with the smaller max moves inward, because we know the water level at that side is the bottleneck.

## Approach

1. Initialize two pointers `left = 0` and `right = n - 1`.
2. Track `leftMax = 0` and `rightMax = 0`.
3. While `left < right`:
   - If `height[left] <= height[right]`: if `height[left] >= leftMax`, update `leftMax`; else add `leftMax - height[left]` to result. Move `left` right.
   - Else: if `height[right] >= rightMax`, update `rightMax`; else add `rightMax - height[right]` to result. Move `right` left.
4. Return total water.

## Pseudocode

```
function trap(height):
    left = 0, right = len(height) - 1
    leftMax = 0, rightMax = 0
    water = 0

    while left < right:
        if height[left] <= height[right]:
            if height[left] >= leftMax:
                leftMax = height[left]
            else:
                water += leftMax - height[left]
            left++
        else:
            if height[right] >= rightMax:
                rightMax = height[right]
            else:
                water += rightMax - height[right]
            right--

    return water
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass with two pointers |
| **Space** | O(1) | Only a few variables used |

## Key Pattern Takeaway

> Two-pointer technique from both ends is ideal when each element's answer depends on the max/min from both sides.

## Edge Cases

- Array with fewer than 3 elements (no water can be trapped)
- Flat surface (all same height)
- Strictly increasing or decreasing heights (no water)
- Single tall bar in the middle with slopes on both sides
