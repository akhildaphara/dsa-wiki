---
type: problem
pattern: Heap Priority Queue
time_complexity: TBD
space_complexity: TBD
---
# Last Stone Weight

[View Problem on Neetcode](https://neetcode.io/problems/last-stone-weight)

## Solution

**Language:** Python
**Pattern:** [[heap-priority-queue]]

```python
class Solution:
    def lastStoneWeight(self, stones: List[int]) -> int:
        heap = [-x for x in stones]
        heapq.heapify(heap)
        while len(heap) > 1:
            x = heapq.heappop(heap)
            y = heapq.heappop(heap)
            if x == y:
                continue
            if x < y:
                heapq.heappush(heap, x-y)
        if heap:
            return -heap[0]
        return 0

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
