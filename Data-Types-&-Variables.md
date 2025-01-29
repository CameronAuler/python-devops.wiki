# Numbers
### Integers
Includes whole numbers: positive, negative, zero, and no decimals. Python 3 has no explicit limit on the size of an integer (*apart from available memory*).
```
x = 10       # Integer
y = -5       # Negative Integer
z = 1000000  # Large Integer
print(type(x))  # Output: <class 'int'>
```

### Floats (Floating-point numbers)
Numbers with a decimal point or in exponential notation. Used for real numbers (*any number that can be found on the number line*).
```
a = 10.5    # Float
b = -3.14   # Negative Float
c = 1.2e3   # Scientific notation (1.2 × 10³)
print(type(a))  # Output: <class 'float'>
```

### Complex Numbers
A type of number that includes both real and imaginary parts. Written as a + bj, where j is the imaginary unit.
```
c1 = 3 + 4j
c2 = complex(2, -3)  # Using the complex() function
print(c1.real)  # Output: 3.0
print(c1.imag)  # Output: 4.0
```

# Strings
### String Definition
Sequences of characters enclosed in quotes (' ', " ", ''' ''', """ """).
```
s1 = "Hello, World!"   # Double quotes
s2 = 'Python is fun'   # Single quotes
s3 = '''Multiline
String'''              # Triple quotes for multi-line strings
```

### String Concatenation & Repetition
```
name = "Python"
print(name + " Rocks!")  # Concatenation
print(name * 3)          # Repetition
```
```
# Output:
Python Rocks!
PythonPythonPython
```

### String Indexding & Slicing
Strings are indexed, starting from 0 (left to right) and -1 (right to left). Slicing extracts a portion of a string.
```
text = "Python"

print(text[0])     # Output: 'P'
print(text[-1])    # Output: 'n' (last character)
print(text[0:3])   # Output: 'Pyt' (slicing from index 0 to 2)
```

### Common String Methods
```
s = "  Hello, Python!  "

print(s.lower())      # Convert to lowercase
print(s.upper())      # Convert to uppercase
print(s.strip())      # Remove leading/trailing spaces
print(s.replace("Python", "World"))  # Replace text
print(s.split(","))   # Split string into a list
```
# Output:
'  hello, python!  '
'  HELLO, PYTHON!  '
'Hello, Python!'
'  Hello, World!  '
['  Hello', ' Python!  ']
```

# Booleans and NoneType
### Boolean (`bool`)
Boolean values are `True` and `False` (capitalized in Python). Internally, `True` is `1`, and `False` is `0`.
```
a = True
b = False

print(a + 1)  # Output: 2 (True behaves as 1)
print(b * 5)  # Output: 0 (False behaves as 0)
```
### NoneType
`None` represents the absence of a value or a null value.


# Variables