# Ransom Note

| Field | Value |
|-------|-------|
| **LeetCode** | [#383. Ransom Note](https://leetcode.com/problems/ransom-note/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

We need to check if we can build the ransom note using only the letters available in the magazine. This is essentially asking: does the magazine have enough of each character to cover every character in the ransom note? A frequency count (HashMap) makes this a simple comparison.

## Approach

1. Count the frequency of every character in the magazine and store it in a HashMap.
2. Iterate through each character in the ransom note.
3. For each character, check if the magazine has it available (count > 0). If yes, decrement the count. If no, return `false`.
4. If we finish the loop without issues, return `true`.

## Pseudocode

```
function canConstruct(ransomNote, magazine):
    charCount = HashMap()

    for char in magazine:
        charCount[char] = charCount.getOrDefault(char, 0) + 1

    for char in ransomNote:
        if charCount[char] <= 0 or char not in charCount:
            return false
        charCount[char] -= 1

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m + n) | We iterate through magazine (m) and ransomNote (n) once each |
| **Space** | O(1) | At most 26 lowercase English letters in the HashMap |

## Key Pattern Takeaway

> Use a frequency HashMap to compare whether one collection of items is a subset of another.

## Edge Cases

- Ransom note is empty (always return `true`)
- Magazine is shorter than the ransom note (must return `false`)
- Characters appear multiple times -- frequency matters, not just presence
