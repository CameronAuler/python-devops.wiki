<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Data Types &amp; Variables</h1>
<p>Python provides a variety of built-in data types for handling different kinds of information. This page covers the basics of numbers, strings, Booleans, the <code inline="">NoneType</code>, and how to perform type conversion (casting).</p>
<hr>
<h2>1. Variables in Python</h2>
<p>A <strong>variable</strong> is a named reference to a value in memory. Variables can store different data types, and you create a variable by assigning a value to a name:</p>
<pre><code class="language-python">my_variable = 10
another_variable = "Hello, Python!"
</code></pre>
<p>Key points about Python variables:</p>
<ul>
<li>No keyword (like <code inline="">int</code> or <code inline="">string</code>) is needed to declare a variable.</li>
<li>Variable names should be descriptive and follow <a href="https://peps.python.org/pep-0008/">PEP 8</a> style guidelines:
<ul>
<li>Use lowercase letters and underscores (e.g., <code inline="">my_variable</code>).</li>
<li>Avoid starting with digits or using special characters (except <code inline="">_</code>).</li>
</ul>
</li>
<li>Variables are dynamically typed, meaning the type is inferred at runtime.</li>
</ul>
<hr>
<h2>2. Number Types</h2>
<h3>2.1 Integers</h3>
<ul>
<li><strong>Integers</strong> in Python are whole numbers (positive, negative, or zero) without a fractional component.</li>
<li>Python 3 has no explicit limit on the size of an integer (apart from available memory).</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">my_int = 42
print(type(my_int))  # &lt;class 'int'&gt;

big_int = 999999999999999999999999
print(big_int)       # Arbitrarily large integer
</code></pre>
<h3>2.2 Floats</h3>
<ul>
<li><strong>Floats</strong> represent real numbers with decimal points.</li>
<li>Internally, floats are represented using double precision (64-bit).</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">my_float = 3.14
print(type(my_float))  # &lt;class 'float'&gt;

