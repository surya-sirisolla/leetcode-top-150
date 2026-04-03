# Remove Element

| Field | Value |
|-------|-------|
| **LeetCode** | [#27. Remove Element](https://leetcode.com/problems/remove-element/) |
| **Difficulty** | Easy |
| **Topic** | Arrays & Hashing |

## Intuition

We need to remove all occurrences of a value in-place and return the new length. Use a slow pointer to track where the next non-target value should go, and a fast pointer to scan through the array. Every time the fast pointer finds a value that is not the target, copy it to the slow pointer's position.

## Approach

1. Initialize a write pointer `k = 0`.
2. Iterate through the array with index `i`.
3. If `nums[i] != val`, set `nums[k] = nums[i]` and increment `k`.
4. Return `k` as the new length.

## Pseudocode

```
function removeElement(nums, val):
    k = 0
    for i from 0 to len(nums) - 1:
        if nums[i] != val:
            nums[k] = nums[i]
            k += 1
    return k
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | In-place modification |

## Key Pattern Takeaway

> The two-pointer "read/write" pattern lets you filter elements in-place by only writing the ones you want to keep.

## Edge Cases

- Array is empty
- All elements equal `val` (return 0)
- No elements equal `val` (return original length)
