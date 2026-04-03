# Best Time to Buy and Sell Stock II

| Field | Value |
|-------|-------|
| **LeetCode** | [#122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

Unlike the first version, we can make unlimited transactions. The key insight is that every upward price movement is profit we can capture. If tomorrow's price is higher than today's, we "buy today and sell tomorrow." Summing all positive differences gives the maximum profit.

## Approach

1. Initialize `profit = 0`.
2. Iterate from index 1 to the end.
3. If `prices[i] > prices[i - 1]`, add the difference to `profit`.
4. Return `profit`.

## Pseudocode

```
function maxProfit(prices):
    profit = 0
    for i from 1 to len(prices) - 1:
        if prices[i] > prices[i - 1]:
            profit += prices[i] - prices[i - 1]
    return profit
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through prices |
| **Space** | O(1) | Only a running total |

## Key Pattern Takeaway

> When unlimited transactions are allowed, collect every positive price difference -- each uphill segment is a profitable trade.

## Edge Cases

- Prices are strictly decreasing (profit is 0)
- Prices are strictly increasing (one long trade equals sum of daily gains)
- Array has only one element
