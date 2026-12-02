# Complex conditionals

We can combine simple conditions with different operators to make more complex conditions

| Descriptor | Operator | Example | Situation |
| :--- | :--- | :--- | :--- |
| both | `and` | `age >= 14 and age <= 17` | high school aged |
| either | `or` | `age < 6 or age >= 17` | school is not required (by law) |
| opposite | `not` | `not age < 18` | adult aged |

We can also put if-statements inside of other if-statements (or else statements) to essentially create these complex conditionals. These are called **nested conditionals**

If we have a bunch of different mutually exclusive conditions to check, we can use the if / elif / else combination to check them.

```python
if boolean_expression_1:
    # Code to run when boolean_expression_1 is True
elif boolean_expression_2:
    # Code to run when boolean_expression_1 is False
    # AND boolean_expression_2 is True
# you chain together as many elifs as needed before the else
else: # else must be the last thing in the sequence
    # Code to run only when ALL previous boolean_expressions are False
```

But order matters. You have to make sure that the previous conditions don't preclude the later ones. 