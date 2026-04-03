# 3Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#15. 3Sum](https://leetcode.com/problems/3sum/) |
| **Difficulty** | Medium |
| **Topic** | Two Pointers |

## Intuition

Sort the array first, then for each element, use the Two Sum II technique (two pointers on the remaining sorted subarray) to find pairs that sum to the negation of the current element. Sorting enables both the two-pointer approach and easy duplicate skipping.

## Approach

1. Sort the array.
2. Iterate index `i` from `0` to `n - 3`:
   - Skip duplicates: if `nums[i] == nums[i - 1]`, continue.
   - Early exit: if `nums[i] > 0`, break (no three positives sum to zero).
   - Set `left = i + 1`, `right = n - 1`.
   - While `left < right`:
     - Compute `sum = nums[i] + nums[left] + nums[right]`.
     - If `sum == 0`, record the triplet, then skip duplicate `left` and `right` values.
     - If `sum < 0`, move `left` right.
     - If `sum > 0`, move `right` left.
3. Return all collected triplets.

## Pseudocode

```
function threeSum(nums):
    sort(nums)
    result = []

    for i from 0 to len(nums) - 2:
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        if nums[i] > 0:
            break

        left = i + 1
        right = len(nums) - 1

        while left < right:
            sum = nums[i] + nums[left] + nums[right]

            if sum == 0:
                result.add([nums[i], nums[left], nums[right]])
                while left < right and nums[left] == nums[left + 1]: left++
                while left < right and nums[right] == nums[right - 1]: right--
                left++
                right--
            else if sum < 0:
                left++
            else:
                right--

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n^2) | Sorting is O(n log n), then for each of n elements we do an O(n) two-pointer scan |
| **Space** | O(1) | Ignoring the output array; sorting is in-place, only pointer variables used |

## Key Pattern Takeaway

> Reduce k-Sum problems by sorting and fixing one element at a time, then applying two pointers for the remaining 2-Sum.

## Edge Cases

- Array has fewer than 3 elements (no valid triplet)
- All elements are zero `[0, 0, 0]` (single valid triplet)
- No valid triplet exists (return empty list)
- Many duplicate values (duplicate-skipping logic is critical)
