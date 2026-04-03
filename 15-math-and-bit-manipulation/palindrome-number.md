# Palindrome Number

| Field | Value |
|-------|-------|
| **LeetCode** | [#9. Palindrome Number](https://leetcode.com/problems/palindrome-number/) |
| **Difficulty** | Easy |
| **Topic** | Math |

## Intuition

Instead of converting to a string, we can reverse only the second half of the number and compare it with the first half. We keep extracting the last digit from x and building the reversed half until the reversed half is >= the remaining x.

## Approach

1. Return false immediately for negative numbers and numbers ending in 0 (except 0 itself).
2. Build a reversed number by repeatedly taking `x % 10` and adding it to `reversed * 10`.
3. Simultaneously divide x by 10.
4. Stop when `reversed >= x` (we have processed at least half the digits).
5. Compare: `x == reversed` (even-length) or `x == reversed / 10` (odd-length, middle digit ignored).

## Pseudocode

```
function isPalindrome(x):
    if x < 0 or (x % 10 == 0 and x != 0):
        return false
    reversed = 0
    while x > reversed:
        reversed = reversed * 10 + x % 10
        x = x / 10
    return x == reversed or x == reversed / 10
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | We process half the digits (number of digits is log10(n)) |
| **Space** | O(1) | Only a single integer for the reversed half |

## Key Pattern Takeaway

> Reversing only half the number avoids overflow issues and achieves O(1) space without string conversion.

## Edge Cases

- Negative numbers (never palindromes)
- Single digit numbers (always palindromes)
- Numbers ending in 0 (e.g., 10 is not a palindrome)
- x = 0 (is a palindrome)
