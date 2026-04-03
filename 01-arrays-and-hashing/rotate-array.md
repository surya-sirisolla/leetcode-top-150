# Rotate Array

| Field | Value |
|-------|-------|
| **LeetCode** | [#189. Rotate Array](https://leetcode.com/problems/rotate-array/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

Rotating an array by `k` steps to the right is equivalent to three reversals. First reverse the entire array, then reverse the first `k` elements, and finally reverse the remaining elements. This puts every element in its correct rotated position using O(1) extra space.

## Approach

1. Normalize `k = k % n` to handle cases where `k >= n`.
2. Reverse the entire array.
3. Reverse the first `k` elements.
4. Reverse the elements from index `k` to the end.

## Pseudocode

```
function rotate(nums, k):
    n = len(nums)
    k = k % n

    reverse(nums, 0, n - 1)
    reverse(nums, 0, k - 1)
    reverse(nums, k, n - 1)

function reverse(arr, left, right):
    while left < right:
        swap(arr[left], arr[right])
        left += 1
        right -= 1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each element is reversed at most twice |
| **Space** | O(1) | In-place swaps only |

## Key Pattern Takeaway

> Array rotation by k positions can be achieved with three in-place reversals: whole array, then left part, then right part.

## Edge Cases

- `k == 0` or `k == n`: array stays the same
- `k > n`: normalize with modulo
- Array of length 1
