# Is Subsequence

| Field | Value |
|-------|-------|
| **LeetCode** | [#392. Is Subsequence](https://leetcode.com/problems/is-subsequence/) |
| **Difficulty** | Easy |
| **Topic** | Two Pointers |

## Intuition

A subsequence maintains relative order but doesn't need to be contiguous. We can walk through both strings simultaneously: advance the pointer on `s` only when we find a matching character in `t`. If we exhaust all characters of `s`, it is a subsequence.

## Approach

1. Place pointer `i` at the start of `s` and pointer `j` at the start of `t`.
2. Iterate `j` through every character of `t`:
   - If `t[j] == s[i]`, move `i` forward (we matched one character of `s`).
   - Always move `j` forward.
3. After the loop, if `i == len(s)`, all characters were matched in order, so return `true`.

## Pseudocode

```
function isSubsequence(s, t):
    i = 0
    j = 0

    while i < len(s) and j < len(t):
        if s[i] == t[j]:
            i++
        j++

    return i == len(s)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | We scan through `t` once, where n = len(t) |
| **Space** | O(1) | Only two pointer variables |

## Key Pattern Takeaway

> Use two pointers moving at different speeds through two sequences to check order-preserving membership.

## Edge Cases

- `s` is empty (always a subsequence of anything)
- `s` is longer than `t` (cannot be a subsequence)
- `s` and `t` are identical (trivially a subsequence)
- Characters of `s` exist in `t` but not in the right order
