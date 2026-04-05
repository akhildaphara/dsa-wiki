---
type: problem
pattern: Sliding Window
time_complexity: TBD
space_complexity: TBD
---
# Longest Substring Without Duplicates

[View Problem on Neetcode](https://neetcode.io/problems/longest-substring-without-duplicates)

## Solution

**Language:** Python
**Pattern:** [[sliding-window]]

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        seen = set()
        l = 0
        res = 0
        for r in range(len(s)):
            while s[r] in seen:
                seen.remove(s[l])
                l += 1
            seen.add(s[r])
            res = max(res, r-l+1)
        return res




        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
