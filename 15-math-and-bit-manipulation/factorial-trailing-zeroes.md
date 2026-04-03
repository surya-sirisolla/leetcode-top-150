# Factorial Trailing Zeroes

| Field | Value |
|-------|-------|
| **LeetCode** | [#172. Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) |
| **Difficulty** | Medium |
| **Topic** | Math |

## Intuition

Trailing zeroes in n! come from factors of 10, and since 10 = 2 x 5, we need pairs of 2 and 5. There are always more factors of 2 than 5, so the number of trailing zeroes equals the number of times 5 appears as a factor. Numbers like 25, 125, etc. contribute extra factors of 5.

## Approach

1. Initialize count to 0.
2. Repeatedly divide n by 5 and add the quotient to count.
3. This counts numbers divisible by 5, then 25, then 125, etc.
4. Return count.

## Pseudocode

```
function trailingZeroes(n):
    count = 0
    while n >= 5:
        n = n / 5
        count += n
    return count
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log5 n) | We divide by 5 in each iteration |
| **Space** | O(1) | Only a counter variable |

## Key Pattern Takeaway

> Counting prime factor p in n! uses the formula: n/p + n/p^2 + n/p^3 + ... -- a powerful technique for factorial-related problems.

## Edge Cases

- n = 0 (0 trailing zeroes)
- n < 5 (0 trailing zeroes)
- n = 25 (6 trailing zeroes, since 25 contributes an extra 5)
- Very large n (the loop still runs in O(log n))
