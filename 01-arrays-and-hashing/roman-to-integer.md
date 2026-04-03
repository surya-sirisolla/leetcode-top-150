# Roman to Integer

| Field | Value |
|-------|-------|
| **LeetCode** | [#13. Roman to Integer](https://leetcode.com/problems/roman-to-integer/) |
| **Difficulty** | Easy |
| **Topic** | Strings & Hash Map |

## Intuition

Roman numerals are additive, but when a smaller-value symbol appears before a larger one (like IV = 4), it means subtraction. So we scan the string and if the current symbol's value is less than the next symbol's value, we subtract it; otherwise we add it.

## Approach

1. Create a map of Roman symbols to their integer values (I=1, V=5, X=10, L=50, C=100, D=500, M=1000).
2. Initialize `result = 0`.
3. Iterate through the string from left to right:
   - If the current symbol's value is less than the next symbol's value, subtract it from result.
   - Otherwise, add it to result.
4. Return result.

## Pseudocode

```
function romanToInt(s):
    map = {'I':1, 'V':5, 'X':10, 'L':50, 'C':100, 'D':500, 'M':1000}
    result = 0

    for i from 0 to len(s) - 1:
        if i < len(s) - 1 and map[s[i]] < map[s[i+1]]:
            result -= map[s[i]]
        else:
            result += map[s[i]]

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the string |
| **Space** | O(1) | Fixed-size map with 7 entries |

## Key Pattern Takeaway

> When parsing a sequence where context (next element) changes the operation, use a lookahead comparison to decide between add/subtract.

## Edge Cases

- Single character string like "I" or "M"
- All subtractive pairs like "MCMXCIV" (1994)
- Longest valid Roman numeral string
