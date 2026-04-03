# Two Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#1. Two Sum](https://leetcode.com/problems/two-sum/) |
| **Difficulty** | Easy |
| **Topic** | Arrays & Hashing |

## Intuition

Instead of checking every pair (brute force), we can use a hash map to remember numbers we've already seen. For each number, we ask: "Have I already seen the number that would complete the target sum?" If yes, we're done.

## Approach

1. Create an empty hash map `{value: index}`
2. Iterate through the array
3. For each element, compute `complement = target - nums[i]`
4. If `complement` exists in the map, return `[map[complement], i]`
5. Otherwise, store `nums[i]: i` in the map

## Pseudocode

```
function twoSum(nums, target):
    map = {}
    for i from 0 to len(nums) - 1:
        complement = target - nums[i]
        if complement in map:
            return [map[complement], i]
        map[nums[i]] = i
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(n) | Hash map stores up to n elements |

## Key Pattern Takeaway

> When looking for pairs that satisfy a condition, use a hash map to turn an O(n^2) nested loop into an O(n) single pass by storing "what you've already seen."

## Edge Cases

- Duplicate values in array (same value, different indices)
- Negative numbers
- Exactly two elements in the array
