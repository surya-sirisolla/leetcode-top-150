# Remove Duplicates from Sorted Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) |
| **Difficulty** | Easy |
| **Topic** | Arrays & Hashing |

## Intuition

Because the array is sorted, all duplicates are adjacent. We keep a slow pointer at the position where the next unique element should be written. Whenever the fast pointer finds a value different from the one at the slow pointer, we advance the slow pointer and write the new value there.

## Approach

1. If the array is empty, return 0.
2. Initialize `k = 1` (the first element is always unique).
3. Iterate `i` from 1 to the end.
4. If `nums[i] != nums[k - 1]`, set `nums[k] = nums[i]` and increment `k`.
5. Return `k`.

## Pseudocode

```
function removeDuplicates(nums):
    if len(nums) == 0:
        return 0
    k = 1
    for i from 1 to len(nums) - 1:
        if nums[i] != nums[k - 1]:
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

> In a sorted array, duplicates are always adjacent, so a single read/write pointer pass can deduplicate in-place.

## Edge Cases

- Array with one element
- Array with all identical elements
- Array already fully unique
