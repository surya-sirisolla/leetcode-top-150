# Best Time to Buy and Sell Stock IV

| Field | Value |
|-------|-------|
| **LeetCode** | [#188. Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) |
| **Difficulty** | Hard |
| **Topic** | Multidimensional Dynamic Programming |

## Intuition

This generalizes Stock III to at most k transactions. Use arrays of size k to track buy and sell states for each transaction level. When k >= n/2, we can make unlimited transactions (reduce to the greedy unlimited case).

## Approach

1. If k >= n/2, use the greedy approach: sum all positive price differences (unlimited transactions).
2. Otherwise, create arrays `buy[k]` initialized to -infinity and `sell[k]` initialized to 0.
3. For each price, update each transaction j from 0 to k-1:
   - `buy[j] = max(buy[j], (j == 0 ? 0 : sell[j-1]) - price)`
   - `sell[j] = max(sell[j], buy[j] + price)`
4. Return sell[k-1].

## Pseudocode

```
function maxProfit(k, prices):
    n = len(prices)
    if n == 0:
        return 0

    // optimization: if k >= n/2, unlimited transactions
    if k >= n / 2:
        profit = 0
        for i from 1 to n-1:
            if prices[i] > prices[i-1]:
                profit += prices[i] - prices[i-1]
        return profit

    buy = array of k values, all -infinity
    sell = array of k values, all 0

    for price in prices:
        for j from 0 to k-1:
            buy[j] = max(buy[j], (j == 0 ? 0 : sell[j-1]) - price)
            sell[j] = max(sell[j], buy[j] + price)

    return sell[k-1]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n * k) | For each of n prices, update k transaction states |
| **Space** | O(k) | Two arrays of size k for buy and sell states |

## Key Pattern Takeaway

> Generalize the multi-transaction stock problem by using arrays of size k for buy/sell states; optimize the k >= n/2 case to greedy O(n) to avoid TLE.

## Edge Cases

- k = 0 (no transactions allowed, return 0)
- k >= n/2 (unlimited transactions, use greedy)
- Prices are strictly decreasing (return 0)
- Only one or two prices
- k = 1 (reduces to the basic buy/sell once problem)
