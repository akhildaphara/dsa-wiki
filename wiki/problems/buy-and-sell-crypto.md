---
type: problem
pattern: Sliding Window
time_complexity: TBD
space_complexity: TBD
---
# Buy And Sell Crypto

[View Problem on Neetcode](https://neetcode.io/problems/buy-and-sell-crypto)

## Solution

**Language:** Python
**Pattern:** [[sliding-window]]

```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        profit = 0
        i = 0
        for j in range(len(prices)):
            if prices[j] < prices[i]:
                i = j
                continue
            profit = max(profit, prices[j]-prices[i])
        return profit
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
