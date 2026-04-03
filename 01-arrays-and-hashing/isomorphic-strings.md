# Isomorphic Strings

| Field | Value |
|-------|-------|
| **LeetCode** | [#205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

Two strings are isomorphic if there is a one-to-one mapping between characters of `s` and characters of `t`. Every character in `s` must map to exactly one character in `t`, and no two different characters in `s` can map to the same character in `t`. We need two HashMaps to enforce the mapping in both directions.

## Approach

1. If the lengths of `s` and `t` differ, return `false`.
2. Create two HashMaps: `sToT` (maps characters from s to t) and `tToS` (maps characters from t to s).
3. Iterate through both strings simultaneously.
4. For each pair `(s[i], t[i])`, check if the existing mapping is consistent. If `s[i]` already maps to a different character, or `t[i]` already maps back to a different character, return `false`.
5. Otherwise, record the mapping in both directions.
6. If we finish without conflict, return `true`.

## Pseudocode

```
function isIsomorphic(s, t):
    if len(s) != len(t):
        return false

    sToT = HashMap()
    tToS = HashMap()

    for i from 0 to len(s) - 1:
        charS = s[i]
        charT = t[i]

        if charS in sToT and sToT[charS] != charT:
            return false
        if charT in tToS and tToS[charT] != charS:
            return false

        sToT[charS] = charT
        tToS[charT] = charS

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through both strings |
| **Space** | O(1) | At most 256 ASCII characters stored in the maps |

## Key Pattern Takeaway

> When verifying a one-to-one mapping between two sets, always use two HashMaps to enforce the bijection in both directions.

## Edge Cases

- Single character strings (always isomorphic)
- Same character in `s` mapping to different characters in `t` (e.g., "ab" vs "aa")
- Different characters in `s` mapping to the same character in `t` (e.g., "aa" vs "ab")
