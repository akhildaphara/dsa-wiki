---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Duplicate Integer

[View Problem on Neetcode](https://neetcode.io/problems/duplicate-integer)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        s = set(nums)
        if len(s) != len(nums):
            return True
        return False
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
