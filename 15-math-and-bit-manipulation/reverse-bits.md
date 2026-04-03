# Reverse Bits

| Field | Value |
|-------|-------|
| **LeetCode** | [#190. Reverse Bits](https://leetcode.com/problems/reverse-bits/) |
| **Difficulty** | Easy |
| **Topic** | Bit Manipulation |

## Intuition

To reverse the bits of a 32-bit integer, we extract each bit from the input one at a time (from the least significant end) and place it into the reversed position in our result. Think of it like reading a number backwards -- we pull from the right of the input and push to the left of the output.

## Approach

1. Initialize result to 0.
2. Loop 32 times (once per bit).
3. In each iteration, left-shift result by 1 to make room, then OR it with the last bit of n (n & 1).
4. Right-shift n by 1 to process the next bit.
5. Return result after all 32 bits are processed.

## Pseudocode

```
function reverseBits(n):
    result = 0
    for i in range(32):
        result = (result << 1) | (n & 1)
        n = n >> 1
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | Always exactly 32 iterations regardless of input |
| **Space** | O(1) | Only a single integer variable for the result |

## Key Pattern Takeaway

> Extract bits one by one with `n & 1` and `n >> 1`, then build the result by shifting left and OR-ing -- a fundamental bit-by-bit construction pattern.

## Edge Cases

- n = 0 (all zeros, result is 0)
- n = 2^32 - 1 (all ones, result is all ones)
- Only one bit set (e.g., n = 1 should return 2^31)
