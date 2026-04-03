# Valid Anagram

| Field | Value |
|-------|-------|
| **LeetCode** | [#242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

An anagram is a word formed by rearranging the letters of another word, using every letter exactly once. So two strings are anagrams if and only if they have the exact same character frequencies. Count the characters in both strings and compare.

## Approach

1. If the lengths differ, return `false` immediately.
2. Create a frequency HashMap by counting characters in `s`.
3. Iterate through `t`, decrementing counts for each character.
4. If any count goes below zero, `t` has a character that `s` doesn't have enough of -- return `false`.
5. If we finish without issues, return `true` (lengths are equal, so no extra characters remain).

## Pseudocode

```
function isAnagram(s, t):
    if len(s) != len(t):
        return false

    count = HashMap()

    for char in s:
        count[char] = count.getOrDefault(char, 0) + 1

    for char in t:
        count[char] = count.getOrDefault(char, 0) - 1
        if count[char] < 0:
            return false

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Two linear passes through the strings |
| **Space** | O(1) | At most 26 lowercase English letters in the HashMap |

## Key Pattern Takeaway

> Frequency counting with a single HashMap (increment for one input, decrement for the other) is the canonical way to check if two collections are permutations of each other.

## Edge Cases

- Empty strings (both empty means `true`)
- Strings of different lengths (immediate `false`)
- Strings with all identical characters (e.g., "aaa" vs "aaa")
- Follow-up: if inputs can contain Unicode, a HashMap is essential over a fixed array
