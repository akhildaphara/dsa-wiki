---
type: problem
pattern: Binary Search
time_complexity: TBD
space_complexity: TBD
---
# Find Target In Rotated Sorted Array

[View Problem on Neetcode](https://neetcode.io/problems/find-target-in-rotated-sorted-array)

## Solution

**Language:** Python
**Pattern:** [[binary-search]]

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        
        l, r = 0, len(nums)-1
        while l<=r:
            sm = nums[l]
            print(l,r)
            mid = (l+r)//2
            num = nums[mid]
            if num == target:
                return mid
            print(num)
            if nums[l]<=nums[r]:
                if target > num:
                    l = mid+1
                else:
                    r = mid-1            
            elif num >= sm:
                if target < sm:
                    l = mid + 1
                elif target > num:
                    l = mid+1
                else:
                    r = mid-1
            else:
                if target < sm:
                    if target < num:
                        r = mid - 1
                    elif target > num:
                        l = mid + 1
                else:
                    r = mid-1
        return -1


        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
