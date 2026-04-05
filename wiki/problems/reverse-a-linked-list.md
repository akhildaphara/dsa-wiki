---
type: problem
pattern: Linked List
time_complexity: TBD
space_complexity: TBD
---
# Reverse A Linked List

[View Problem on Neetcode](https://neetcode.io/problems/reverse-a-linked-list)

## Solution

**Language:** Python
**Pattern:** [[linked-list]]

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next

class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:

        ###
        ##  a -> b -> c -> d
        ##  temp = j.next
        #   j.next = a
        #   i = j
        #   j = temp
        # 

        if not head or not head.next:
            return head

        i, j = head, head.next
        i.next = None
        while j:
            temp = j.next
            j.next = i
            i = j
            j = temp
        return i  
        
```

## Complexity Analysis
*(Add Time/Space complexity here)*
