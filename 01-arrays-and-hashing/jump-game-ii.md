# Jump Game II

| Field | Value |
|-------|-------|
| **LeetCode** | [#45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

We need the minimum number of jumps to reach the last index. Think of it as BFS on the array: each "level" is the range of indices reachable with the current number of jumps. We expand the window to the farthest reachable index and increment jumps each time we exhaust the current level.

## Approach

1. Initialize `jumps = 0`, `currentEnd = 0`, `farthest = 0`.
2. Iterate `i` from 0 to `n - 2` (we do not need to jump from the last index).
3. Update `farthest = max(farthest, i + nums[i])`.
4. When `i == currentEnd`, we must take a jump: increment `jumps` and set `currentEnd = farthest`.
5. Return `jumps`.

## Pseudocode

```
function jump(nums):
    jumps = 0
    currentEnd = 0
    farthest = 0

    for i from 0 to len(nums) - 2:
        farthest = max(farthest, i + nums[i])
        if i == currentEnd:
            jumps += 1
            currentEnd = farthest
    return jumps
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only three variables |

## Key Pattern Takeaway

> BFS-style greedy: treat each jump as expanding to the next "level" of reachable indices, always jumping to the farthest boundary.

## Edge Cases

- Array of length 1 (0 jumps needed)
- First element can reach the end directly (1 jump)
- Every element is 1 (n - 1 jumps)
