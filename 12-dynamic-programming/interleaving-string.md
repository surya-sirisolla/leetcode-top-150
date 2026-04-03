# Interleaving String

| Field | Value |
|-------|-------|
| **LeetCode** | [#97. Interleaving String](https://leetcode.com/problems/interleaving-string/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

We need to check if s3 can be formed by interleaving s1 and s2 while preserving the relative order of characters in each. Use a 2D DP table where dp[i][j] means the first i characters of s1 and first j characters of s2 can form the first i+j characters of s3.

## Approach

1. If len(s1) + len(s2) != len(s3), return false immediately.
2. Create a 2D DP table of size (len(s1)+1) x (len(s2)+1). Set dp[0][0] = true.
3. Fill the first row: dp[0][j] is true if dp[0][j-1] is true and s2[j-1] == s3[j-1].
4. Fill the first column: dp[i][0] is true if dp[i-1][0] is true and s1[i-1] == s3[i-1].
5. For each dp[i][j], it is true if either (dp[i-1][j] is true and s1[i-1] == s3[i+j-1]) or (dp[i][j-1] is true and s2[j-1] == s3[i+j-1]).
6. Return dp[len(s1)][len(s2)].

## Pseudocode

```
function isInterleave(s1, s2, s3):
    m = len(s1), n = len(s2)
    if m + n != len(s3):
        return false

    dp = 2D boolean array of size (m+1) x (n+1), all false
    dp[0][0] = true

    for i from 0 to m:
        for j from 0 to n:
            if i == 0 and j == 0:
                continue
            fromS1 = (i > 0 and dp[i-1][j] and s1[i-1] == s3[i+j-1])
            fromS2 = (j > 0 and dp[i][j-1] and s2[j-1] == s3[i+j-1])
            dp[i][j] = fromS1 or fromS2

    return dp[m][n]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Fill every cell of the m x n DP table once |
| **Space** | O(m * n) | The 2D DP table (can be optimized to O(n) with a 1D array) |

## Key Pattern Takeaway

> When checking if two sequences can merge into a third while preserving order, use a 2D DP table where each axis represents progress through one of the source sequences.

## Edge Cases

- One or both source strings are empty
- Lengths don't add up (quick false)
- s1 and s2 are identical strings
- s3 is just s1 followed by s2 (no actual interleaving)
- Characters appear in both s1 and s2, creating ambiguous choices
