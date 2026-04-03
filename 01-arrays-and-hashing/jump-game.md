# Jump Game

| Field | Value |
|-------|-------|
| **LeetCode** | [#55. Jump Game](https://leetcode.com/problems/jump-game/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

We want to know if we can reach the last index. Track the farthest index reachable so far. As we walk through the array, if our current index exceeds the farthest reachable, we are stuck. Otherwise, update the farthest reachable and keep going.

## Approach

1. Initialize `maxReach = 0`.
2. Iterate `i` from 0 to `n - 1`.
3. If `i > maxReach`, return false (we cannot reach index `i`).
4. Update `maxReach = max(maxReach, i + nums[i])`.
5. If `maxReach >= n - 1`, return true early.
6. Return true after the loop.

## Pseudocode

```
function canJump(nums):
    maxReach = 0
    for i from 0 to len(nums) - 1:
        if i > maxReach:
            return false
        maxReach = max(maxReach, i + nums[i])
    return true
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only one variable tracked |

## Key Pattern Takeaway

> Greedy reachability: maintain the farthest index you can reach and check if you ever get stranded.

## Edge Cases

- Single element array (always true)
- First element is 0 and array length > 1 (false)
- All elements are 1 (always reachable)
