# Container With Most Water

| Field | Value |
|-------|-------|
| **LeetCode** | [#11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) |
| **Difficulty** | Medium |
| **Topic** | Two Pointers |

## Intuition

The area of water between two lines is determined by the shorter line times the distance between them. Start with the widest container (pointers at both ends) and greedily shrink inward by always moving the pointer at the shorter line, because keeping the shorter line can never produce a better result as width decreases.

## Approach

1. Set `left = 0`, `right = len(height) - 1`, and `maxArea = 0`.
2. While `left < right`:
   - Calculate `area = min(height[left], height[right]) * (right - left)`.
   - Update `maxArea` if `area` is larger.
   - Move the pointer pointing to the shorter line inward (if equal, move either).
3. Return `maxArea`.

## Pseudocode

```
function maxArea(height):
    left = 0
    right = len(height) - 1
    maxArea = 0

    while left < right:
        w = right - left
        h = min(height[left], height[right])
        maxArea = max(maxArea, w * h)

        if height[left] < height[right]:
            left++
        else:
            right--

    return maxArea
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each pointer moves inward; total moves = n - 1 |
| **Space** | O(1) | Only a few variables for tracking pointers and max area |

## Key Pattern Takeaway

> When optimizing over pairs in a sorted/ordered structure, start with the widest window and shrink from the less promising side.

## Edge Cases

- All heights are equal (any pair gives the same height, width determines area)
- Heights are strictly increasing or decreasing (max area is always at the widest pair)
- Array has exactly two elements (only one possible container)
- Very large height values (ensure no integer overflow in area calculation)
