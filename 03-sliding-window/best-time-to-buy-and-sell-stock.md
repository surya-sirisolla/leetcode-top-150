# Best Time to Buy and Sell Stock

| Field | Value |
|-------|-------|
| **LeetCode** | [#121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| **Difficulty** | Easy |
| **Topic** | Sliding Window |

## Intuition

We want the maximum profit from one buy-sell transaction. The trick: as we scan left to right, we track the **minimum price seen so far**. At each step, the best profit we could get is `current price - min price so far`. We just keep the maximum of all those profits.

## Approach

1. Initialize `minPrice = infinity` and `maxProfit = 0`
2. Iterate through prices from left to right
3. If current price < `minPrice`, update `minPrice`
4. Otherwise, compute `profit = price - minPrice` and update `maxProfit` if larger
5. Return `maxProfit`

## Pseudocode

```
function maxProfit(prices):
    minPrice = infinity
    maxProfit = 0
    for price in prices:
        if price < minPrice:
            minPrice = price
        else:
            maxProfit = max(maxProfit, price - minPrice)
    return maxProfit
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the array |
| **Space** | O(1) | Only two variables tracked |

## Key Pattern Takeaway

> "Track the best so far" — maintain a running min/max as you scan, and compute the optimal answer at each step. This avoids checking all pairs.

## Edge Cases

- Prices only decrease (answer is 0, no transaction)
- All prices are the same
- Array has only one element
