# Word Pattern

| Field | Value |
|-------|-------|
| **LeetCode** | [#290. Word Pattern](https://leetcode.com/problems/word-pattern/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

This is essentially the same problem as Isomorphic Strings, but instead of mapping character-to-character, we map a character in the pattern to a word in the string. We need a bijection: each pattern letter maps to exactly one word, and each word maps to exactly one pattern letter.

## Approach

1. Split the string `s` into an array of words.
2. If the number of words does not equal the length of the pattern, return `false`.
3. Create two HashMaps: `charToWord` and `wordToChar`.
4. Iterate through the pattern and words simultaneously.
5. If any existing mapping is inconsistent, return `false`.
6. Otherwise, record the mapping and continue.
7. Return `true` if all mappings are consistent.

## Pseudocode

```
function wordPattern(pattern, s):
    words = s.split(" ")

    if len(pattern) != len(words):
        return false

    charToWord = HashMap()
    wordToChar = HashMap()

    for i from 0 to len(pattern) - 1:
        c = pattern[i]
        w = words[i]

        if c in charToWord and charToWord[c] != w:
            return false
        if w in wordToChar and wordToChar[w] != c:
            return false

        charToWord[c] = w
        wordToChar[w] = c

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the pattern and words |
| **Space** | O(n) | Two HashMaps storing up to n mappings |

## Key Pattern Takeaway

> Bijection problems (one-to-one and onto) always require two maps -- one for each direction of the mapping.

## Edge Cases

- Pattern length differs from word count (immediate `false`)
- Same word mapped to two different pattern characters
- Pattern has one character, string has one word (trivially `true`)
- All words are the same but pattern characters differ
