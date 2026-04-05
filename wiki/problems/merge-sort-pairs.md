---
type: problem
pattern: Merge Sort
time_complexity: $\mathcal{O}(N \log N)$
space_complexity: $\mathcal{O}(N)$
---
# Merge Sort Pairs

[View Problem on Neetcode](https://neetcode.io/problems/mergeSort)

## Problem Description
Implement **Merge Sort** to sort a list of `Pair` objects. A `Pair` consists of an integer `key` and a string `value`. The list should be sorted in ascending order based on the `key`. 

Because Merge Sort is a **stable** sorting algorithm, pairs with the same `key` should retain their relative order from the original list.

## Solution

**Language:** Python
**Pattern:** [[merge-sort]] (Divide and Conquer)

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
        m = l // 2
        
        # Divide
        a1 = self.mergeSort(pairs[:m])
        a2 = self.mergeSort(pairs[m:])
        
        # Conquer
        return self.merge(a1, a2)
    
    def merge(self, a1, a2):
        i, j = 0, 0
        merged = []
        
        # Merge two sorted sublists
        while i < len(a1) and j < len(a2):
            # Using <= ensures the sort remains stable
            if a1[i].key <= a2[j].key:
                merged.append(a1[i])
                i += 1
            else:
                merged.append(a2[j])
                j += 1
                
        # Append remaining elements
        while i < len(a1):
            merged.append(a1[i])
            i += 1
        while j < len(a2):
            merged.append(a2[j])
            j += 1

        return merged 
```

## Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N \log N)$
  - The array is recursively divided in half $\log N$ times.
  - Merging two halves takes linear time $\mathcal{O}(N)$ at each level of the recursion tree.
- **Space Complexity:** $\mathcal{O}(N)$
  - The `merged` array takes up $\mathcal{O}(N)$ extra space.
  - The recursive call stack goes as deep as $\mathcal{O}(\log N)$.
  - Slicing the array (`pairs[:m]`, `pairs[m:]`) creates new lists, taking up to $\mathcal{O}(N \log N)$ space across the recursion tree in Python. This could be optimized to $\mathcal{O}(N)$ total space by passing indices (e.g., `left, right`) instead of slicing the lists, but slicing is fine for an easy-to-read implementation.
