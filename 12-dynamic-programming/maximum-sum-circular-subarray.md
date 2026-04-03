# Maximum Sum Circular Subarray

| Field | Value |
|-------|-------|
| **LeetCode** | [#918. Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) |
| **Difficulty** | Medium |
| **Topic** | Kadane's Algorithm |

## Intuition

There are two possible cases for the maximum subarray in a circular array: (1) the max subarray is a normal contiguous subarray (no wrapping), or (2) the max subarray wraps around the ends. For case 1, use standard Kadane's. For case 2, the wrapping subarray equals totalSum minus the minimum subarray in the middle. So we run Kadane's for both max and min subarrays and take the better answer.

## Approach

1. Compute `totalSum` of the entire array.
2. Run Kadane's algorithm to find `maxSum` (maximum subarray sum).
3. Run Kadane's algorithm (inverted) to find `minSum` (minimum subarray sum).
4. The circular max is `totalSum - minSum`.
5. If all elements are negative, `totalSum - minSum = 0`, which is invalid. In that case, return `maxSum`.
6. Otherwise, return `max(maxSum, totalSum - minSum)`.

## Pseudocode

```
function maxSubarraySumCircular(nums):
    totalSum = 0
    maxSum = nums[0], curMax = 0
    minSum = nums[0], curMin = 0

    for num in nums:
        curMax = max(num, curMax + num)
        maxSum = max(maxSum, curMax)

        curMin = min(num, curMin + num)
        minSum = min(minSum, curMin)

        totalSum += num

    // If all elements negative, minSum == totalSum, wrapping gives 0 (invalid)
    if totalSum == minSum:
        return maxSum

    return max(maxSum, totalSum - minSum)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass computing max, min, and total simultaneously |
| **Space** | O(1) | Only a few tracking variables |

## Key Pattern Takeaway

> For circular subarray problems, the wrapping case equals totalSum minus the minimum subarray, combining two Kadane's passes into one elegant solution.

## Edge Cases

- All negative numbers: wrapping case gives 0 (empty subarray), so return the standard Kadane max
- Single element: return that element
- All positive numbers: the entire array is the answer (wrapping doesn't help)
- Array of length 2: check both the non-wrapping and wrapping sums