large_float = 1.2e3
print(large_float)      # 1200.0 (scientific notation)
</code></pre>
<h3>2.3 Complex Numbers</h3>
<ul>
<li>Python has built-in support for <strong>complex numbers</strong>.</li>
<li>A complex number has a real and imaginary part, denoted as <code inline="">a + bj</code>.</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">my_complex = 2 + 3j
print(type(my_complex))     # &lt;class 'complex'&gt;
print(my_complex.real)      # 2.0
print(my_complex.imag)      # 3.0
</code></pre>
<hr>
<h2>3. Strings</h2>
<p>A <strong>string</strong> is a sequence of characters. In Python, strings are immutable (cannot be changed after creation) but can be manipulated through various methods.</p>
<h3>3.1 Creating Strings</h3>
<ul>
<li>Single quotes or double quotes can be used interchangeably:
<pre><code class="language-python">my_string = "Hello"
another_string = 'World'
</code></pre>
</li>
<li>Triple quotes (<code inline="">"""</code>) allow multi-line strings:
<pre><code class="language-python">multi_line = """This is
a multi-line
string."""
</code></pre>
</li>
</ul>
<h3>3.2 String Manipulation</h3>
<ul>
<li><strong>Concatenation</strong>:
<pre><code class="language-python">greeting = "Hello, " + "World!"
</code></pre>
</li>
<li><strong>Repetition</strong>:
<pre><code class="language-python">repeated = "Hi! " * 3   # "Hi! Hi! Hi! "
</code></pre>
</li>
<li><strong>Indexing &amp; Slicing</strong>:
<pre><code class="language-python">s = "Python"
first_char = s[0]    # 'P'
substring = s[1:4]   # 'yth'
</code></pre>
</li>
<li><strong>String Methods</strong>:
<pre><code class="language-python">s = "python"
print(s.capitalize())  # "Python"
print(s.upper())       # "PYTHON"
print(s.lower())       # "python"
print(s.replace("y", "i"))  # "pithon"

text = "apple,banana,orange"
fruits = text.split(",")    # ["apple", "banana", "orange"]
</code></pre>
</li>
</ul>
<h3>3.3 Common String Methods</h3>

Method | Description | Example
-- | -- | --
len() | Returns the length of the string | len("Hello") → 5
.strip() | Removes leading and trailing whitespace | "  Hello ".strip() → "Hello"
.find(x) | Returns the index of the first occurrence of x | "Hello".find("l") → 2
.count(x) | Returns how many times x appears | "Hello".count("l") → 2
.startswith(x) | Checks if the string starts with substring x | "Hello".startswith("He") → True
.endswith(x) | Checks if the string ends with substring x | "Hello".endswith("lo") → True


<hr>
<h2>4. Booleans and NoneType</h2>
<h3>4.1 Booleans</h3>
<ul>
<li>A <strong>boolean</strong> in Python can be either <code inline="">True</code> or <code inline="">False</code>.</li>
<li>They often result from comparisons or logical operations.</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">is_active = True
is_ready = False
print(type(is_active))   # &lt;class 'bool'&gt;

result = 5 &gt; 3           # True
</code></pre>
<h3>4.2 NoneType</h3>
<ul>
<li><code inline="">None</code> represents the absence of a value, similar to <code inline="">null</code> in other languages.</li>
<li>Only one <code inline="">None</code> object exists in a Python runtime, making it a singleton.</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">my_var = None
print(my_var)        # None
print(type(my_var))  # &lt;class 'NoneType'&gt;
</code></pre>
<hr>
<h2>5. Type Conversion (Casting)</h2>
<p>Python allows you to <strong>convert</strong> data types (also known as casting).</p>
<h3>5.1 Converting to Integer</h3>
<pre><code class="language-python"># From float to int
float_value = 3.99
int_value = int(float_value)  # 3 (truncates towards zero)

# From string to int (if valid number)
str_num = "10"
int_num = int(str_num)        # 10
</code></pre>
<h3>5.2 Converting to Float</h3>
<pre><code class="language-python"># From int to float
x = 5
float_x = float(x)    # 5.0

# From string to float
str_float = "3.14"
num_float = float(str_float)  # 3.14
</code></pre>
<h3>5.3 Converting to String</h3>
<pre><code class="language-python"># From int or float to string
age = 30
age_str = str(age)           # "30"
pi = 3.14159
pi_str = str(pi)             # "3.14159"
</code></pre>
<h3>5.4 Converting to Boolean</h3>
<ul>
<li>Non-empty strings, non-zero numbers, and non-empty collections are generally <code inline="">True</code>.</li>
<li>Empty strings, zero, <code inline="">None</code>, and empty collections are <code inline="">False</code>.</li>
</ul>
<pre><code class="language-python">bool_value = bool(1)         # True
bool_value = bool(0)         # False
bool_value = bool("Hello")   # True
bool_value = bool("")        # False
bool_value = bool(None)      # False
</code></pre>
<hr>
<h2>Summary</h2>
<ul>
<li><strong>Variables</strong> are dynamically typed references to data.</li>
<li><strong>Numbers</strong> include integers, floats, and complex numbers.</li>
<li><strong>Strings</strong> are immutable sequences of characters with powerful manipulation methods.</li>
<li><strong>Booleans</strong> can be <code inline="">True</code> or <code inline="">False</code>, used in logical expressions.</li>
<li><strong>None</strong> represents the absence of a value.</li>
<li><strong>Type Conversion</strong> is straightforward via built-in functions like <code inline="">int()</code>, <code inline="">float()</code>, <code inline="">str()</code>, and <code inline="">bool()</code>.</li>
</ul>
<p>Understanding these data types and how to manipulate them is fundamental for any Python program.</p></body></html><!--EndFragment-->
</body>
</html># Data Types & Variables

Python provides a variety of built-in data types for handling different kinds of information. This page covers the basics of numbers, strings, Booleans, the `NoneType`, and how to perform type conversion (casting).

---

## 1. Variables in Python

A **variable** is a named reference to a value in memory. Variables can store different data types, and you create a variable by assigning a value to a name:

```python
my_variable = 10
another_variable = "Hello, Python!"
```

Key points about Python variables:
- No keyword (like `int` or `string`) is needed to declare a variable.
- Variable names should be descriptive and follow [[PEP 8](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/) style guidelines:
  - Use lowercase letters and underscores (e.g., `my_variable`).
  - Avoid starting with digits or using special characters (except `_`).
- Variables are dynamically typed, meaning the type is inferred at runtime.

---

## 2. Number Types

### 2.1 Integers

- **Integers** in Python are whole numbers (positive, negative, or zero) without a fractional component.
- Python 3 has no explicit limit on the size of an integer (apart from available memory).

Example:
```python
my_int = 42
print(type(my_int))  # <class 'int'>

big_int = 999999999999999999999999
print(big_int)       # Arbitrarily large integer
```

### 2.2 Floats

- **Floats** represent real numbers with decimal points.
- Internally, floats are represented using double precision (64-bit).

Example:
```python
my_float = 3.14
print(type(my_float))  # <class 'float'>

large_float = 1.2e3
print(large_float)      # 1200.0 (scientific notation)
```

### 2.3 Complex Numbers

- Python has built-in support for **complex numbers**.
- A complex number has a real and imaginary part, denoted as `a + bj`.

Example:
```python
my_complex = 2 + 3j
print(type(my_complex))     # <class 'complex'>
print(my_complex.real)      # 2.0
print(my_complex.imag)      # 3.0
```

---

## 3. Strings

A **string** is a sequence of characters. In Python, strings are immutable (cannot be changed after creation) but can be manipulated through various methods.

### 3.1 Creating Strings

- Single quotes or double quotes can be used interchangeably:
  ```python
  my_string = "Hello"
  another_string = 'World'
  ```
- Triple quotes (`"""`) allow multi-line strings:
  ```python
  multi_line = """This is
  a multi-line
  string."""
  ```

### 3.2 String Manipulation

- **Concatenation**:
  ```python
  greeting = "Hello, " + "World!"
  ```
- **Repetition**:
  ```python
  repeated = "Hi! " * 3   # "Hi! Hi! Hi! "
  ```
- **Indexing & Slicing**:
  ```python
  s = "Python"
  first_char = s[0]    # 'P'
  substring = s[1:4]   # 'yth'
  ```
- **String Methods**:
  ```python
  s = "python"
  print(s.capitalize())  # "Python"
  print(s.upper())       # "PYTHON"
  print(s.lower())       # "python"
  print(s.replace("y", "i"))  # "pithon"

  text = "apple,banana,orange"
  fruits = text.split(",")    # ["apple", "banana", "orange"]
  ```

### 3.3 Common String Methods

| Method        | Description                                          | Example                                      |
|---------------|------------------------------------------------------|----------------------------------------------|
| `len()`       | Returns the length of the string                     | `len("Hello")` → `5`                        |
| `.strip()`    | Removes leading and trailing whitespace              | `"  Hello ".strip()` → `"Hello"`            |
| `.find(x)`    | Returns the index of the first occurrence of `x`     | `"Hello".find("l")` → `2`                   |
| `.count(x)`   | Returns how many times `x` appears                   | `"Hello".count("l")` → `2`                  |
| `.startswith(x)` | Checks if the string starts with substring `x`   | `"Hello".startswith("He")` → `True`         |
| `.endswith(x)`   | Checks if the string ends with substring `x`     | `"Hello".endswith("lo")` → `True`           |

---

## 4. Booleans and NoneType

### 4.1 Booleans

- A **boolean** in Python can be either `True` or `False`.
- They often result from comparisons or logical operations.

Example:
```python
is_active = True
is_ready = False
print(type(is_active))   # <class 'bool'>

result = 5 > 3           # True
```

### 4.2 NoneType

- `None` represents the absence of a value, similar to `null` in other languages.
- Only one `None` object exists in a Python runtime, making it a singleton.

Example:
```python
my_var = None
print(my_var)        # None
print(type(my_var))  # <class 'NoneType'>
```

---

## 5. Type Conversion (Casting)

Python allows you to **convert** data types (also known as casting).

### 5.1 Converting to Integer

```python
# From float to int
float_value = 3.99
int_value = int(float_value)  # 3 (truncates towards zero)

# From string to int (if valid number)
str_num = "10"
int_num = int(str_num)        # 10
```

### 5.2 Converting to Float

```python
# From int to float
x = 5
float_x = float(x)    # 5.0

# From string to float
str_float = "3.14"
num_float = float(str_float)  # 3.14
```

### 5.3 Converting to String

```python
# From int or float to string
age = 30
age_str = str(age)           # "30"
pi = 3.14159
pi_str = str(pi)             # "3.14159"
```

### 5.4 Converting to Boolean

- Non-empty strings, non-zero numbers, and non-empty collections are generally `True`.
- Empty strings, zero, `None`, and empty collections are `False`.

```python
bool_value = bool(1)         # True
bool_value = bool(0)         # False
bool_value = bool("Hello")   # True
bool_value = bool("")        # False
bool_value = bool(None)      # False
```

---

## Summary

- **Variables** are dynamically typed references to data.
- **Numbers** include integers, floats, and complex numbers.
- **Strings** are immutable sequences of characters with powerful manipulation methods.
- **Booleans** can be `True` or `False`, used in logical expressions.
- **None** represents the absence of a value.
- **Type Conversion** is straightforward via built-in functions like `int()`, `float()`, `str()`, and `bool()`.

Understanding these data types and how to manipulate them is fundamental for any Python program.