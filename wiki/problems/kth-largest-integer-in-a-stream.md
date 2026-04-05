---
type: problem
pattern: Heap Priority Queue
time_complexity: TBD
space_complexity: TBD
---
# Kth Largest Integer In A Stream

[View Problem on Neetcode](https://neetcode.io/problems/kth-largest-integer-in-a-stream)

## Solution

**Language:** Python
**Pattern:** [[heap-priority-queue]]

```python
class KthLargest:

    def __init__(self, k: int, nums: List[int]):
        self.heap = []
        self.k = k
        for n in nums:
            heapq.heappush(self.heap, n)
            if len(self.heap) > k:
                heapq.heappop(self.heap)

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]
        

```

## Complexity Analysis
*(Add Time/Space complexity here)*
