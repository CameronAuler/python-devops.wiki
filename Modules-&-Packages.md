# Importing Modules
A module is a Python file (`.py`) containing functions, classes, and variables, etc.

### Importing an Entire Module
Use the `import` statement to import a module.
```
import math

print(math.sqrt(16))  # Using the sqrt() function from the math module
```
```
# Output:
4.0
```

### Importing a Specific Function
You can import only the functions you need from a module. This will help reduce load time and improve code organization.
```
from math import sqrt, pi

print(sqrt(25))  # Using sqrt() directly
print(pi)        # Accessing the pi constant
```
```
# Output:
5.0
3.141592653589793
```

### Importing With Aliases
You can rename a module using `as` for convenience.
```
import numpy as np

array = np.array([1, 2, 3])
print(array)
```
```
# Output:
[1 2 3]
```

### Importing All Functions from a Module (⚠ Not Recommended)
❌ Not recommended because it can overwrite existing function names amongst other things.
```
from math import *
print(sin(0))
```
```
# Output:
0.0
```

# Creating & Using Packages
A package is a collection of modules organized into a directory. It must contain a special `__init__.py` file.

### Project File Structure
```
my_project/                  # Parent project directory
│── main.py                  # Main script (imports modules from mypackage)
│── mypackage/               # Package directory
│   │── __init__.py          # Required for package recognition
│   │── module1.py           # A sample module
│   │── module2.py           # Another module
│   ├── subpackage/          # A subpackage inside mypackage
│   │   │── __init__.py      # Required for subpackage recognition
│   │   │── module3.py       # Module inside the subpackage
│   │   │── module4.py
│── another_package/         # Another independent package
│   │── __init__.py
│   │── helper.py
```


### Creating a Package
1. Create a directory `mypackage/`.
2. Inside, create the following structure:
```
mypackage/
│── __init__.py   # Required for Python to recognize this as a package
│── module1.py    # A sample module
│── module2.py
```

### Add Functions to Modules

#### mypackage/`module1.py`:
```
def greet(name):
    return f"Hello, {name}!"
```

#### mypackage/'module2.py`:
```
def add(a, b):
    return a + b
```

#### mypackage/subpackage/'module3.py`:
```
def subtract(a, b):
    return a - b
```

#### another_package/`helper.py`:
```
def multiply(a, b):
    return a * b
```

### Importing a Package
Use `import` to access functions from the package.
```
import mypackage.module1
import mypackage.module2

print(mypackage.module1.greet("Alice"))
print(mypackage.module2.add(3, 5))
```
```
# Output:
Hello, Alice!
8
```

### Importing a Specific Function `from` a Package
```
from mypackage.module1 import greet
from mypackage.module2 import add

print(greet("Bob"))
print(add(10, 20))
```
```
# Output:
Hello, Bob!
30
```
