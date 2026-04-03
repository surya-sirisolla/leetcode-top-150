# Word Break

| Field | Value |
|-------|-------|
| **LeetCode** | [#139. Word Break](https://leetcode.com/problems/word-break/) |
| **Difficulty** | Medium |
| **Topic** | 1D Dynamic Programming |

## Intuition

We want to know if the string can be completely segmented using words from the dictionary. For each position in the string, check if any dictionary word ends there and if the substring before that word was also breakable. This builds the answer bottom-up.

## Approach

1. Create a boolean DP array of size n+1 where `dp[i]` means the first i characters of the string can be segmented.
2. Set `dp[0] = true` (empty string is always valid).
3. For each position i from 1 to n, check every word in the dictionary.
4. If the word length fits (i >= len(word)) and dp[i - len(word)] is true and the substring ending at i matches the word, set dp[i] = true.
5. Return dp[n].

## Pseudocode

```
function wordBreak(s, wordDict):
    n = len(s)
    dp = array of (n + 1) booleans, all false
    dp[0] = true
    wordSet = set(wordDict)

    for i from 1 to n:
        for word in wordSet:
            wLen = len(word)
            if i >= wLen and dp[i - wLen] and s[i - wLen : i] == word:
                dp[i] = true
                break

    return dp[n]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * m * k) | n positions, m words in dictionary, k is average word length for substring comparison |
| **Space** | O(n) | The DP array of size n+1 |

## Key Pattern Takeaway

> When checking if a sequence can be built from a set of pieces, use DP where each position records whether a valid construction exists up to that point.

## Edge Cases

- String is an exact match for a single dictionary word
- No segmentation is possible (return false)
- Dictionary contains single-character words
- Overlapping words in the dictionary
- Empty string (should return true)
