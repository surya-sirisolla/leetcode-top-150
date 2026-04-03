# Combinations

| Field | Value |
|-------|-------|
| **LeetCode** | [#77. Combinations](https://leetcode.com/problems/combinations/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

We need all combinations of k numbers chosen from 1 to n. Unlike permutations, order doesn't matter -- [1,2] and [2,1] are the same combination. To avoid duplicates, we always pick numbers in increasing order: each recursive call only considers numbers greater than the last picked number.

## Approach

1. Start backtracking from number 1 with an empty current list.
2. At each step, try adding numbers from `start` to `n`.
3. After adding a number, recurse with `start = number + 1` to ensure ascending order.
4. When the current list has k elements, add a copy to results.
5. Backtrack by removing the last number.

## Pseudocode

```
function combine(n, k):
    result = []
    backtrack(1, n, k, [], result)
    return result

function backtrack(start, n, k, current, result):
    if len(current) == k:
        result.append(copy of current)
        return

    // optimization: stop early if not enough numbers left
    for i in range(start, n - (k - len(current)) + 2):
        current.append(i)
        backtrack(i + 1, n, k, current, result)
        current.pop()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(C(n,k) * k) | Generate all C(n,k) combinations, each of size k |
| **Space** | O(k) | Recursion depth is at most k |

## Key Pattern Takeaway

> To generate combinations without duplicates, always iterate forward from a `start` index so each element is only chosen once and in order.

## Edge Cases

- k equals n -- only one combination: [1, 2, ..., n]
- k equals 1 -- n single-element combinations
- n equals 1 and k equals 1
- Pruning: if remaining numbers < spots left, skip early
