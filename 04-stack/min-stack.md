# Min Stack

| Field | Value |
|-------|-------|
| **LeetCode** | [#155. Min Stack](https://leetcode.com/problems/min-stack/) |
| **Difficulty** | Medium |
| **Topic** | Stack |

## Intuition

We need a stack that supports `push`, `pop`, `top`, and `getMin` all in O(1) time. The challenge is `getMin` -- the minimum can change as we push and pop. The trick is to maintain a second stack (or store pairs) that tracks the minimum value at each level of the main stack. Every time we push, we also record what the minimum is at that point.

## Approach

1. Maintain two stacks: `mainStack` for values and `minStack` for tracking minimums.
2. On `push(val)`: push `val` to `mainStack`. Push `min(val, minStack.top())` to `minStack`.
3. On `pop()`: pop from both stacks.
4. On `top()`: return `mainStack.top()`.
5. On `getMin()`: return `minStack.top()`.

## Pseudocode

```
class MinStack:
    function init():
        mainStack = []
        minStack = []

    function push(val):
        mainStack.push(val)
        if minStack is empty:
            minStack.push(val)
        else:
            minStack.push(min(val, minStack.top()))

    function pop():
        mainStack.pop()
        minStack.pop()

    function top():
        return mainStack.top()

    function getMin():
        return minStack.top()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | Every operation (push, pop, top, getMin) is constant time |
| **Space** | O(n) | Two stacks, each storing up to n elements |

## Key Pattern Takeaway

> To track an aggregate (min, max) over a stack in O(1), maintain a parallel stack that records the aggregate at each depth level.

## Edge Cases

- Pushing the same value multiple times
- Popping the current minimum (the next minimum is already stored in `minStack`)
- All elements are the same
- Stack with only one element
- Pushing values in increasing vs. decreasing order
