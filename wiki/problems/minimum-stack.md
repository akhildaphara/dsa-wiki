---
type: problem
pattern: Stack
time_complexity: TBD
space_complexity: TBD
---
# Minimum Stack

[View Problem on Neetcode](https://neetcode.io/problems/minimum-stack)

## Solution

**Language:** Python
**Pattern:** [[stack]]

```python
class MinStack:

    def __init__(self):
        self.store = []
        self.low = []
        

    def push(self, val: int) -> None:
        self.store.append(val)
        if len(self.low) == 0:
            self.low.append(val)
        else:
            self.low.append(min(self.low[-1], val))
        

    def pop(self) -> None:
        self.store.pop()
        self.low.pop()
        

    def top(self) -> int:
        return self.store[-1]
        

    def getMin(self) -> int:
        return self.low[-1]

```

## Complexity Analysis
*(Add Time/Space complexity here)*
