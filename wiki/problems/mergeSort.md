---
type: problem
pattern: Sorting
time_complexity: TBD
space_complexity: TBD
---
# Mergesort

[View Problem on Neetcode](https://neetcode.io/problems/mergeSort)

## Solution

**Language:** Python
**Pattern:** [[sorting]]

```python
# Definition for a pair.
# class Pair:
#     def __init__(self, key: int, value: str):
#         self.key = key
#         self.value = value
class Solution:
    def mergeSort(self, pairs: List[Pair]) -> List[Pair]:
        l = len(pairs)
        if l <= 1:
            return pairs
        m = l//2
        a1 = self.mergeSort(pairs[:m])
        a2 = self.mergeSort(pairs[m:])
        return self.merge(a1, a2)
    
    def merge(self, a1, a2):
        i, j = 0, 0
        merged = []
        while i < len(a1) and j < len(a2):
            if a1[i].key <= a2[j].key:
                merged.append(a1[i])
                i+=1
            else:
                merged.append(a2[j])
                j+=1
        while i < len(a1):
            merged.append(a1[i])
            i += 1
        while j < len(a2):
            merged.append(a2[j])
            j += 1

        return merged 


```

## Complexity Analysis
*(Add Time/Space complexity here)*
