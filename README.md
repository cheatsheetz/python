# Python Cheat Sheet

Essential Python syntax, built-in functions, and common patterns for development.

---

## Table of Contents
- [Basic Syntax](#basic-syntax)
- [Data Types](#data-types)
- [Control Structures](#control-structures)
- [Functions](#functions)
- [Classes](#classes)
- [File Operations](#file-operations)
- [Error Handling](#error-handling)
- [Built-in Functions](#built-in-functions)
- [Standard Library](#standard-library)

---

## Basic Syntax

| Concept | Syntax | Example |
|---------|--------|---------|
| Variables | `variable = value` | `name = "Alice"` |
| Comments | `# comment` | `# This is a comment` |
| Multi-line comments | `"""comment"""` | `"""Multi-line comment"""` |
| Print | `print(value)` | `print("Hello World")` |
| Input | `input(prompt)` | `name = input("Name: ")` |
| String formatting | `f"text {variable}"` | `f"Hello {name}"` |
| Multiple assignment | `a, b = 1, 2` | `x, y = 10, 20` |

## Data Types

### Numbers
```python
# Integers
age = 25
count = -10

# Floats  
price = 19.99
pi = 3.14159

# Operations
result = 10 + 5    # Addition
result = 10 - 5    # Subtraction  
result = 10 * 5    # Multiplication
result = 10 / 5    # Division (float)
result = 10 // 3   # Floor division
result = 10 % 3    # Modulo
result = 10 ** 2   # Exponentiation
```

### Strings
```python
# Creation
name = "Alice"
message = 'Hello World'
multiline = """This is a
multi-line string"""

# Methods
text.upper()           # UPPERCASE
text.lower()           # lowercase  
text.strip()           # Remove whitespace
text.replace('old', 'new')  # Replace text
text.split(',')        # Split into list
''.join(list)          # Join list to string
len(text)              # String length
```

### Lists
```python
# Creation
fruits = ['apple', 'banana', 'orange']
numbers = [1, 2, 3, 4, 5]
mixed = [1, 'hello', 3.14, True]

# Operations
fruits.append('grape')      # Add to end
fruits.insert(0, 'kiwi')   # Insert at index
fruits.remove('banana')    # Remove by value
fruits.pop()               # Remove last
fruits.pop(0)              # Remove by index
fruits[0]                  # Access by index
fruits[-1]                 # Last element
fruits[1:3]                # Slice
len(fruits)                # Length
```

### Dictionaries
```python
# Creation
person = {'name': 'Alice', 'age': 30, 'city': 'NYC'}
person = dict(name='Alice', age=30, city='NYC')

# Operations
person['name']             # Get value
person['email'] = 'a@b.com'  # Set value
person.get('phone', 'N/A')    # Get with default
person.keys()                 # Get keys
person.values()               # Get values
person.items()                # Get key-value pairs
del person['age']             # Delete key
```

### Sets
```python
# Creation
colors = {'red', 'blue', 'green'}
numbers = set([1, 2, 3, 3, 4])  # Removes duplicates

# Operations
colors.add('yellow')           # Add element
colors.remove('blue')          # Remove element
colors.discard('purple')       # Remove if exists
colors.union(other_set)        # Union
colors.intersection(other_set) # Intersection
```

## Control Structures

### Conditionals
```python
# If statements
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")  
else:
    print("Child")

# Ternary operator
status = "Adult" if age >= 18 else "Minor"

# Multiple conditions
if age >= 18 and has_license:
    print("Can drive")

if age < 18 or not has_permission:
    print("Cannot enter")
```

### Loops
```python
# For loops
for i in range(5):          # 0 to 4
    print(i)

for i in range(1, 6):       # 1 to 5
    print(i)

for item in fruits:         # Iterate list
    print(item)

for key, value in person.items():  # Iterate dict
    print(f"{key}: {value}")

# While loops
count = 0
while count < 5:
    print(count)
    count += 1

# Loop control
for i in range(10):
    if i == 3:
        continue  # Skip iteration
    if i == 7:
        break     # Exit loop
    print(i)
```

## Functions

```python
# Basic function
def greet(name):
    return f"Hello, {name}!"

# Default parameters
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

# Multiple parameters
def add(a, b):
    return a + b

# Variable arguments
def sum_all(*args):
    return sum(args)

def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# Lambda functions
square = lambda x: x ** 2
add = lambda x, y: x + y

# Higher-order functions
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
```

## Classes

```python
# Basic class
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def introduce(self):
        return f"Hi, I'm {self.name}"
    
    def have_birthday(self):
        self.age += 1

# Inheritance
class Student(Person):
    def __init__(self, name, age, major):
        super().__init__(name, age)
        self.major = major
    
    def study(self):
        return f"{self.name} is studying {self.major}"

# Usage
person = Person("Alice", 30)
student = Student("Bob", 20, "Computer Science")
```

## File Operations

```python
# Reading files
with open('file.txt', 'r') as file:
    content = file.read()           # Read entire file
    lines = file.readlines()       # Read all lines
    line = file.readline()         # Read one line

# Writing files
with open('file.txt', 'w') as file:
    file.write("Hello World")      # Write string
    file.writelines(lines)         # Write list of strings

# Appending to files
with open('file.txt', 'a') as file:
    file.write("New line\n")

# File modes: 'r' (read), 'w' (write), 'a' (append), 'r+' (read/write)
```

## Error Handling

```python
# Try-except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
except Exception as e:
    print(f"Error: {e}")
finally:
    print("This always runs")

# Multiple exceptions
try:
    value = int(input("Enter number: "))
    result = 10 / value
except (ValueError, ZeroDivisionError) as e:
    print(f"Error: {e}")

# Raising exceptions
def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

## Built-in Functions

| Function | Description | Example |
|----------|-------------|---------|
| `len(obj)` | Length of object | `len([1, 2, 3])` |
| `type(obj)` | Object type | `type(42)` |
| `str(obj)` | Convert to string | `str(123)` |
| `int(obj)` | Convert to integer | `int("123")` |
| `float(obj)` | Convert to float | `float("3.14")` |
| `bool(obj)` | Convert to boolean | `bool(1)` |
| `abs(x)` | Absolute value | `abs(-5)` |
| `max(iterable)` | Maximum value | `max([1, 5, 3])` |
| `min(iterable)` | Minimum value | `min([1, 5, 3])` |
| `sum(iterable)` | Sum of values | `sum([1, 2, 3])` |
| `sorted(iterable)` | Sorted list | `sorted([3, 1, 2])` |
| `enumerate(iterable)` | Index and value | `enumerate(['a', 'b'])` |
| `zip(iter1, iter2)` | Combine iterables | `zip([1, 2], ['a', 'b'])` |
| `range(start, stop, step)` | Number sequence | `range(0, 10, 2)` |

## Standard Library

### datetime
```python
import datetime

now = datetime.datetime.now()
today = datetime.date.today()
time_obj = datetime.time(14, 30, 0)

# Formatting
now.strftime("%Y-%m-%d %H:%M:%S")
```

### os
```python
import os

os.getcwd()                    # Current directory
os.listdir('.')               # List directory contents
os.path.exists('file.txt')    # Check if file exists
os.path.join('path', 'file')  # Join paths
os.makedirs('new/directory')  # Create directories
```

### sys
```python
import sys

sys.argv          # Command line arguments
sys.exit()        # Exit program
sys.version       # Python version
```

### random
```python
import random

random.randint(1, 10)         # Random integer
random.choice(['a', 'b', 'c']) # Random choice
random.shuffle(my_list)       # Shuffle list in place
```

### json
```python
import json

# Convert to JSON
json_string = json.dumps({'name': 'Alice', 'age': 30})

# Parse JSON
data = json.loads('{"name": "Alice", "age": 30}')

# File operations
with open('data.json', 'w') as f:
    json.dump(data, f)

with open('data.json', 'r') as f:
    data = json.load(f)
```

### re (Regular Expressions)
```python
import re

# Search for pattern
match = re.search(r'\d+', 'Age: 25')
matches = re.findall(r'\d+', 'Ages: 25, 30, 35')

# Replace pattern
result = re.sub(r'\d+', 'X', 'Age: 25')

# Compile pattern for reuse
pattern = re.compile(r'\d+')
match = pattern.search('Age: 25')
```

---

## Resources
- [Python Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Package Index (PyPI)](https://pypi.org/)

---
*Originally compiled from various sources. Contributions welcome!*