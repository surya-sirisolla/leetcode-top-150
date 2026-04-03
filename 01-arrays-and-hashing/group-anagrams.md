# Group Anagrams

| Field | Value |
|-------|-------|
| **LeetCode** | [#49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) |
| **Difficulty** | Medium |
| **Topic** | HashMap |

## Intuition

All anagrams, when sorted, produce the same string. For example, "eat", "tea", and "ate" all become "aet" when sorted. We can use this sorted string as a key in a HashMap, and group all words that share the same key together.

Alternatively, instead of sorting, we can use a character frequency count as the key, which is faster.

## Approach

1. Create a HashMap where the key is the sorted version of a word (or its character frequency tuple), and the value is a list of words sharing that key.
2. Iterate through every word in the input array.
3. Sort the word (or compute its frequency) to generate the key.
4. Append the word to the list at that key in the HashMap.
5. Return all the values (lists) from the HashMap.

## Pseudocode

```
function groupAnagrams(strs):
    groups = HashMap()  // key: sorted string, value: list of strings

    for word in strs:
        key = sort(word)
        if key not in groups:
            groups[key] = []
        groups[key].append(word)

    return groups.values()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * k log k) | n words, each of length k sorted in k log k. O(n * k) with frequency-count approach |
| **Space** | O(n * k) | Storing all n words of average length k in the HashMap |

## Key Pattern Takeaway

> When you need to group items by equivalence (like anagrams), create a canonical form (sorted string or frequency tuple) and use it as a HashMap key.

## Edge Cases

- Array with a single word (one group containing that word)
- Empty string `""` in the array (its sorted form is still `""`)
- All words are anagrams of each other (one big group)
- No two words are anagrams (each word is its own group)
