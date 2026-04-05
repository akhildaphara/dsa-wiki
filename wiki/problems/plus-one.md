---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Plus One

[View Problem on Neetcode](https://neetcode.io/problems/plus-one)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def plusOne(self, digits: List[int]) -> List[int]:
        
        i = 1 
        while True:
            if i > len(digits):
                return [1] + digits
            if digits[-i] < 9:
                digits[-i] += 1
                return digits
            else:
                digits[-i] = 0
                i += 1
        return []
         
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
