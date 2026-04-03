# Remove Duplicates from Sorted Array II

| Field | Value |
|-------|-------|
| **LeetCode** | [#80. Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

This is the same idea as Remove Duplicates I, but each element may appear at most twice. Instead of comparing with the previous element, compare with the element two positions back in the write zone. If it differs, we are safe to write because we have seen this value fewer than two times so far.

## Approach

1. If the array has 2 or fewer elements, return its length.
2. Initialize `k = 2` (first two elements are always valid).
3. Iterate `i` from 2 onwards.
4. If `nums[i] != nums[k - 2]`, set `nums[k] = nums[i]` and increment `k`.
5. Return `k`.

## Pseudocode

```
function removeDuplicates(nums):
    if len(nums) <= 2:
        return len(nums)
    k = 2
    for i from 2 to len(nums) - 1:
        if nums[i] != nums[k - 2]:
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

> To allow at most K duplicates in a sorted array, compare the current element with `nums[write_pointer - K]`.

## Edge Cases

- Array with fewer than 3 elements
- All elements are the same (result length is 2)
- No duplicates at all
