# Summary Ranges

| Field | Value |
|-------|-------|
| **LeetCode** | [#228. Summary Ranges](https://leetcode.com/problems/summary-ranges/) |
| **Difficulty** | Easy |
| **Topic** | Intervals |

## Intuition

Given a sorted unique integer array, we need to find the smallest set of ranges that cover every number. We walk through the array and group consecutive numbers together. When we find a gap (current number is not previous + 1), we close the current range and start a new one.

## Approach

1. Initialize a pointer `start` at index 0.
2. Iterate through the array. When `nums[i+1] != nums[i] + 1` (a gap), the range from `nums[start]` to `nums[i]` is complete.
3. Format the range: if `start == i`, output just the single number. Otherwise, output `"start->end"`.
4. Move `start` to `i + 1` and continue.
5. Don't forget to add the last range after the loop ends.

## Pseudocode

```
function summaryRanges(nums):
    result = []
    if nums is empty:
        return result

    start = 0

    for i from 0 to len(nums) - 1:
        // check if current range ends here
        if i == len(nums) - 1 or nums[i] + 1 != nums[i + 1]:
            if start == i:
                result.append(str(nums[start]))
            else:
                result.append(str(nums[start]) + "->" + str(nums[i]))
            start = i + 1

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only tracking the start pointer (output list not counted) |

## Key Pattern Takeaway

> For grouping consecutive elements in a sorted array, use a two-pointer / sliding window approach that tracks the start of each group and closes it when a gap is detected.

## Edge Cases

- Empty array (return empty list)
- Single element (return that element as a string)
- No consecutive numbers (every element is its own range)
- Entire array is one continuous range
- Negative numbers in the array
