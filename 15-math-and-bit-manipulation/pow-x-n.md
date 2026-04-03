# Pow(x, n)

| Field | Value |
|-------|-------|
| **LeetCode** | [#50. Pow(x, n)](https://leetcode.com/problems/powx-n/) |
| **Difficulty** | Medium |
| **Topic** | Math |

## Intuition

Computing x^n naively requires n multiplications, but we can use binary exponentiation (fast power). The idea is that x^n = (x^2)^(n/2) when n is even, and x * x^(n-1) when n is odd. This halves the exponent at each step, making it logarithmic.

## Approach

1. Handle the base case: if n == 0, return 1.
2. If n is negative, convert the problem to 1 / x^(-n).
3. Use iterative fast exponentiation: if the current exponent is odd, multiply the result by x, then square x and halve n.
4. Return the accumulated result.

## Pseudocode

```
function myPow(x, n):
    if n < 0:
        x = 1 / x
        n = -n
    result = 1
    while n > 0:
        if n is odd:
            result = result * x
        x = x * x
        n = n / 2
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | We halve the exponent in each iteration |
| **Space** | O(1) | Only a few variables for iterative approach |

## Key Pattern Takeaway

> Binary exponentiation (repeated squaring) reduces any power computation from O(n) to O(log n) -- essential for large exponents.

## Edge Cases

- n = 0 (any x^0 = 1)
- n is negative (compute reciprocal)
- x = 0 and n > 0 (result is 0)
- n = Integer.MIN_VALUE (negating it overflows; handle by converting to long or special-casing)
- x = 1 or x = -1 (result depends on parity of n)
