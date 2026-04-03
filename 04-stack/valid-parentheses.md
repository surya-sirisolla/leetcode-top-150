# Valid Parentheses

| Field | Value |
|-------|-------|
| **LeetCode** | [#20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) |
| **Difficulty** | Easy |
| **Topic** | Stack |

## Intuition

A string of brackets is valid if every opening bracket has a matching closing bracket in the correct order. A stack is perfect here: push every opening bracket, and when you see a closing bracket, pop the stack and check that it matches. If the stack is empty at the end and every match was correct, the string is valid.

## Approach

1. Create an empty stack and a HashMap mapping closing brackets to their opening counterparts.
2. Iterate through each character in the string.
3. If it's an opening bracket (`(`, `{`, `[`), push it onto the stack.
4. If it's a closing bracket, check if the stack is non-empty and the top matches. If yes, pop. If no, return `false`.
5. After the loop, return `true` only if the stack is empty.

## Pseudocode

```
function isValid(s):
    stack = []
    matchMap = { ')': '(', '}': '{', ']': '[' }

    for char in s:
        if char in matchMap:
            if stack is empty or stack.top() != matchMap[char]:
                return false
            stack.pop()
        else:
            stack.push(char)

    return stack is empty
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the string |
| **Space** | O(n) | Stack can hold up to n/2 opening brackets in the worst case |

## Key Pattern Takeaway

> Use a stack to match nested or paired structures -- push on open, pop and validate on close.

## Edge Cases

- Empty string (valid by definition)
- Single character (always invalid)
- Only opening brackets (stack not empty at end, invalid)
- Only closing brackets (stack underflow, invalid)
- Correctly nested but wrong type (e.g., `"(]"`)
