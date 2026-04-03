# Length of Last Word

| Field | Value |
|-------|-------|
| **LeetCode** | [#58. Length of Last Word](https://leetcode.com/problems/length-of-last-word/) |
| **Difficulty** | Easy |
| **Topic** | Strings |

## Intuition

We need the length of the last word in a string that may have trailing spaces. The simplest approach is to start from the end, skip any trailing spaces, then count characters until we hit another space or the beginning of the string.

## Approach

1. Start a pointer at the end of the string.
2. Skip all trailing spaces by moving the pointer left.
3. From this position, count characters moving left until a space is found or the string starts.
4. Return the count.

## Pseudocode

```
function lengthOfLastWord(s):
    i = len(s) - 1
    length = 0

    // Skip trailing spaces
    while i >= 0 and s[i] == ' ':
        i--

    // Count characters of the last word
    while i >= 0 and s[i] != ' ':
        length++
        i--

    return length
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Worst case we scan the entire string |
| **Space** | O(1) | Only a counter and index variable |

## Key Pattern Takeaway

> Scanning from the end of a string is often simpler when you need info about the last element/word.

## Edge Cases

- String with trailing spaces like "Hello World   "
- Single word with no spaces
- String with only one character
- Multiple spaces between words
