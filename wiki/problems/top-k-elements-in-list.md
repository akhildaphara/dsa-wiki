---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Top K Elements In List

[View Problem on Neetcode](https://neetcode.io/problems/top-k-elements-in-list)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
from collections import defaultdict
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        if len(nums) ==1:
            return nums
        count = {x:0 for x in nums}
        for num in nums:
            count[num] += 1
        
        freq = defaultdict(list)
        for c in count:
            freq[count[c]].append(c)
        print(freq)
        ans = []
        for i in range(len(nums), 0, -1):
            print(ans)
            ans += freq[i]
            if len(ans) == k:
                return ans
        return ans

            
        


```

## Complexity Analysis
*(Add Time/Space complexity here)*
