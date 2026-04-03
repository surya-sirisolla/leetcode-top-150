# Add Binary

| Field | Value |
|-------|-------|
| **LeetCode** | [#67. Add Binary](https://leetcode.com/problems/add-binary/) |
| **Difficulty** | Easy |
| **Topic** | Bit Manipulation |

## Intuition

Adding two binary strings works just like adding two decimal numbers by hand -- you process digit by digit from right to left and carry over when the sum exceeds the base. Here the base is 2, so any sum >= 2 produces a carry of 1.

## Approach

1. Start two pointers at the end of both strings, and initialize a carry variable to 0.
2. While either pointer is valid or carry is non-zero, sum the current digits of both strings plus carry.
3. Append `sum % 2` to the result and update `carry = sum / 2`.
4. Reverse the result string (since we built it backwards).

## Pseudocode

```
function addBinary(a, b):
    i = len(a) - 1
    j = len(b) - 1
    carry = 0
    result = []

    while i >= 0 or j >= 0 or carry:
        sum = carry
        if i >= 0:
            sum += int(a[i])
            i -= 1
        if j >= 0:
            sum += int(b[j])
            j -= 1
        result.append(str(sum % 2))
        carry = sum // 2

    return reverse(result) joined as string
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(max(m, n)) | We iterate through the longer of the two strings once |
| **Space** | O(max(m, n)) | The result string can be at most one digit longer than the longer input |

## Key Pattern Takeaway

> Simulate manual addition from right to left with a carry variable -- this pattern works for any base (binary, decimal, etc.).

## Edge Cases

- One string is empty
- Strings of different lengths (e.g., "1" + "11")
- Result has an extra leading digit due to carry (e.g., "11" + "1" = "100")
- Both strings are "0"
