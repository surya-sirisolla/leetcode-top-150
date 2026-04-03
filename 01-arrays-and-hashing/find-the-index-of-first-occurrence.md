# Find the Index of the First Occurrence in a String

| Field | Value |
|-------|-------|
| **LeetCode** | [#28. Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) |
| **Difficulty** | Easy |
| **Topic** | Strings & String Matching |

## Intuition

We need to find where `needle` first appears in `haystack`. The brute-force approach checks every possible starting position in `haystack` and compares the substring. For interviews, this is usually sufficient, but KMP algorithm provides optimal performance for repeated pattern matching.

## Approach

1. If `needle` is empty, return 0.
2. For each index `i` from 0 to `len(haystack) - len(needle)`:
   - Compare the substring `haystack[i..i+len(needle)]` with `needle`.
   - If they match, return `i`.
3. If no match is found, return -1.

## Pseudocode

```
function strStr(haystack, needle):
    if needle is empty:
        return 0

    m = len(needle)
    n = len(haystack)

    for i from 0 to n - m:
        match = true
        for j from 0 to m - 1:
            if haystack[i + j] != needle[j]:
                match = false
                break
        if match:
            return i

    return -1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * m) | For each of n positions, compare up to m characters |
| **Space** | O(1) | No extra space needed |

## Key Pattern Takeaway

> Sliding window substring matching with early termination is the standard brute-force for pattern search; know KMP (O(n+m)) as a follow-up.

## Edge Cases

- `needle` is longer than `haystack` (return -1)
- `needle` equals `haystack` exactly
- `needle` appears at the very end of `haystack`
- Multiple occurrences (return the first one)
- Empty needle (return 0)
