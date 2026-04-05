# Merge Sort

**Merge Sort** is a Divide and Conquer algorithm. It divides the input array into two halves, calls itself for the two halves, and then merges the two sorted halves.

## Key Characteristics
- **Time Complexity:** $O(N \log N)$ in the worst, average, and best cases, where $N$ is the size of the array.
- **Space Complexity:** $O(N)$ for the temporary arrays used during the merging process.
- **Stability:** It is a **stable** sorting algorithm, meaning it preserves the relative order of equal elements. This is crucial when sorting objects by a specific key.

## Common Uses
- Sorting linked lists (can be done in $O(1)$ space).
- When a stable sort is required.
- External sorting (when data is too large to fit in memory).

## Problems
- [[merge-sort-pairs]]
