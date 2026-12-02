# Asking questions

We ask questions by using the built-in `input` function which will prompt the user for a response. The input function ***always*** returns a string. The response should *immediately* be stored in a variable so it will typically look like:

```python
variable_name = input("Some question?")
```

If we expect the user's response to be a number we need to turn it into a number using either the `int` or the `float` function (depending on whether we expect the number to have a fractional part or not)

```python
variable_name = int(input("Some number question?"))
```

The order of the `int` and `input` functions here is important!
