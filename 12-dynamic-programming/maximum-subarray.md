# Maximum Subarray

| Field | Value |
|-------|-------|
| **LeetCode** | [#53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) |
| **Difficulty** | Medium |
| **Topic** | Kadane's Algorithm |

## Intuition

At each position, we have a simple choice: either extend the current subarray by including this element, or start a brand new subarray beginning at this element. We extend if the running sum plus the current element is better than starting fresh. This greedy local decision, tracked across the entire array, gives us the global maximum subarray sum. This is Kadane's algorithm.

## Approach

1. Initialize `currentSum` and `maxSum` both to the first element.
2. Iterate through the array starting from index 1.
3. At each element, set `currentSum = max(nums[i], currentSum + nums[i])`.
4. Update `maxSum = max(maxSum, currentSum)`.
5. Return `maxSum` after the loop.

## Pseudocode

```
function maxSubArray(nums):
    currentSum = nums[0]
    maxSum = nums[0]

    for i from 1 to nums.length - 1:
        currentSum = max(nums[i], currentSum + nums[i])
        maxSum = max(maxSum, currentSum)

    return maxSum
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only two variables tracked |

## Key Pattern Takeaway

> Kadane's algorithm decides at each step whether to extend or restart the subarray, turning a brute-force O(n^2) problem into a single-pass O(n) solution.

## Edge Cases

- All negative numbers: the answer is the largest (least negative) single element
- Single element array: return that element
- All positive numbers: the answer is the sum of the entire array
- Array with zeros: zeros can be part of the subarray without hurting the sum
