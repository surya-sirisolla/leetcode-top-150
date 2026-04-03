# Two Sum II - Input Array Is Sorted

| Field | Value |
|-------|-------|
| **LeetCode** | [#167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| **Difficulty** | Medium |
| **Topic** | Two Pointers |

## Intuition

Since the array is sorted, we can exploit ordering: place one pointer at the smallest element and one at the largest. If their sum is too big, shrink it by moving the right pointer left. If too small, grow it by moving the left pointer right. This guarantees we find the pair in one pass.

## Approach

1. Set `left = 0` and `right = len(numbers) - 1`.
2. While `left < right`:
   - Compute `sum = numbers[left] + numbers[right]`.
   - If `sum == target`, return `[left + 1, right + 1]` (1-indexed).
   - If `sum < target`, increment `left` to increase the sum.
   - If `sum > target`, decrement `right` to decrease the sum.
3. A solution is guaranteed, so the loop always finds it.

## Pseudocode

```
function twoSum(numbers, target):
    left = 0
    right = len(numbers) - 1

    while left < right:
        sum = numbers[left] + numbers[right]

        if sum == target:
            return [left + 1, right + 1]
        else if sum < target:
            left++
        else:
            right--
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each pointer moves at most n steps total |
| **Space** | O(1) | Only two pointer variables, no hash map needed |

## Key Pattern Takeaway

> On a sorted array, two pointers from opposite ends let you search for a target sum in O(n) time without extra space.

## Edge Cases

- Array has exactly two elements (single comparison)
- Target requires using the first and last elements
- Duplicate values in the array (pointers still work correctly)
- Negative numbers mixed with positive numbers
