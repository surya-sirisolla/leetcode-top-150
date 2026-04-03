# Edit Distance

| Field | Value |
|-------|-------|
| **LeetCode** | [#72. Edit Distance](https://leetcode.com/problems/edit-distance/) |
| **Difficulty** | Medium |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

To transform one word into another, at each pair of characters we either have a match (no cost, move diagonally) or a mismatch (choose the cheapest among insert, delete, or replace -- each costing 1 operation). A 2D DP table tracks the minimum edits for every prefix combination.

## Approach

1. Create a DP table of size (m+1) x (n+1). dp[i][j] = min operations to convert word1[0..i-1] to word2[0..j-1].
2. Base cases: dp[i][0] = i (delete all), dp[0][j] = j (insert all).
3. For each cell: if word1[i-1] == word2[j-1], dp[i][j] = dp[i-1][j-1] (no operation needed).
4. Otherwise dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) representing delete, insert, and replace respectively.
5. Return dp[m][n].

## Pseudocode

```
function minDistance(word1, word2):
    m = len(word1), n = len(word2)
    dp = 2D array of size (m+1) x (n+1)

    for i from 0 to m:
        dp[i][0] = i
    for j from 0 to n:
        dp[0][j] = j

    for i from 1 to m:
        for j from 1 to n:
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j],      // delete
                                   dp[i][j-1],      // insert
                                   dp[i-1][j-1])    // replace

    return dp[m][n]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n) | Fill every cell of the m x n DP table |
| **Space** | O(m * n) | The 2D DP table (can be optimized to O(n) with a 1D rolling array) |

## Key Pattern Takeaway

> Edit distance is the canonical two-string DP problem -- build a table comparing all prefix pairs with three operations (insert, delete, replace) at each mismatch.

## Edge Cases

- One or both strings are empty (answer is the length of the other)
- Strings are identical (answer is 0)
- Strings share no common characters
- Single character strings
- One string is a substring of the other
