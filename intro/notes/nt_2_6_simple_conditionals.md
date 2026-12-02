# Simple Conditionals

A boolean expression is a statement that evaluates to either `True` or `False`. These can be made with the numerical comparison operators:

| Comparison | Operator | Example | Result |
| :--- | :--- | :--- | :--- |
| Less than (strictly) | < | `2 < 9` | `True` |
| Less than or equal | <= | `2 <= 9` | `True` |
| Equal / the same as | == | `2 == 9` | `False` |
| Not equal / different | != | `2 != 9` | `True` |
| Greater than or equal | >= | `2 >= 9` | `False` |
| Greater than (strictly) | > | `2 > 9` | `False` |

Booleans can also be made with string comparisons:

| Comparison | Operator | Example | Result |
| :--- | :--- | :--- | :--- |
| Equal / the same as | `==` | `"apple" == "pear"` | `False` |
| Not equal / different | `!=` | `"apple" != "pear"` | `True` |
| Inside of | `in` | `"pl" in "apple"` | `True` |
| Not inside of | `not in` | `"blah" not in "apple"` | `True` |

Boolean expressions are used in conditionals to run or skip a chunk of code depending on whether it makes an expression that is `True` or `False`

```python
if boolean_expression:
    # code to run when the boolean_expression is True
else:
    # code to run when the boolean_expression is False
```