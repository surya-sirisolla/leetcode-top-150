# Plus One

| Field | Value |
|-------|-------|
| **LeetCode** | [#66. Plus One](https://leetcode.com/problems/plus-one/) |
| **Difficulty** | Easy |
| **Topic** | Math |

## Intuition

Adding one to a number represented as an array of digits is straightforward unless there is a carry. The only tricky case is when digits are all 9s (like 999), which produces a carry that increases the array length. We process from the last digit and propagate the carry leftward.

## Approach

1. Start from the last digit and add 1.
2. If the digit becomes 10, set it to 0 and carry 1 to the next position.
3. If the digit is less than 10, we are done -- return the array.
4. If we exit the loop with a remaining carry, prepend 1 to the array (e.g., 999 -> 1000).

## Pseudocode

```
function plusOne(digits):
    for i from len(digits) - 1 down to 0:
        digits[i] += 1
        if digits[i] < 10:
            return digits
        digits[i] = 0
    return [1] + digits
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | In the worst case we traverse all n digits |
| **Space** | O(1) | Modified in place (O(n) only if we need to prepend a 1) |

## Key Pattern Takeaway

> Process digit arrays from right to left with carry propagation -- early return when no carry remains for efficiency.

## Edge Cases

- All 9s (e.g., [9, 9, 9] -> [1, 0, 0, 0])
- Single digit (e.g., [5] -> [6])
- No carry needed (e.g., [1, 2, 3] -> [1, 2, 4])
