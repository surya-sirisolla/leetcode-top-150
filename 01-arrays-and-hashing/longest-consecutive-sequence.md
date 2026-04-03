# Longest Consecutive Sequence

| Field | Value |
|-------|-------|
| **LeetCode** | [#128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) |
| **Difficulty** | Medium |
| **Topic** | HashMap |

## Intuition

We need to find the length of the longest sequence of consecutive integers (e.g., 1, 2, 3, 4) in an unsorted array, in O(n) time. The trick is to use a HashSet for O(1) lookups. For each number, we only start counting a sequence if the number is the start of a sequence (i.e., `num - 1` is NOT in the set). This avoids redundant work and keeps the total iterations linear.

## Approach

1. Insert all numbers into a HashSet.
2. For each number in the set, check if `num - 1` exists. If it does, skip it (it's not the start of a sequence).
3. If `num - 1` does NOT exist, this is the start of a new sequence. Count consecutive numbers (`num`, `num + 1`, `num + 2`, ...) while they exist in the set.
4. Track the maximum sequence length found.
5. Return the maximum length.

## Pseudocode

```
function longestConsecutive(nums):
    numSet = HashSet(nums)
    maxLength = 0

    for num in numSet:
        if (num - 1) not in numSet:   // start of a sequence
            currentNum = num
            currentLength = 1

            while (currentNum + 1) in numSet:
                currentNum += 1
                currentLength += 1

            maxLength = max(maxLength, currentLength)

    return maxLength
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each number is visited at most twice (once in the outer loop, once in a while-chain) |
| **Space** | O(n) | HashSet stores all n numbers |

## Key Pattern Takeaway

> To find consecutive sequences in O(n), use a HashSet and only start counting from sequence boundaries (where `num - 1` is absent) to avoid redundant traversals.

## Edge Cases

- Empty array (return 0)
- Array with duplicate values (HashSet handles deduplication)
- All elements are the same (sequence length is 1)
- Entire array is one consecutive sequence
- Negative numbers (works the same way)
