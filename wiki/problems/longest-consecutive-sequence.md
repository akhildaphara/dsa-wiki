---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Longest Consecutive Sequence

[View Problem on Neetcode](https://neetcode.io/problems/longest-consecutive-sequence)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        s = set(nums)
        max = 0
        start = []
        for num in nums:
            if num-1 not in s:
                start.append(num)
        for num in start:
            cur = num+1
            count = 1
            while cur in s:
                count += 1
                cur += 1
            if max < count:
                max = count
        return max

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
