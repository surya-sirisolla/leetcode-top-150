# Longest Palindromic Substring

| Field | Value |
|-------|-------|
| **LeetCode** | [#5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

A palindrome mirrors around its center. We can expand outward from every possible center (each character and each pair of adjacent characters) to find the longest palindrome. Alternatively, dp[i][j] records whether the substring from i to j is a palindrome.

## Approach

1. Use the expand-around-center technique for simplicity and optimal space.
2. For each index i, try two expansions: one centered on i (odd length) and one centered between i and i+1 (even length).
3. Expand outward while characters match. Track the longest palindrome found.
4. Return the longest substring.

## Pseudocode

```
function longestPalindrome(s):
    start = 0
    maxLen = 1

    function expand(left, right):
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return (left + 1, right - left - 1)  // start index, length

    for i from 0 to len(s) - 1:
        // odd length palindrome
        (l1, len1) = expand(i, i)
        if len1 > maxLen:
            start = l1
            maxLen = len1

        // even length palindrome
        (l2, len2) = expand(i, i + 1)
        if len2 > maxLen:
            start = l2
            maxLen = len2

    return s[start : start + maxLen]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | n centers, each expansion can go up to O(n) |
| **Space** | O(1) | Only tracking start index and max length (expand-around-center approach) |

## Key Pattern Takeaway

> Expand around every possible center to find palindromic substrings -- this avoids the overhead of a 2D DP table while maintaining O(n^2) time.

## Edge Cases

- Single character string (itself is the palindrome)
- Entire string is a palindrome
- No palindrome longer than 1 character (all distinct characters)
- Even-length palindromes like "abba"
- String with all identical characters
