# Single Number

| Field | Value |
|-------|-------|
| **LeetCode** | [#136. Single Number](https://leetcode.com/problems/single-number/) |
| **Difficulty** | Easy |
| **Topic** | Bit Manipulation |

## Intuition

XOR has two key properties: a number XORed with itself is 0, and a number XORed with 0 is itself. If every number appears twice except one, XOR-ing all numbers together cancels out the duplicates, leaving only the single unique number.

## Approach

1. Initialize a variable `result` to 0.
2. XOR every number in the array with `result`.
3. After processing all elements, `result` holds the single number.

## Pseudocode

```
function singleNumber(nums):
    result = 0
    for num in nums:
        result = result ^ num
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only one variable regardless of input size |

## Key Pattern Takeaway

> XOR is the go-to operation for finding the unique element among pairs -- it naturally cancels duplicates without extra space.

## Edge Cases

- Array has only one element (that element is the answer)
- The single number is 0
- Negative numbers (XOR works the same on negative integers)
