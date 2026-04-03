# Bitwise AND of Numbers Range

| Field | Value |
|-------|-------|
| **LeetCode** | [#201. Bitwise AND of Numbers Range](https://leetcode.com/problems/bitwise-and-of-numbers-range/) |
| **Difficulty** | Medium |
| **Topic** | Bit Manipulation |

## Intuition

When you AND all numbers in a range [left, right], any bit position where at least one number has a 0 will result in 0. As numbers increment, the lower bits flip frequently, so they get zeroed out. The result is just the common prefix of left and right in binary.

## Approach

1. Keep right-shifting both `left` and `right` until they are equal (this finds the common prefix).
2. Count how many shifts were performed.
3. Left-shift the common prefix back by the shift count to restore the original bit positions.

## Pseudocode

```
function rangeBitwiseAnd(left, right):
    shift = 0
    while left != right:
        left = left >> 1
        right = right >> 1
        shift += 1
    return left << shift
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | At most 32 iterations (number of bits in an integer) |
| **Space** | O(1) | Only a shift counter variable |

## Key Pattern Takeaway

> The bitwise AND of a range equals the common binary prefix of the range endpoints -- all differing lower bits get zeroed out.

## Edge Cases

- left == right (result is left itself)
- left == 0 (result is always 0)
- left and right differ in the highest bit (result is 0)
- Very large range spanning many bit flips
