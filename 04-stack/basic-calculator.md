# Basic Calculator

| Field | Value |
|-------|-------|
| **LeetCode** | [#224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) |
| **Difficulty** | Hard |
| **Topic** | Stack |

## Intuition

We need to evaluate an expression with `+`, `-`, parentheses, and non-negative integers. The tricky part is handling nested parentheses that can change the sign of an entire sub-expression. The stack helps us "save" the current result and sign before entering parentheses, and "restore" them when we exit. Think of each `(` as starting a fresh calculation and `)` as merging it back.

## Approach

1. Initialize `result = 0`, `currentNumber = 0`, and `sign = 1` (positive).
2. Iterate through each character:
   - **Digit**: build the multi-digit number.
   - **`+`**: add `sign * currentNumber` to result, reset `currentNumber`, set `sign = 1`.
   - **`-`**: add `sign * currentNumber` to result, reset `currentNumber`, set `sign = -1`.
   - **`(`**: push current `result` and `sign` onto the stack, then reset `result = 0` and `sign = 1` to start a fresh sub-expression.
   - **`)`**: add `sign * currentNumber` to result, reset `currentNumber`. Pop the sign and previous result from the stack. Multiply current result by the popped sign and add to the popped result.
3. After the loop, add any remaining `sign * currentNumber` to result.
4. Return `result`.

## Pseudocode

```
function calculate(s):
    stack = []
    result = 0
    currentNumber = 0
    sign = 1

    for char in s:
        if char is digit:
            currentNumber = currentNumber * 10 + int(char)
        else if char == '+':
            result += sign * currentNumber
            currentNumber = 0
            sign = 1
        else if char == '-':
            result += sign * currentNumber
            currentNumber = 0
            sign = -1
        else if char == '(':
            stack.push(result)
            stack.push(sign)
            result = 0
            sign = 1
        else if char == ')':
            result += sign * currentNumber
            currentNumber = 0
            result *= stack.pop()   // the sign before '('
            result += stack.pop()   // the result before '('

    result += sign * currentNumber  // don't forget the last number
    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the string |
| **Space** | O(n) | Stack depth proportional to nesting level, worst case O(n) |

## Key Pattern Takeaway

> For expression evaluation with parentheses, use a stack to save and restore the "outer context" (accumulated result and sign) when entering and exiting nested sub-expressions.

## Edge Cases

- Single number with no operators (e.g., `"42"`)
- Leading spaces or spaces between characters
- Unary minus at the beginning (e.g., `"-1 + 2"` -- handle by initial `sign = 1` and letting `-` set sign to `-1`)
- Deeply nested parentheses (e.g., `"((((1))))"`)
- Expression like `"1-(2+3)"` where parentheses flip the sign for all inner terms
