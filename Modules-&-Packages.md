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

### Project File Structure & Creating packages
In your projects root folder create a directory `mypackage/` and any other packages or sub-packages.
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
Use `import` to access functions from the package. For this example, the package is imported into `main.py`.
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

### Importing a Specific Function `from` a Package Module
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

### Importing Sub-package Modules
```
from mypackage.subpackage.module3 import subtract

print(subtract(10, 5))
```
```
# Output:
5
```

### Importing Packages in Nested Directories
If your script is in a deeper directory and you need to import a package from a higher level, use `sys.path` to adjust the import path.

#### Example
Assume `script.py` is inside another subdirectory (`my_project/scripts/script.py`), and you want to import `mypackage.module1`.
```
my_project/
│── main.py
│── mypackage/
│── another_package/
│── scripts/
│   │── script.py
```

#### `scripts/script.py`
```
import sys
import os

# Add the parent directory (my_project) to sys.path
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), "..")))

# Now you can import from mypackage
from mypackage.module1 import greet

print(greet("Charlie"))
```
```
# Output:
Hello, Charlie!
```