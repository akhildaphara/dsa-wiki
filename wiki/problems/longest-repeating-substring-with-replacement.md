---
type: problem
pattern: Sliding Window
time_complexity: TBD
space_complexity: TBD
---
# Longest Repeating Substring With Replacement

[View Problem on Neetcode](https://neetcode.io/problems/longest-repeating-substring-with-replacement)

## Solution

**Language:** Python
**Pattern:** [[sliding-window]]

```python
from collections import defaultdict
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        res = 0
        count = {x:0 for x in s}
        i = 0
        maxf = 0
        for j in range(len(s)):
            count[s[j]] += 1
            maxf = max(maxf, count[s[j]])
            ws = j-i+1
            while ws-maxf > k:
                count[s[i]] -= 1
                i+=1
                ws = j-i+1
            res = max(res, ws)
        return res
        
        
        
        
        # brute force
        # res = 0
        # for i in range(len(s)):
        #     maxf = 0
        #     count = defaultdict(int)
        #     for j in range(i, len(s)):
        #         count[s[j]] += 1
        #         maxf = max(maxf, count[s[j]])
        #         ws = j-i+1
        #         if ws - maxf <= k:
        #             res = max(res, ws)
        #         else:
        #             break
        # return res

                

        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
