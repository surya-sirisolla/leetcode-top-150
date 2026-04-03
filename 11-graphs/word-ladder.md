# Word Ladder

| Field | Value |
|-------|-------|
| **LeetCode** | [#127. Word Ladder](https://leetcode.com/problems/word-ladder/) |
| **Difficulty** | Hard |
| **Topic** | Graphs |

## Intuition

Each word is a node, and two words are connected if they differ by exactly one letter. We need the shortest transformation sequence from beginWord to endWord, using only words from the wordList. BFS gives us the shortest path. To efficiently find neighbors, we use a wildcard pattern (e.g., "h*t" matches "hot", "hit", "hat").

## Approach

1. Build a mapping of wildcard patterns to words (e.g., "*ot" -> ["hot", "dot", "lot"]).
2. BFS from beginWord, level by level.
3. For each word, generate all its wildcard patterns, look up matching words, and add unvisited ones to the queue.
4. Return the level (sequence length) when endWord is found. Return 0 if not reachable.

## Pseudocode

```
function ladderLength(beginWord, endWord, wordList):
    if endWord not in wordList: return 0

    // build pattern -> words mapping
    patternMap = defaultdict(list)
    wordList.add(beginWord)
    for word in wordList:
        for i in 0..len(word)-1:
            pattern = word[:i] + '*' + word[i+1:]
            patternMap[pattern].append(word)

    queue = [beginWord]
    visited = {beginWord}
    level = 1

    while queue not empty:
        for each word in current level:
            for i in 0..len(word)-1:
                pattern = word[:i] + '*' + word[i+1:]
                for neighbor in patternMap[pattern]:
                    if neighbor == endWord: return level + 1
                    if neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)
        level += 1

    return 0
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(M^2 * N) | M = word length, N = number of words; generating patterns for each word |
| **Space** | O(M^2 * N) | Pattern map stores all wildcard entries |

## Key Pattern Takeaway

> Use wildcard pattern mapping to efficiently find single-character-different neighbors, then BFS for shortest transformation path.

## Edge Cases

- endWord not in wordList -- return 0
- beginWord equals endWord
- No valid transformation path exists
- All words are the same length (guaranteed by problem, but good to note)
- Very large wordList -- pattern map avoids O(N^2) neighbor comparison
