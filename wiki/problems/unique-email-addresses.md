---
type: problem
pattern: Arrays & Hashing
time_complexity: TBD
space_complexity: TBD
---
# Unique Email Addresses

[View Problem on Neetcode](https://neetcode.io/problems/unique-email-addresses)

## Solution

**Language:** Python
**Pattern:** [[arrays-and-hashing]]

```python
class Solution:
    def numUniqueEmails(self, emails: List[str]) -> int:
        san = set()
        for e in emails:
            [local, domain] = e.split("@")
            plus_list = local.split("+")
            local = plus_list[0]
            dot_list = local.split(".")
            local = "".join(dot_list)
            san.add((local, domain))
        return len(san)
```

## Complexity Analysis
*(Add Time/Space complexity here)*
