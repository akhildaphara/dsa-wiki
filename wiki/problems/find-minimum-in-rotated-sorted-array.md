---
type: problem
pattern: Binary Search
time_complexity: TBD
space_complexity: TBD
---
# Find Minimum In Rotated Sorted Array

[View Problem on Neetcode](https://neetcode.io/problems/find-minimum-in-rotated-sorted-array)

## Solution

**Language:** Python
**Pattern:** [[binary-search]]

```python
class Solution:
    def findMin(self, nums: List[int]) -> int:
        fm = nums[0]
        ans = fm
        i,j = 0, len(nums)-1
        while i<=j:
            mid = (j+i)//2
            num = nums[mid]
            # check if we are in the first half
            if num >= fm:
                i = mid + 1
            else:
                j = mid - 1
            ans = min(ans, num)
        return ans


```

## Complexity Analysis
*(Add Time/Space complexity here)*
