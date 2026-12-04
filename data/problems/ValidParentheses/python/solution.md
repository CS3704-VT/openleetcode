### Approach

Traverse through each character in input string. If open parentheses are present, append it to a stack. If closing parentheses, check that the same type opening parentheses is being pushed to the stack or not. Otherwise, return false. Then check if stack is empty which means every open parentheses has been closed.

### Implementation

```python
class Solution(object):
    def isValid(self, s):
        opcl = dict(('()', '[]', '{}'))
        stack = []
        for idx in s:

            if idx in '([{':
                stack.append(idx)

            elif len(stack) == 0 or idx != opcl[stack.pop()]:
                return False

        return len(stack) == 0
```
### Complexity Analysis

* Time complexity: **O(n)**.
* Space complexity: **O(n)**.