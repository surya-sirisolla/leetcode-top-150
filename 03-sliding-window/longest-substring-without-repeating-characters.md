# Longest Substring Without Repeating Characters

| Field | Value |
|-------|-------|
| **LeetCode** | [#3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| **Difficulty** | Medium |
| **Topic** | Sliding Window |

## Intuition

Maintain a sliding window where every character inside is unique. Use a hash set (or hash map storing the last index) to track characters currently in the window. When a duplicate is found, shrink the window from the left until the duplicate is removed.

## Approach

1. Initialize `left = 0`, `maxLen = 0`, and an empty hash map `charIndex` (character -> last seen index).
2. Iterate `right` from `0` to `n - 1`:
   - If `s[right]` is in `charIndex` and its index `>= left`, jump `left` to `charIndex[s[right]] + 1`.
   - Update `charIndex[s[right]] = right`.
   - Update `maxLen = max(maxLen, right - left + 1)`.
3. Return `maxLen`.

## Pseudocode

```
function lengthOfLongestSubstring(s):
    charIndex = {}
    left = 0
    maxLen = 0

    for right from 0 to len(s) - 1:
        if s[right] in charIndex and charIndex[s[right]] >= left:
            left = charIndex[s[right]] + 1

        charIndex[s[right]] = right
        maxLen = max(maxLen, right - left + 1)

    return maxLen
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the string; hash map lookups are O(1) |
| **Space** | O(min(n, m)) | Hash map stores at most m unique characters (m = charset size, e.g., 128 for ASCII) |

## Key Pattern Takeaway

> Use a sliding window with a hash map to maintain a constraint (uniqueness) and jump the left pointer directly to avoid redundant shrinking.

## Edge Cases

- Empty string (return 0)
- All characters are the same like `"aaaa"` (answer is 1)
- All characters are unique (answer is the full length)
- String with spaces and special characters (they count as characters)
