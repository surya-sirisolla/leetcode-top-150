# House Robber

| Field | Value |
|-------|-------|
| **LeetCode** | [#198. House Robber](https://leetcode.com/problems/house-robber/) |
| **Difficulty** | Medium |
| **Topic** | 1D Dynamic Programming |

## Intuition

At each house, you have two choices: rob it (and add its value to the best total from two houses back) or skip it (and keep the best total from the previous house). The answer is the maximum of these two options at each step.

## Approach

1. If there is only one house, return its value.
2. Initialize two variables: `prev2` for the max loot up to two houses back, and `prev1` for the max loot up to the previous house.
3. For each house, compute `curr = max(prev1, prev2 + nums[i])`.
4. Slide the window forward: `prev2 = prev1`, `prev1 = curr`.
5. Return `prev1` after processing all houses.

## Pseudocode

```
function rob(nums):
    if len(nums) == 1:
        return nums[0]

    prev2 = 0
    prev1 = 0

    for num in nums:
        curr = max(prev1, prev2 + num)
        prev2 = prev1
        prev1 = curr

    return prev1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only two variables track the rolling state |

## Key Pattern Takeaway

> The "rob or skip" pattern (take current + best from two back vs. best from one back) is a classic DP decision that applies to many non-adjacent selection problems.

## Edge Cases

- Only one house (rob it)
- Two houses (rob the one with more money)
- All houses have the same value
- Array contains zeros (some houses have nothing)
