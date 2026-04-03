# Evaluate Reverse Polish Notation

| Field | Value |
|-------|-------|
| **LeetCode** | [#150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) |
| **Difficulty** | Medium |
| **Topic** | Stack |

## Intuition

Reverse Polish Notation (RPN) puts operators after their operands (e.g., `3 4 +` means `3 + 4`). A stack is the natural data structure: push numbers, and when you encounter an operator, pop two operands, apply the operator, and push the result back. The final value on the stack is the answer.

## Approach

1. Create an empty stack.
2. Iterate through each token in the input array.
3. If the token is a number, push it onto the stack.
4. If the token is an operator (`+`, `-`, `*`, `/`), pop two operands (second popped is the left operand, first popped is the right operand), apply the operation, and push the result.
5. After processing all tokens, the stack contains exactly one element -- the answer.

## Pseudocode

```
function evalRPN(tokens):
    stack = []

    for token in tokens:
        if token is an operator (+, -, *, /):
            b = stack.pop()  // right operand
            a = stack.pop()  // left operand

            if token == "+": stack.push(a + b)
            if token == "-": stack.push(a - b)
            if token == "*": stack.push(a * b)
            if token == "/": stack.push(truncate(a / b))  // truncate toward zero
        else:
            stack.push(parseInt(token))

    return stack.pop()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the tokens |
| **Space** | O(n) | Stack holds at most n/2 + 1 operands at any time |

## Key Pattern Takeaway

> RPN evaluation is the textbook stack application: push operands, pop-and-compute on operators. The order of popping matters for non-commutative operations (subtraction, division).

## Edge Cases

- Single number input (just return that number)
- Division truncates toward zero (e.g., `6 / -132 = 0`, not `-1`)
- Negative numbers as tokens (e.g., `"-3"`)
- Expression resulting in negative values
- Large intermediate values (watch for integer overflow)
