---
type: problem
pattern: Binary Search
time_complexity: TBD
space_complexity: TBD
---
# Binary Search

[View Problem on Neetcode](https://neetcode.io/problems/binary-search)

## Solution

**Language:** Python
**Pattern:** [[binary-search]]

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        l = 0
        r = len(nums)-1
        while l<=r:
            mid = (r+l)//2
            if nums[mid] == target:
                return mid
            if nums[mid]<target:
                l = mid+1
            else:
                r = mid-1
        return -1
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
