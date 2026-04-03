# Permutations

| Field | Value |
|-------|-------|
| **LeetCode** | [#46. Permutations](https://leetcode.com/problems/permutations/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

A permutation is an arrangement where order matters. For n distinct numbers, there are n! permutations. At each step, we pick any unused number, add it to the current arrangement, and recurse. We track which numbers are already used to avoid picking the same number twice in one permutation.

## Approach

1. Maintain a `used` boolean array (or set) to track which numbers are in the current permutation.
2. At each recursion level, iterate through all numbers. If a number isn't used, add it and recurse.
3. When the current permutation has n elements, add a copy to results.
4. Backtrack by removing the last number and marking it as unused.

## Pseudocode

```
function permute(nums):
    result = []
    backtrack(nums, [], set(), result)
    return result

function backtrack(nums, current, used, result):
    if len(current) == len(nums):
        result.append(copy of current)
        return

    for num in nums:
        if num in used:
            continue
        current.append(num)
        used.add(num)
        backtrack(nums, current, used, result)
        current.pop()
        used.remove(num)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * n!) | n! permutations, each takes O(n) to copy |
| **Space** | O(n) | Recursion depth and used set |

## Key Pattern Takeaway

> For permutations, iterate over all elements at each level but skip already-used ones, unlike combinations where you iterate forward from a start index.

## Edge Cases

- Single element array -- one permutation
- Two elements -- two permutations
- All elements are distinct (guaranteed by problem)
- Empty input array
