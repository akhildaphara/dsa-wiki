---
type: problem
pattern: Two Pointers
time_complexity: TBD
space_complexity: TBD
---
# Two Integer Sum Ii

[View Problem on Neetcode](https://neetcode.io/problems/two-integer-sum-ii)

## Solution

**Language:** Python
**Pattern:** [[two-pointers]]

```python
class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
        seen = {}  # num : indices
        for i in range(len(numbers)):
            num = numbers[i]
            if target-num in seen:
                return [seen[target-num], i+1]
            else:
                seen[num] = i+1
        return []



        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
