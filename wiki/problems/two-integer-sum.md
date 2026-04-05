---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Two Integer Sum

[View Problem on Neetcode](https://neetcode.io/problems/two-integer-sum)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        req = {}
        for i in range(len(nums)):
            num = nums[i]
            if num in req:
                return [req[num], i]
            else:
                req[target-num]= i
        return []

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
