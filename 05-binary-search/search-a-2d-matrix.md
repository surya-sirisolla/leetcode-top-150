# Search a 2D Matrix

| Field | Value |
|-------|-------|
| **LeetCode** | [#74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) |
| **Difficulty** | Medium |
| **Topic** | Binary Search |

## Intuition

Since each row is sorted and the first element of each row is greater than the last element of the previous row, the entire matrix is one long sorted sequence. We can treat it as a 1D sorted array of size m*n and run standard binary search, converting the 1D index to 2D coordinates using division and modulo.

## Approach

1. Treat the matrix as a virtual 1D array of length `m * n`.
2. Set `left = 0`, `right = m * n - 1`.
3. Compute `mid`, then convert to row/col: `row = mid / n`, `col = mid % n`.
4. Compare `matrix[row][col]` with target and adjust pointers.
5. Return true if found, false if loop ends.

## Pseudocode

```
function searchMatrix(matrix, target):
    m = matrix.length
    n = matrix[0].length
    left = 0
    right = m * n - 1

    while left <= right:
        mid = left + (right - left) / 2
        row = mid / n
        col = mid % n
        val = matrix[row][col]

        if val == target:
            return true
        else if val < target:
            left = mid + 1
        else:
            right = mid - 1

    return false
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(log(m * n)) | Binary search over all elements |
| **Space** | O(1) | Only pointer variables |

## Key Pattern Takeaway

> A sorted 2D matrix can be treated as a 1D sorted array using index mapping: `row = index / cols`, `col = index % cols`.

## Edge Cases

- 1x1 matrix: single comparison
- Target smaller than the smallest element: returns false
- Target larger than the largest element: returns false
- Target is at the boundary between two rows
