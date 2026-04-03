# H-Index

| Field | Value |
|-------|-------|
| **LeetCode** | [#274. H-Index](https://leetcode.com/problems/h-index/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

The h-index is the largest value `h` such that the researcher has at least `h` papers with `h` or more citations. By sorting citations in descending order, we can walk through and find the first position where the citation count drops below the position index (1-based). Alternatively, a counting sort approach avoids the O(n log n) sort.

## Approach

1. Create a count array of size `n + 1`. For each citation, increment `count[min(citation, n)]` (citations above `n` are capped since h cannot exceed `n`).
2. Walk from the end of the count array, accumulating a running total of papers.
3. When the running total reaches or exceeds the current index, that index is the h-index.

## Pseudocode

```
function hIndex(citations):
    n = len(citations)
    count = array of size n + 1, initialized to 0

    for c in citations:
        count[min(c, n)] += 1

    total = 0
    for i from n down to 0:
        total += count[i]
        if total >= i:
            return i
    return 0
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | One pass to count, one pass to find h |
| **Space** | O(n) | Count array of size n + 1 |

## Key Pattern Takeaway

> Counting sort is ideal when values are bounded by the array size, turning an O(n log n) problem into O(n).

## Edge Cases

- All citations are 0 (h-index is 0)
- All citations are >= n (h-index is n)
- Single paper
