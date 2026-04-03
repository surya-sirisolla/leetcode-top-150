# Majority Element

| Field | Value |
|-------|-------|
| **LeetCode** | [#169. Majority Element](https://leetcode.com/problems/majority-element/) |
| **Difficulty** | Easy |
| **Topic** | Arrays & Hashing |

## Intuition

The majority element appears more than n/2 times, which means it occurs more often than all other elements combined. Boyer-Moore Voting works by keeping a candidate and a count. When count drops to zero, we pick a new candidate. The true majority element will always survive because it can never be fully cancelled out.

## Approach

1. Initialize `candidate = nums[0]` and `count = 0`.
2. For each element in the array:
   - If `count == 0`, set `candidate = current element`.
   - If current element equals `candidate`, increment `count`; otherwise decrement it.
3. Return `candidate`.

## Pseudocode

```
function majorityElement(nums):
    candidate = nums[0]
    count = 0
    for num in nums:
        if count == 0:
            candidate = num
        if num == candidate:
            count += 1
        else:
            count -= 1
    return candidate
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only two variables used |

## Key Pattern Takeaway

> Boyer-Moore Voting finds a majority element in O(n) time and O(1) space by cancelling out different elements against each other.

## Edge Cases

- Array of length 1
- All elements are the same
- Majority element appears exactly n/2 + 1 times
