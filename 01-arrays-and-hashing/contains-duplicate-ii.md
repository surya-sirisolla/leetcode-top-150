# Contains Duplicate II

| Field | Value |
|-------|-------|
| **LeetCode** | [#219. Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) |
| **Difficulty** | Easy |
| **Topic** | HashMap |

## Intuition

We need to find if there are two distinct indices `i` and `j` such that `nums[i] == nums[j]` and `abs(i - j) <= k`. Instead of brute-forcing all pairs, we can use a HashMap to remember the last index where each value appeared. If the current index minus the stored index is at most `k`, we found our answer.

Alternatively, we can use a sliding window HashSet of size `k` to check for duplicates within the window.

## Approach

1. Create a HashMap mapping each value to its most recent index.
2. Iterate through the array with index `i`.
3. If `nums[i]` is already in the map and `i - map[nums[i]] <= k`, return `true`.
4. Update the map with `nums[i] -> i`.
5. If we finish without finding a pair, return `false`.

## Pseudocode

```
function containsNearbyDuplicate(nums, k):
    lastIndex = HashMap()  // value -> most recent index

    for i from 0 to len(nums) - 1:
        if nums[i] in lastIndex and i - lastIndex[nums[i]] <= k:
            return true
        lastIndex[nums[i]] = i

    return false
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(n) | HashMap stores up to n entries (O(min(n, k)) with sliding window approach) |

## Key Pattern Takeaway

> Store the most recent index of each element in a HashMap to efficiently check distance-based duplicate conditions.

## Edge Cases

- k = 0 (only same-index duplicates count, which is impossible for distinct indices)
- Array has all unique elements (always `false`)
- Duplicate exists but distance exceeds k
- Multiple duplicates of the same value -- only the most recent index matters
