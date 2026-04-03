# Minimum Size Subarray Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| **Difficulty** | Medium |
| **Topic** | Sliding Window |

## Intuition

We need the shortest contiguous subarray whose sum is at least `target`. Use a sliding window: expand the right end to grow the sum, and once the sum meets or exceeds the target, shrink from the left to find the minimum length, recording the best answer along the way.

## Approach

1. Initialize `left = 0`, `currentSum = 0`, `minLen = infinity`.
2. Iterate `right` from `0` to `n - 1`:
   - Add `nums[right]` to `currentSum`.
   - While `currentSum >= target`:
     - Update `minLen = min(minLen, right - left + 1)`.
     - Subtract `nums[left]` from `currentSum` and increment `left`.
3. Return `minLen` if it was updated, otherwise return `0`.

## Pseudocode

```
function minSubArrayLen(target, nums):
    left = 0
    currentSum = 0
    minLen = infinity

    for right from 0 to len(nums) - 1:
        currentSum += nums[right]

        while currentSum >= target:
            minLen = min(minLen, right - left + 1)
            currentSum -= nums[left]
            left++

    return minLen if minLen != infinity else 0
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each element is added and removed from the window at most once |
| **Space** | O(1) | Only a few tracking variables |

## Key Pattern Takeaway

> Use a variable-width sliding window that expands to satisfy a condition and contracts to optimize the answer.

## Edge Cases

- No subarray sums to `target` (return 0)
- A single element equals or exceeds `target` (return 1)
- Entire array is needed to reach `target`
- All elements are equal
