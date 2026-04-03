# Gas Station

| Field | Value |
|-------|-------|
| **LeetCode** | [#134. Gas Station](https://leetcode.com/problems/gas-station/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

If the total gas is at least the total cost, a solution is guaranteed. To find the starting station, track the running tank. Whenever the tank goes negative, the start must be after that point because any station in the failing prefix would also fail. Reset the tank and try the next station as the candidate start.

## Approach

1. Initialize `totalSurplus = 0`, `currentSurplus = 0`, `start = 0`.
2. For each station `i`, compute `surplus = gas[i] - cost[i]`.
3. Add surplus to both `totalSurplus` and `currentSurplus`.
4. If `currentSurplus < 0`, reset `currentSurplus = 0` and set `start = i + 1`.
5. After the loop, return `start` if `totalSurplus >= 0`, otherwise return `-1`.

## Pseudocode

```
function canCompleteCircuit(gas, cost):
    totalSurplus = 0
    currentSurplus = 0
    start = 0

    for i from 0 to len(gas) - 1:
        surplus = gas[i] - cost[i]
        totalSurplus += surplus
        currentSurplus += surplus
        if currentSurplus < 0:
            currentSurplus = 0
            start = i + 1

    if totalSurplus >= 0:
        return start
    return -1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through stations |
| **Space** | O(1) | Only a few variables |

## Key Pattern Takeaway

> When a running sum goes negative, discard the entire prefix and restart from the next position -- the failing prefix cannot contribute to a valid start.

## Edge Cases

- Only one station
- Total gas equals total cost exactly
- No valid starting station exists (return -1)
