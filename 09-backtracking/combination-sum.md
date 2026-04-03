# Combination Sum

| Field | Value |
|-------|-------|
| **LeetCode** | [#39. Combination Sum](https://leetcode.com/problems/combination-sum/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

We need to find all unique combinations of candidates that sum to the target, where the same number can be used unlimited times. This is like the combinations problem but with repetition allowed. The key trick: when we pick a candidate, we allow picking it again (don't advance start index), but to avoid duplicate combinations, we still only look at candidates from the current index onward.

## Approach

1. Sort the candidates (optional but helps with pruning).
2. Backtrack from index 0. At each step, try each candidate from `start` onward.
3. If adding the candidate doesn't exceed the target, include it and recurse with the same start index (allows reuse).
4. If the remaining target is 0, we found a valid combination.
5. If the candidate exceeds the remaining target, prune (skip it and all larger candidates).

## Pseudocode

```
function combinationSum(candidates, target):
    candidates.sort()
    result = []
    backtrack(candidates, target, 0, [], result)
    return result

function backtrack(candidates, remaining, start, current, result):
    if remaining == 0:
        result.append(copy of current)
        return
    if remaining < 0:
        return

    for i in range(start, len(candidates)):
        if candidates[i] > remaining:
            break    // pruning since array is sorted
        current.append(candidates[i])
        backtrack(candidates, remaining - candidates[i], i, current, result)
        current.pop()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(2^(t/m)) | t = target, m = minimum candidate; exponential branching |
| **Space** | O(t/m) | Maximum recursion depth when using smallest candidate repeatedly |

## Key Pattern Takeaway

> Allow element reuse by recursing with the same index (not i+1), and prevent duplicate combinations by never going backward in the candidate list.

## Edge Cases

- Target is 0 -- return [[]] (empty combination)
- Single candidate that equals target
- Single candidate that doesn't divide target evenly
- Very large target with small candidates (deep recursion)
- Candidates contain 1 (many possible combinations)
