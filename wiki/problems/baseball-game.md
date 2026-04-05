---
type: problem
pattern: Stack
time_complexity: TBD
space_complexity: TBD
---
# Baseball Game

[View Problem on Neetcode](https://neetcode.io/problems/baseball-game)

## Solution

**Language:** Python
**Pattern:** [[stack]]

```python
class Solution:
    def calPoints(self, operations: List[str]) -> int:
        stack = []
        for o in operations:
            if o == '+':
                s1 = stack[-1]
                s2 = stack[-2]
                stack.append(s1+s2)
            elif o == 'C':
                stack.pop()
            elif o == 'D':
                stack.append(stack[-1]*2)
            else:
                stack.append(int(o))
        return sum(stack)



        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
