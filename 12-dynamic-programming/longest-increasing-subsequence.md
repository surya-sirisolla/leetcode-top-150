# Longest Increasing Subsequence

| Field | Value |
|-------|-------|
| **LeetCode** | [#300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) |
| **Difficulty** | Medium |
| **Topic** | 1D Dynamic Programming |

## Intuition

For each element, the longest increasing subsequence ending at that element equals 1 plus the longest subsequence ending at any earlier element that is smaller. The classic DP approach is O(n^2), but a patience sorting approach with binary search achieves O(n log n).

## Approach

1. Maintain a list `tails` where `tails[i]` is the smallest possible tail element for an increasing subsequence of length i+1.
2. For each number in the array, use binary search to find where it should be placed in `tails`.
3. If the number is larger than all elements in `tails`, append it (extends the longest subsequence found so far).
4. Otherwise, replace the first element in `tails` that is >= the number (keeps tails as small as possible for future extensions).
5. The length of `tails` at the end is the LIS length.

## Pseudocode

```
function lengthOfLIS(nums):
    tails = []

    for num in nums:
        lo = 0
        hi = len(tails)

        while lo < hi:
            mid = (lo + hi) / 2
            if tails[mid] < num:
                lo = mid + 1
            else:
                hi = mid

        if lo == len(tails):
            tails.append(num)
        else:
            tails[lo] = num

    return len(tails)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log n) | For each of n elements, binary search on tails takes O(log n) |
| **Space** | O(n) | The tails array can grow up to size n |

## Key Pattern Takeaway

> Maintain a "tails" array with binary search for O(n log n) LIS -- each position stores the smallest possible tail for a subsequence of that length.

## Edge Cases

- Array is already sorted in increasing order (LIS = entire array)
- Array is sorted in decreasing order (LIS = 1)
- All elements are the same (LIS = 1)
- Array has only one element
- Negative numbers in the array
