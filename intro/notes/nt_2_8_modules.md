# Modules notes

You need to import a module to be able to use the functions inside of it

```python
import module_name
```

Then you can call the functions inside of it:

```python
module_name.function_name(argument1, argument2, etc)
```

## Example
```python
import math
print(math.sqrt(16))
```

If you instead import the stuff *inside* of the module like this:

```python
# Imports everything
from module_name import *
```

or like this: 

```python
# Imports one thing
from module_name import individual_thing
```

Then you can more simply call the functions (like the other built-in functions)

```python
function_name(argument1, argument2, etc)
```

## Example
```python
from math import sqrt
print(sqrt(16))
```

If the thing you're importing is too long or conflicts with a local variable, you can rename it when you import it like this:

```python
# Imports the module and renames it
import module_name as new_name

# Imports one thing and renames it
from module_name import individual_thing as new_name
```

## Example
```python
from math import sqrt as sr
print(sr(16))
```
