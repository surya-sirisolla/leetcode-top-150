# Number of 1 Bits

| Field | Value |
|-------|-------|
| **LeetCode** | [#191. Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) |
| **Difficulty** | Easy |
| **Topic** | Bit Manipulation |

## Intuition

We need to count how many bits are set to 1 in a number's binary representation (its Hamming weight). The trick `n & (n - 1)` flips the lowest set bit to 0 each time. So we just keep applying it until n becomes 0, counting each step.

## Approach

1. Initialize a counter to 0.
2. While n is not 0, apply `n = n & (n - 1)` which removes the lowest set bit.
3. Increment the counter each time.
4. Return the counter.

## Pseudocode

```
function hammingWeight(n):
    count = 0
    while n != 0:
        n = n & (n - 1)
        count += 1
    return count
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(k) | Where k is the number of set bits (at most 32) |
| **Space** | O(1) | Only a counter variable |

## Key Pattern Takeaway

> `n & (n - 1)` clears the lowest set bit -- use this trick whenever you need to count or manipulate individual set bits efficiently.

## Edge Cases

- n = 0 (no bits set, answer is 0)
- n = 2^31 - 1 (all 31 bits set)
- Power of 2 (only one bit set, answer is 1)
