---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Anagram Groups

[View Problem on Neetcode](https://neetcode.io/problems/anagram-groups)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        size = {}
        ans = []
        for word in strs:
            l = len(word)
            size[l] = size.get(l, []) + [word]
        for l in size:
            ans += self.getAnagrams(size[l])
        return ans
        
    def getAnagrams(self, strs):
        #sort = ["".join(sorted(x)) for x in strs]
        groups = {}
        ans = []
        for word in strs:
            sort = "".join(sorted(word))
            groups[sort] = groups.get(sort, []) + [word]
        print(groups)
        for group in groups:
            ans.append(groups[group])
        print(ans)
        return ans
```

## Complexity Analysis
*(Add Time/Space complexity here)*
