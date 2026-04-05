---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Logger Rate Limiter

[View Problem on Neetcode](https://neetcode.io/problems/logger-rate-limiter)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
from collections import defaultdict
class Logger:

    def __init__(self):
        self.history = defaultdict(lambda: -10)
        

    def shouldPrintMessage(self, timestamp: int, message: str) -> bool:
        lastp = self.history[message]
        if lastp + 10 <= timestamp:
            self.history[message] = timestamp
            return True
        return False
        


# Your Logger object will be instantiated and called as such:
# obj = Logger()
# param_1 = obj.shouldPrintMessage(timestamp,message)

```

## Complexity Analysis
*(Add Time/Space complexity here)*
