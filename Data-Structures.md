# Lists
A list is a mutable, ordered collection that allows duplicate elements.

### List Definition
```
# Creating lists
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "apple", 3.14, True]

print(fruits)
```
```
# Output:
['apple', 'banana', 'cherry']
```

### Indexing & Slicing
```
fruits = ["apple", "banana", "cherry", "date"]

# Access elements by index
print(fruits[0])  # First element
print(fruits[-1]) # Last element

# Slice the list
print(fruits[1:3]) # Elements at index 1 to 2
print(fruits[:2])  # First two elements
print(fruits[2:])  # All elements from index 2
```
```
# Output:
apple
date
['banana', 'cherry']
['apple', 'banana']
['cherry', 'date']
```

### List Methods
```
fruits = ["apple", "banana", "cherry"]

# Add elements
fruits.append("date")     # Add an element to the end
fruits.insert(1, "orange")# Insert at a specific index

# Remove elements
fruits.remove("banana")   # Remove specific element
fruits.pop(2)             # Remove element at index 2
fruits.clear()            # Remove all elements

# Other operations
fruits = ["apple", "cherry", "apple"]
print(fruits.count("apple")) # Count occurrences
print(fruits.index("cherry"))# Find index of element
```
```
# Output:
2
1
```

# Tuples
A tuple is an immutable, ordered collection that allows duplicate elements.

### Tuple Definition
```
# Creating tuples
fruits = ("apple", "banana", "cherry")
numbers = (1, 2, 3, 4)

print(fruits)
```
```
# Output:
('apple', 'banana', 'cherry')
```

### Accessing Elements
```
# Indexing and slicing work similarly to lists
print(fruits[0])  # First element
print(fruits[-1]) # Last element
print(fruits[1:3])# Slicing
```
```
# Output:
apple
cherry
('banana', 'cherry')
```

### Immutability
Tuples cannot be modified after creation.
```
fruits[0] = "orange"  # Attempts to replace the first item of the tuple with "orange", Raises a TypeError
```

# Dictionaries
A dictionary is an unordered collection of key-value pairs, where keys are unique.

### Dictionary Definition
```
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}

print(person)
```
```
# Output:
{'name': 'Alice', 'age': 30, 'city': 'New York'}
```

### Accessing & Modifying
```
# Accessing values by key
print(person["name"])      # Access value
print(person.get("age"))   # Safe access (returns None if key doesn't exist)

# Modifying values
person["age"] = 31         # Update value
person["job"] = "Engineer" # Add new key-value pair
```
```
# Output:
Alice
30
```

### Dictionary Methods
```
# Removing elements
person.pop("age")          # Remove a key
person.popitem()           # Remove the last inserted key-value pair
del person["city"]         # Delete a key

# Other operations
print(person.keys())       # Get all keys
print(person.values())     # Get all values
print(person.items())      # Get all key-value pairs
```
```
# Output:
dict_keys(['name', 'job'])
dict_values(['Alice', 'Engineer'])
dict_items([('name', 'Alice'), ('job', 'Engineer')])
```

# Sets
A set is an unordered collection of unique elements.

### Set Definition
```
# Creating sets
fruits = {"apple", "banana", "cherry"}
numbers = set([1, 2, 3, 4, 4])  # Removes duplicates

print(fruits)
print(numbers)
```
```
# Output:
{'banana', 'cherry', 'apple'}
{1, 2, 3, 4}
```