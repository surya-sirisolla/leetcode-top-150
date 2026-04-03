# Generate Parentheses

| Field | Value |
|-------|-------|
| **LeetCode** | [#22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

We need to generate all valid combinations of n pairs of parentheses. At each position, we can either add '(' or ')'. The constraints are: we can add '(' if we haven't used all n opening brackets, and we can add ')' only if the count of ')' so far is less than the count of '(' (to keep the string valid). This naturally forms a backtracking tree.

## Approach

1. Track two counters: `open` (number of '(' placed) and `close` (number of ')' placed).
2. If `open < n`, we can add '(' and recurse.
3. If `close < open`, we can add ')' and recurse.
4. When the string length reaches 2*n, we have a valid combination -- add it to results.
5. Backtrack by removing the last character.

## Pseudocode

```
function generateParenthesis(n):
    result = []
    backtrack(n, 0, 0, [], result)
    return result

function backtrack(n, open, close, current, result):
    if len(current) == 2 * n:
        result.append("".join(current))
        return

    if open < n:
        current.append('(')
        backtrack(n, open + 1, close, current, result)
        current.pop()

    if close < open:
        current.append(')')
        backtrack(n, open + 1, close + 1, current, result)
        current.pop()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(4^n / sqrt(n)) | The nth Catalan number bounds the number of valid sequences |
| **Space** | O(n) | Recursion depth is 2n, current string has at most 2n characters |

## Key Pattern Takeaway

> Use open/close counters as constraints to prune invalid branches early -- only add ')' when it won't create an invalid prefix.

## Edge Cases

- n = 0 -- return [""] or [] depending on interpretation
- n = 1 -- only "()"
- Large n -- output grows as Catalan numbers
