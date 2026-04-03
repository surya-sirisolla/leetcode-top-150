# Happy Number

| Field | Value |
|-------|-------|
| **LeetCode** | [#202. Happy Number](https://leetcode.com/problems/happy-number/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

A happy number eventually reaches 1 when you repeatedly replace it with the sum of the squares of its digits. If it never reaches 1, it enters an infinite cycle. The key insight is detecting this cycle -- if we see the same number twice, we are in a loop and should return `false`. A HashSet tracks seen numbers, or we can use Floyd's cycle detection (fast/slow pointers).

## Approach

1. Create a HashSet to track numbers we have already seen.
2. Compute the sum of squares of digits of the current number.
3. If the result is 1, return `true`.
4. If the result is already in the set, we have a cycle -- return `false`.
5. Otherwise, add the result to the set and repeat from step 2.

## Pseudocode

```
function isHappy(n):
    seen = HashSet()

    while n != 1:
        if n in seen:
            return false
        seen.add(n)
        n = sumOfSquaredDigits(n)

    return true

function sumOfSquaredDigits(n):
    total = 0
    while n > 0:
        digit = n % 10
        total += digit * digit
        n = n / 10  // integer division
    return total
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log n) | The number of digits is log10(n); the chain length is bounded by a constant for 32-bit integers |
| **Space** | O(log n) | HashSet stores the numbers seen in the chain. O(1) if using Floyd's cycle detection |

## Key Pattern Takeaway

> When a process might loop forever, use a HashSet to detect cycles by tracking previously seen states. Floyd's fast/slow pointer is the O(1) space alternative.

## Edge Cases

- n = 1 (immediately `true`)
- n = 2 (enters a cycle: 2 -> 4 -> 16 -> 37 -> 58 -> 89 -> 145 -> 42 -> 20 -> 4)
- Large numbers (digit-squaring rapidly reduces the magnitude)
