# Candy

| Field | Value |
|-------|-------|
| **LeetCode** | [#135. Candy](https://leetcode.com/problems/candy/) |
| **Difficulty** | Hard |
| **Topic** | Arrays & Greedy |

## Intuition

Each child must get at least one candy, and a child with a higher rating than their neighbor must get more candies than that neighbor. The trick is that you can't satisfy both left and right neighbors in a single pass. So we do two passes: one left-to-right (handling the left neighbor condition) and one right-to-left (handling the right neighbor condition), then take the max at each position.

## Approach

1. Initialize an array `candies` of size `n` filled with 1 (every child gets at least one candy).
2. **Left-to-right pass**: For each child from index 1 to n-1, if `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
3. **Right-to-left pass**: For each child from index n-2 down to 0, if `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`.
4. Return the sum of the `candies` array.

## Pseudocode

```
function candy(ratings):
    n = len(ratings)
    candies = [1] * n

    // Left to right: satisfy left neighbor
    for i from 1 to n-1:
        if ratings[i] > ratings[i-1]:
            candies[i] = candies[i-1] + 1

    // Right to left: satisfy right neighbor
    for i from n-2 down to 0:
        if ratings[i] > ratings[i+1]:
            candies[i] = max(candies[i], candies[i+1] + 1)

    return sum(candies)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Two linear passes through the array |
| **Space** | O(n) | Extra array to store candy counts |

## Key Pattern Takeaway

> When a constraint depends on both left and right neighbors, use two passes (left-to-right and right-to-left) and merge results with max.

## Edge Cases

- All children have the same rating (every child gets exactly 1 candy)
- Strictly increasing or strictly decreasing ratings
- Single child (answer is 1)
- V-shaped or mountain-shaped rating sequences
