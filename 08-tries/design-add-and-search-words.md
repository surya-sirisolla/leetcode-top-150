# Design Add and Search Words Data Structure

| Field | Value |
|-------|-------|
| **LeetCode** | [#211. Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) |
| **Difficulty** | Medium |
| **Topic** | Tries |

## Intuition

This is a Trie with a twist: the search method supports '.' as a wildcard that matches any single character. For normal characters we follow the standard trie path, but when we hit a '.', we must branch out and try all existing children at that level. This naturally calls for recursive/DFS-based search.

## Approach

1. Use a standard Trie structure for `addWord` (same as #208).
2. For `search`, traverse the trie character by character:
   - If the character is a letter, follow that child (return false if it doesn't exist).
   - If the character is '.', recursively search all children at the current node.
3. At the end of the word, check that the current node's isEnd flag is true.

## Pseudocode

```
class WordDictionary:
    root = new TrieNode()

    function addWord(word):
        node = root
        for char in word:
            if char not in node.children:
                node.children[char] = new TrieNode()
            node = node.children[char]
        node.isEnd = true

    function search(word):
        return dfs(word, 0, root)

    function dfs(word, index, node):
        if index == len(word):
            return node.isEnd

        char = word[index]
        if char == '.':
            for child in node.children.values():
                if dfs(word, index + 1, child):
                    return true
            return false
        else:
            if char not in node.children:
                return false
            return dfs(word, index + 1, node.children[char])
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(L) for add, O(26^L) worst case for search | Search with all dots branches into every child at each level |
| **Space** | O(N * L) | Trie stores all inserted words |

## Key Pattern Takeaway

> Extend a Trie with DFS branching to handle wildcard characters that match any single letter.

## Edge Cases

- Search pattern is all dots: "..." matches any 3-letter word
- No words added yet -- search should return false
- Adding duplicate words
- Pattern longer or shorter than any stored word
