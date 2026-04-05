---
type: problem
pattern: Heap Priority Queue
time_complexity: TBD
space_complexity: TBD
---
# Kth Largest Element In An Array

[View Problem on Neetcode](https://neetcode.io/problems/kth-largest-element-in-an-array)

## Solution

**Language:** Python
**Pattern:** [[heap-priority-queue]]

```python
class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        opp = [-x for x in nums]
        heapq.heapify(opp)
        for i in range(0,k-1):
            heapq.heappop(opp)
        return -heapq.heappop(opp)

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
