# Climbing Stairs

| Field | Value |
|-------|-------|
| **LeetCode** | [#70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) |
| **Difficulty** | Easy |
| **Topic** | 1D Dynamic Programming |

## Intuition

To reach step n, you either came from step n-1 (one step) or step n-2 (two steps). So the number of ways to reach step n is the sum of ways to reach n-1 and n-2. This is essentially the Fibonacci sequence.

## Approach

1. Base cases: there is 1 way to reach step 1 and 2 ways to reach step 2.
2. For each step from 3 to n, the number of ways equals the sum of ways for the previous two steps.
3. Use two variables instead of an array to track only the last two values.
4. Return the value for step n.

## Pseudocode

```
function climbStairs(n):
    if n <= 2:
        return n

    prev2 = 1  // ways to reach step 1
    prev1 = 2  // ways to reach step 2

    for i from 3 to n:
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr

    return prev1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass from 3 to n |
| **Space** | O(1) | Only two variables used regardless of input size |

## Key Pattern Takeaway

> When the current state depends only on a fixed number of previous states, optimize space by keeping just those previous values instead of a full DP array.

## Edge Cases

- n = 1 (only one way: single step)
- n = 2 (two ways: 1+1 or 2)
- Large n (values grow quickly, watch for overflow in some languages)
