# Reverse Words in a String

| Field | Value |
|-------|-------|
| **LeetCode** | [#151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) |
| **Difficulty** | Medium |
| **Topic** | Strings & Two Pointers |

## Intuition

We need to reverse the order of words while removing extra spaces. The simplest approach is to split the string by spaces, filter out empty entries, reverse the list, and join with single spaces. For an in-place O(1) space approach, reverse the entire string first, then reverse each individual word.

## Approach

1. Trim leading and trailing spaces from the string.
2. Split the string by whitespace to get individual words (ignoring multiple spaces).
3. Reverse the list of words.
4. Join the words with a single space.

**In-place alternative (O(1) space):**
1. Reverse the entire character array.
2. Reverse each individual word in place.
3. Clean up extra spaces.

## Pseudocode

```
function reverseWords(s):
    // Simple approach
    words = split s by whitespace (filter empties)
    reverse(words)
    return join(words, " ")

// In-place approach (O(1) space)
function reverseWordsInPlace(s):
    chars = toCharArray(s)
    reverse(chars, 0, len(chars) - 1)

    // Reverse each word
    start = 0
    for i from 0 to len(chars):
        if i == len(chars) or chars[i] == ' ':
            reverse(chars, start, i - 1)
            start = i + 1

    // Remove extra spaces and return
    return cleanSpaces(chars)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass to split, reverse, and join |
| **Space** | O(n) | Storing the list of words (O(1) for in-place variant) |

## Key Pattern Takeaway

> "Reverse the whole, then reverse each part" is a classic pattern for reordering segments within a sequence.

## Edge Cases

- Multiple consecutive spaces between words
- Leading and trailing spaces
- Single word input
- String with only spaces
