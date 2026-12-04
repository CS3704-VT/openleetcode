# Valid Parentheses

Given a string `s` containing only the characters `(`, `)`, `{`, `}`, `[` and `]`, determine whether the string contains valid parentheses.

A string is considered valid if:
- Every opening bracket is closed by the same type of bracket.
- Opening brackets are closed in the correct order.
- Every closing bracket has a corresponding opening bracket.

Return `true` if the string is valid and `false` otherwise.
\
\
\
**Example 1:**

>**Input:** `s = "()"`
>**Output:** `true`

**Example 2:**

>**Input:** `s = "()[]{}"`
>**Output:** `true`

**Example 3:**

>**Input:** `s = "(]"`
>**Output:** `false`

**Example 4:**

>**Input:** `s = "([])"`
>**Output:** `true`

**Example 5:**

>**Input:** `s = "([)]"`
>**Output:** `false`


**Constraints:**

- `1 <= s.length <= 10^4`
- `s` consists only of the characters `()[]{}`.

