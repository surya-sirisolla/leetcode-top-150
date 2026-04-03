# Single Number II

| Field | Value |
|-------|-------|
| **LeetCode** | [#137. Single Number II](https://leetcode.com/problems/single-number-ii/) |
| **Difficulty** | Medium |
| **Topic** | Bit Manipulation |

## Intuition

Every number appears three times except one. If we count the total number of set bits at each bit position across all numbers, the bits from tripled numbers contribute a multiple of 3. Taking the count modulo 3 at each position isolates the bits of the single number.

## Approach

1. For each of the 32 bit positions, count how many numbers have that bit set.
2. Take the count modulo 3 -- this gives the bit value of the unique number at that position.
3. If the remainder is 1, set that bit in the result.
4. Return the result.

## Pseudocode

```
function singleNumber(nums):
    result = 0
    for i in range(32):
        bitSum = 0
        for num in nums:
            bitSum += (num >> i) & 1
        if bitSum % 3 != 0:
            result |= (1 << i)
    // Handle negative numbers (sign bit) if needed
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(32n) = O(n) | We check 32 bit positions for each of n numbers |
| **Space** | O(1) | Only a few integer variables |

## Key Pattern Takeaway

> When elements repeat k times except one, count bits at each position and take modulo k -- this generalizes the XOR trick from Single Number I.

## Edge Cases

- Array has only one element
- The unique number is 0
- Negative numbers (need to handle sign bit carefully in languages with fixed-width integers)
- The unique number is the largest or smallest possible integer
