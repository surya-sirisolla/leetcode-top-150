# Substring with Concatenation of All Words

| Field | Value |
|-------|-------|
| **LeetCode** | [#30. Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) |
| **Difficulty** | Hard |
| **Topic** | Sliding Window |

## Intuition

All words have the same length, so the concatenation is a fixed-size block. We can treat the string as chunks of `wordLen` characters and slide a window of exactly `totalWords` chunks. By running this for each of the `wordLen` possible starting offsets, we cover every alignment. Use a frequency map to check if the current window is a valid permutation of the word list.

## Approach

1. Build a frequency map `wordCount` from the `words` array.
2. Let `wordLen = len(words[0])` and `totalWords = len(words)`.
3. For each starting offset `i` from `0` to `wordLen - 1`:
   - Initialize a sliding window with `left = i`, a `windowCount` map, and `count = 0`.
   - Step `right` through the string in increments of `wordLen`:
     - Extract the word `w = s[right : right + wordLen]`.
     - If `w` is in `wordCount`, add it to `windowCount` and increment `count`.
       - If `windowCount[w]` exceeds `wordCount[w]`, shrink from the left until it doesn't.
     - If `w` is not in `wordCount`, reset the window entirely.
     - If `count == totalWords`, record `left` as a valid starting index.
4. Return all recorded indices.

## Pseudocode

```
function findSubstring(s, words):
    wordCount = frequencyMap(words)
    wordLen = len(words[0])
    totalWords = len(words)
    windowSize = wordLen * totalWords
    result = []

    for i from 0 to wordLen - 1:
        left = i
        windowMap = {}
        count = 0

        for right from i to len(s) - wordLen, step wordLen:
            w = s[right : right + wordLen]

            if w in wordCount:
                windowMap[w]++
                count++

                while windowMap[w] > wordCount[w]:
                    leftWord = s[left : left + wordLen]
                    windowMap[leftWord]--
                    count--
                    left += wordLen

                if count == totalWords:
                    result.add(left)
            else:
                windowMap.clear()
                count = 0
                left = right + wordLen

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * wordLen) | We run `wordLen` passes, each scanning the string in O(n / wordLen) steps, totaling O(n) per pass |
| **Space** | O(m) | Frequency maps store at most m unique words from the input list |

## Key Pattern Takeaway

> When the sliding window involves fixed-size blocks, iterate over all possible starting offsets (0 to blockSize - 1) and slide in block-sized steps.

## Edge Cases

- `s` is shorter than the total concatenation length (no valid index)
- `words` contains duplicate words (frequency map must track counts)
- Single word in `words` (reduces to simple substring search)
- All words are identical
