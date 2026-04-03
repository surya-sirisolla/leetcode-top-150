# Word Search II

| Field | Value |
|-------|-------|
| **LeetCode** | [#212. Word Search II](https://leetcode.com/problems/word-search-ii/) |
| **Difficulty** | Hard |
| **Topic** | Tries |

## Intuition

We need to find all words from a list that can be formed by tracing adjacent cells in a grid. Searching each word independently with DFS would be slow. Instead, build a Trie from all the words and run DFS on the grid while simultaneously walking the Trie. This lets us prune paths early -- if the current prefix doesn't exist in the Trie, we stop exploring.

## Approach

1. Insert all words into a Trie.
2. For each cell in the grid, start a DFS that follows the Trie.
3. At each cell, check if the current character exists as a child in the current Trie node.
4. If a complete word is found (isEnd == true), add it to results and mark it to avoid duplicates.
5. Mark cells as visited during DFS and restore them on backtrack.
6. Optimization: remove Trie leaf nodes after finding a word to prune future searches.

## Pseudocode

```
function findWords(board, words):
    root = buildTrie(words)
    result = []

    for i in range(rows):
        for j in range(cols):
            dfs(board, i, j, root, result)

    return result

function dfs(board, i, j, node, result):
    if out of bounds or board[i][j] == '#':
        return
    char = board[i][j]
    if char not in node.children:
        return

    nextNode = node.children[char]
    if nextNode.word is not null:
        result.append(nextNode.word)
        nextNode.word = null   // avoid duplicates

    board[i][j] = '#'          // mark visited
    dfs(board, i+1, j, nextNode, result)
    dfs(board, i-1, j, nextNode, result)
    dfs(board, i, j+1, nextNode, result)
    dfs(board, i, j-1, nextNode, result)
    board[i][j] = char         // restore

    // prune: remove leaf node if no children left
    if nextNode.children is empty:
        delete node.children[char]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m * n * 4^L) | Each cell can start DFS exploring 4 directions up to word length L |
| **Space** | O(W * L) | Trie stores W words of average length L |

## Key Pattern Takeaway

> Combine Trie prefix pruning with grid DFS backtracking to efficiently search for multiple words simultaneously.

## Edge Cases

- Words that are prefixes of other words
- Same word can be formed from multiple paths (should appear only once)
- Single cell board
- Word longer than total cells in the grid
- No words found
