# Longest Common Prefix

| Field | Value |
|-------|-------|
| **LeetCode** | [#14. Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) |
| **Difficulty** | Easy |
| **Topic** | Strings |

## Intuition

The longest common prefix among all strings can't be longer than the shortest string. We can pick the first string as a reference and compare each of its characters against the same position in all other strings. The moment there's a mismatch or we exceed a string's length, we've found the prefix boundary.

## Approach

1. If the array is empty, return "".
2. Use the first string as the reference prefix.
3. For each character index `i` in the first string:
   - Compare `strs[0][i]` with `strs[j][i]` for all other strings.
   - If any string is too short or has a different character, return the prefix up to index i.
4. If the loop completes, the entire first string is the common prefix.

## Pseudocode

```
function longestCommonPrefix(strs):
    if strs is empty:
        return ""

    for i from 0 to len(strs[0]) - 1:
        char = strs[0][i]
        for j from 1 to len(strs) - 1:
            if i >= len(strs[j]) or strs[j][i] != char:
                return strs[0][0..i]  // substring up to but not including i

    return strs[0]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(S) | S = sum of all characters across all strings (worst case) |
| **Space** | O(1) | No extra space beyond the result |

## Key Pattern Takeaway

> Vertical scanning (comparing the same index across all strings) is a clean, early-exit approach for prefix problems.

## Edge Cases

- Array with a single string (return that string)
- Empty string in the array (prefix is "")
- All strings are identical
- No common prefix at all (return "")
