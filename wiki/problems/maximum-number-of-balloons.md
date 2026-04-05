---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Maximum Number Of Balloons

[View Problem on Neetcode](https://neetcode.io/problems/maximum-number-of-balloons)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def maxNumberOfBalloons(self, text: str) -> int:
        count = {x:0 for x in "balloon"}
        for c in text:
            if c not in count:
                continue
            count[c] = count[c] + 1
        count['l'] = count['l']//2
        count['o'] = count['o']//2

        low = min(count.values())
        return low
```

## Complexity Analysis
*(Add Time/Space complexity here)*
