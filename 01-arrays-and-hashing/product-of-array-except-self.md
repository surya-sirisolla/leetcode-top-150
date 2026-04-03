# Product of Array Except Self

| Field | Value |
|-------|-------|
| **LeetCode** | [#238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

For each index, the answer is the product of everything to its left times the product of everything to its right. We can compute prefix products in one pass (left to right) and suffix products in a second pass (right to left), combining them into the result array without using division.

## Approach

1. Create an output array of size `n`.
2. First pass (left to right): build a running prefix product and store it in `output[i]`.
3. Second pass (right to left): maintain a running suffix product, multiply it into `output[i]`, and update the suffix.
4. Return the output array.

## Pseudocode

```
function productExceptSelf(nums):
    n = len(nums)
    output = array of size n

    prefix = 1
    for i from 0 to n - 1:
        output[i] = prefix
        prefix *= nums[i]

    suffix = 1
    for i from n - 1 down to 0:
        output[i] *= suffix
        suffix *= nums[i]

    return output
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Two passes through the array |
| **Space** | O(1) | Output array does not count as extra space per the problem |

## Key Pattern Takeaway

> Prefix and suffix product arrays let you compute "product except self" without division in two linear passes.

## Edge Cases

- Array contains a zero (all other products become zero except at that index)
- Array contains two or more zeros (all products are zero)
- Array of length 2
