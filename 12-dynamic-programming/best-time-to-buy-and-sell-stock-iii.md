# Best Time to Buy and Sell Stock III

| Field | Value |
|-------|-------|
| **LeetCode** | [#123. Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) |
| **Difficulty** | Hard |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

With at most 2 transactions allowed, track four states as you scan prices left to right: the cost after the first buy, the profit after the first sell, the cost after the second buy, and the profit after the second sell. Each state greedily optimizes based on the previous state.

## Approach

1. Initialize `buy1 = -infinity`, `sell1 = 0`, `buy2 = -infinity`, `sell2 = 0`.
2. For each price, update in order:
   - `buy1 = max(buy1, -price)` -- best position after first buy
   - `sell1 = max(sell1, buy1 + price)` -- best profit after first sell
   - `buy2 = max(buy2, sell1 - price)` -- best position after second buy (using first profit)
   - `sell2 = max(sell2, buy2 + price)` -- best profit after second sell
3. Return sell2.

## Pseudocode

```
function maxProfit(prices):
    buy1 = -infinity
    sell1 = 0
    buy2 = -infinity
    sell2 = 0

    for price in prices:
        buy1 = max(buy1, -price)
        sell1 = max(sell1, buy1 + price)
        buy2 = max(buy2, sell1 - price)
        sell2 = max(sell2, buy2 + price)

    return sell2
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the prices array |
| **Space** | O(1) | Only four variables regardless of input size |

## Key Pattern Takeaway

> For k transactions, track 2k states (buy and sell for each transaction) and update them sequentially -- each transaction's buy state depends on the previous transaction's sell profit.

## Edge Cases

- Prices are strictly decreasing (return 0, no profitable transaction)
- Only one price (return 0)
- One transaction is optimal (sell2 naturally captures this)
- Two non-overlapping profitable windows
- All prices are the same
