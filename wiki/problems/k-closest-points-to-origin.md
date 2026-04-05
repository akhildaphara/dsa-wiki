---
type: problem
pattern: Heap Priority Queue
time_complexity: TBD
space_complexity: TBD
---
# K Closest Points To Origin

[View Problem on Neetcode](https://neetcode.io/problems/k-closest-points-to-origin)

## Solution

**Language:** Python
**Pattern:** [[heap-priority-queue]]

```python
import math
class Solution:
    def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
        dist = [[math.sqrt((x - 0)**2 + (y - 0)**2), [x,y]] for [x,y] in points]
        print(dist)
        heapq.heapify(dist)
        res =  []
        for i in range(0,k):
            res.append(heapq.heappop(dist)[1])
        return res
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
