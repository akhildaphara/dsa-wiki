---
type: problem
pattern: Dynamic Programming
time_complexity: TBD
space_complexity: TBD
---
# Maximum Product Subarray

[View Problem on Neetcode](https://neetcode.io/problems/maximum-product-subarray)

## Solution

**Language:** Python
**Pattern:** [[dynamic-programming]]

```python
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        l = len(nums)
        if l == 1:
            return nums[0]
        prod = 1
        for n in nums:
            prod = prod * n
        ans = max(prod, self.maxProduct(nums[1:]), self.maxProduct(nums[:-1])) 
        return ans

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
