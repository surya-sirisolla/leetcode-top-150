# Valid Palindrome

| Field | Value |
|-------|-------|
| **LeetCode** | [#125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) |
| **Difficulty** | Easy |
| **Topic** | Two Pointers |

## Intuition

A palindrome reads the same forwards and backwards. Instead of creating a cleaned-up copy of the string (wasting space), we can use two pointers starting from opposite ends and move them inward, skipping non-alphanumeric characters and comparing in a case-insensitive manner.

## Approach

1. Place a `left` pointer at index 0 and a `right` pointer at the last index.
2. While `left < right`:
   - If `s[left]` is not alphanumeric, move `left` forward and skip.
   - If `s[right]` is not alphanumeric, move `right` backward and skip.
   - Compare `lowercase(s[left])` with `lowercase(s[right])`.
   - If they differ, return `false`.
   - Otherwise, move both pointers inward.
3. If we finish without a mismatch, return `true`.

## Pseudocode

```
function isPalindrome(s):
    left = 0
    right = len(s) - 1

    while left < right:
        while left < right and not isAlphanumeric(s[left]):
            left++
        while left < right and not isAlphanumeric(s[right]):
            right--

        if lowercase(s[left]) != lowercase(s[right]):
            return false

        left++
        right--

    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each character is visited at most once by the two pointers |
| **Space** | O(1) | Only two pointer variables used, no extra string created |

## Key Pattern Takeaway

> Use two pointers from opposite ends to compare symmetric properties of a sequence without extra space.

## Edge Cases

- Empty string or single character (always a palindrome)
- String with only non-alphanumeric characters like `",.!!"` (palindrome after filtering)
- Mixed case like `"RaceCar"` (must compare case-insensitively)
