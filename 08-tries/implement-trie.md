# Implement Trie

| Field | Value |
|-------|-------|
| **LeetCode** | [#208. Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/) |
| **Difficulty** | Medium |
| **Topic** | Tries |

## Intuition

A Trie (prefix tree) stores strings character by character in a tree structure. Each node has up to 26 children (for lowercase English letters). Shared prefixes share the same path in the tree. A boolean flag at each node marks whether a complete word ends there. This gives us O(L) insert, search, and prefix operations where L is the word length.

## Approach

1. Create a TrieNode class with a children dictionary (or array of 26) and an isEnd boolean.
2. **Insert**: Walk through each character, creating child nodes as needed. Mark the last node as isEnd = true.
3. **Search**: Walk through each character following children. Return true only if we reach the end and isEnd is true.
4. **StartsWith**: Same as search, but return true as soon as we've consumed all prefix characters (isEnd doesn't matter).

## Pseudocode

```
class TrieNode:
    children = {}     // char -> TrieNode
    isEnd = false

class Trie:
    root = new TrieNode()

    function insert(word):
        node = root
        for char in word:
            if char not in node.children:
                node.children[char] = new TrieNode()
            node = node.children[char]
        node.isEnd = true

    function search(word):
        node = root
        for char in word:
            if char not in node.children:
                return false
            node = node.children[char]
        return node.isEnd

    function startsWith(prefix):
        node = root
        for char in prefix:
            if char not in node.children:
                return false
            node = node.children[char]
        return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(L) | L = length of word/prefix; each operation traverses at most L nodes |
| **Space** | O(N * L) | N words of average length L stored in the trie |

## Key Pattern Takeaway

> A Trie enables O(L) prefix-based operations by sharing common prefixes among stored strings.

## Edge Cases

- Searching for a word that is a prefix of another word but wasn't inserted
- Inserting the same word twice (idempotent)
- Empty string insert/search
- Single character words
