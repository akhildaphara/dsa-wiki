---
type: problem
pattern: Two Pointers
time_complexity: TBD
space_complexity: TBD
---
# Is Palindrome

[View Problem on Neetcode](https://neetcode.io/problems/is-palindrome)

## Solution

**Language:** Python
**Pattern:** [[two-pointers]]

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # mod = s.lower().replace(" ", "")
        clean = "".join(char.lower() for char in s if char.isalnum() and char != " ")
        print(clean)
        return clean == clean[::-1]
```

## Complexity Analysis
*(Add Time/Space complexity here)*
