---
type: problem
pattern: Two Pointers
time_complexity: TBD
space_complexity: TBD
---
# Max Water Container

[View Problem on Neetcode](https://neetcode.io/problems/max-water-container)

## Solution

**Language:** Python
**Pattern:** [[two-pointers]]

```python
class Solution:
    def maxArea(self, heights: List[int]) -> int:
        l = len(heights)
        i = 0
        j = l-1
        vol = 0
        while j>i:
            ht = min(heights[i], heights[j])
            wd = j-i
            v = ht * wd
            if v>vol:
                vol = v
            if heights[i]<heights[j]:
                i += 1
            else:
                j -=1
        return vol


        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
