# Minimum Window Substring

| Field | Value |
|-------|-------|
| **LeetCode** | [#76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) |
| **Difficulty** | Hard |
| **Topic** | Sliding Window |

## Intuition

Expand the window to the right until it contains all characters of `t` (with correct frequencies). Once valid, shrink from the left to find the smallest such window. Track how many distinct character requirements are fully satisfied to avoid rescanning the frequency map each time.

## Approach

1. Build a frequency map `need` from string `t`. Let `required = len(need)` (distinct chars needed).
2. Initialize `left = 0`, `formed = 0`, a `windowCounts` map, and variables to track the best window.
3. Expand `right` from `0` to `len(s) - 1`:
   - Add `s[right]` to `windowCounts`.
   - If `windowCounts[s[right]] == need[s[right]]`, increment `formed`.
   - While `formed == required` (window is valid):
     - Update the best window if current window is smaller.
     - Remove `s[left]` from `windowCounts`. If its count drops below `need[s[left]]`, decrement `formed`.
     - Increment `left`.
4. Return the best window substring, or `""` if none found.

## Pseudocode

```
function minWindow(s, t):
    need = frequencyMap(t)
    required = len(need)
    windowCounts = {}
    formed = 0
    left = 0
    bestLen = infinity
    bestStart = 0

    for right from 0 to len(s) - 1:
        ch = s[right]
        windowCounts[ch]++

        if ch in need and windowCounts[ch] == need[ch]:
            formed++

        while formed == required:
            windowSize = right - left + 1
            if windowSize < bestLen:
                bestLen = windowSize
                bestStart = left

            leftCh = s[left]
            windowCounts[leftCh]--
            if leftCh in need and windowCounts[leftCh] < need[leftCh]:
                formed--
            left++

    return s[bestStart : bestStart + bestLen] if bestLen != infinity else ""
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n + m) | Each character in `s` is visited at most twice (once by right, once by left); building the map for `t` is O(m) |
| **Space** | O(m) | Two hash maps with at most the number of distinct characters in `t` |

## Key Pattern Takeaway

> Track the number of fully satisfied constraints with a counter (`formed`) to avoid revalidating the entire frequency map on every step.

## Edge Cases

- `t` is longer than `s` (impossible, return `""`)
- `t` has duplicate characters like `"AAB"` (frequency matters, not just presence)
- `s` equals `t` exactly (the whole string is the answer)
- Multiple minimum windows of the same length (return any one)
