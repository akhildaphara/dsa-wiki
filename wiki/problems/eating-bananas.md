---
type: problem
pattern: Binary Search
time_complexity: TBD
space_complexity: TBD
---
# Eating Bananas

[View Problem on Neetcode](https://neetcode.io/problems/eating-bananas)

## Solution

**Language:** Python
**Pattern:** [[binary-search]]

```python
import math
class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        piles = sorted(piles, reverse=True)
        start = math.ceil(piles[0]/h)
        end = piles[0]
        ans=0
        while start<=end:
            k = (start + end)//2
            print(k)
            total = 0
            for num in piles:
                dur = math.ceil(num / k)
                total += dur
            if total <= h :
                ans = k
                end = k-1
            else:
                start = k+1
        return ans



        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
