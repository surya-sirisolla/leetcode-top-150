# Coin Change

| Field | Value |
|-------|-------|
| **LeetCode** | [#322. Coin Change](https://leetcode.com/problems/coin-change/) |
| **Difficulty** | Medium |
| **Topic** | 1D Dynamic Programming |

## Intuition

For each amount from 1 to the target, find the minimum number of coins needed by trying every coin denomination. If using a coin of value c gets us to amount i, then dp[i] = min(dp[i], dp[i - c] + 1). We build up from smaller amounts to the target.

## Approach

1. Create a DP array of size amount+1, initialized to infinity (or amount+1 as a sentinel). Set dp[0] = 0 (zero coins needed for amount 0).
2. For each amount i from 1 to target, iterate over each coin.
3. If the coin value is <= i and dp[i - coin] + 1 < dp[i], update dp[i].
4. If dp[amount] is still infinity, return -1 (impossible). Otherwise return dp[amount].

## Pseudocode

```
function coinChange(coins, amount):
    dp = array of (amount + 1) values, all set to amount + 1
    dp[0] = 0

    for i from 1 to amount:
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    if dp[amount] > amount:
        return -1
    return dp[amount]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(amount * n) | For each amount value, we check all n coin denominations |
| **Space** | O(amount) | The DP array storing results for amounts 0 to target |

## Key Pattern Takeaway

> The unbounded knapsack pattern -- use a 1D DP array where each cell tries all item choices and takes the optimal, allowing unlimited reuse of items.

## Edge Cases

- Amount is 0 (return 0, no coins needed)
- No coins can make the amount (return -1)
- Single coin denomination
- Amount equals a single coin value (return 1)
- Very large amount with small coin denominations
