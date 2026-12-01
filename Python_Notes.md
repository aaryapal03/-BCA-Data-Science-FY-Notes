# Programming With Python

**Class:** F.Y.B.C.A (Data Science) | **Semester:** I

---

## Table of Contents

- [Unit I: Basics, Control Structures, String Handling](#unit-i-basics-control-structures-and-string-handling)
- [Unit II: Data Structures, Functions, Modules](#unit-ii-python-data-structures-functions-and-modules)
- [Unit III: File Handling, GUI (Tkinter), Exception Handling](#unit-iii-file-handling-gui-development-and-exception-handling)
- [Unit IV: OOP, Iterators and Generators, Comprehensions, Higher-Order Functions](#unit-iv-oop-iterators-generators-comprehensions-higher-order-functions)

---

# Unit I: Basics, Control Structures and String Handling

## 1.1 Overview

### What is Python?
Python is a **high-level, interpreted, general-purpose, object-oriented programming language** created by **Guido van Rossum** (first released in 1991). It is known for simple, readable, English-like syntax.

### Features of Python
- **Simple and easy to learn**: clean syntax, fewer lines of code.
- **Interpreted**: code is executed line by line, no separate compile step.
- **Dynamically typed**: no need to declare variable types.
- **Object-oriented**: supports classes, objects, inheritance, etc.
- **Free and open source**.
- **Portable / platform independent**: runs on Windows, Linux, macOS.
- **Large standard library** plus many third-party libraries (NumPy, Pandas, Matplotlib).
- **Extensible and embeddable**: can integrate with C/C++/Java.
- **High-level**: memory management is automatic (garbage collection).

### Installation of Python
1. Go to **python.org → Downloads** and download the latest Python 3 installer.
2. Run the installer and **tick "Add Python to PATH"**, then click *Install Now*.
3. Verify in Command Prompt / Terminal:
```
python --version
```
(You can also install an IDE such as IDLE, VS Code, or PyCharm.)

### Running a Python Program

**1. Interactive Mode**
- Type `python` in the terminal; the `>>>` prompt appears.
- Each statement is executed immediately. Good for quick testing.
```python
>>> print("Hello")
Hello
>>> 5 + 3
8
```

**2. Script Mode**
- Write code in a file with the `.py` extension (e.g., `hello.py`) and run it:
```
python hello.py
```
- Used for writing complete programs; code can be saved and reused.

| Interactive Mode | Script Mode |
|---|---|
| Line-by-line execution | Whole file executes |
| Code is not saved | Code is saved in `.py` file |
| Good for testing | Good for full programs |

### Variables
A **variable** is a named memory location used to store data. No declaration is needed; a variable is created when a value is assigned.
```python
x = 10
name = "Asha"
price = 99.5
a, b, c = 1, 2, 3        # multiple assignment
x = y = z = 0            # same value to many
```
**Rules for naming:**
- Must start with a letter or underscore (`_`), not a digit.
- Can contain letters, digits, underscore only.
- Case-sensitive (`age` and `Age` are different).
- Cannot be a keyword.

### Keywords
Reserved words with special meaning; they cannot be used as variable names. Python 3 has about **35 keywords**.
```python
import keyword
print(keyword.kwlist)
```
Examples: `if`, `else`, `elif`, `for`, `while`, `break`, `continue`, `def`, `class`, `return`, `import`, `try`, `except`, `finally`, `True`, `False`, `None`, `and`, `or`, `not`, `in`, `is`, `lambda`, `pass`, `yield`, `with`, `global`, `del`.

### Data Types
| Category | Type | Example |
|---|---|---|
| Numeric | `int` | `10` |
| Numeric | `float` | `3.14` |
| Numeric | `complex` | `2 + 3j` |
| Text | `str` | `"Hello"` |
| Boolean | `bool` | `True`, `False` |
| Sequence | `list`, `tuple`, `range` | `[1,2]`, `(1,2)` |
| Mapping | `dict` | `{"a": 1}` |
| Set | `set`, `frozenset` | `{1,2,3}` |
| None | `NoneType` | `None` |

Use `type()` to check the type:
```python
print(type(10))       # <class 'int'>
print(type(3.5))      # <class 'float'>
print(type("hi"))     # <class 'str'>
print(type(True))     # <class 'bool'>
```

### Type Conversion
Converting one data type into another.

**1. Implicit conversion** (done automatically by Python):
```python
a = 5       # int
b = 2.5     # float
c = a + b   # int is converted to float
print(c, type(c))   # 7.5 <class 'float'>
```

**2. Explicit conversion / type casting** (done by the programmer):
```python
int("25")      # 25
float("3.5")   # 3.5
str(100)       # '100'
bool(0)        # False
list("abc")    # ['a', 'b', 'c']
```

### Operators

**1. Arithmetic Operators**
| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `5 + 2 = 7` |
| `-` | Subtraction | `5 - 2 = 3` |
| `*` | Multiplication | `5 * 2 = 10` |
| `/` | Division (float) | `5 / 2 = 2.5` |
| `//` | Floor division | `5 // 2 = 2` |
| `%` | Modulus (remainder) | `5 % 2 = 1` |
| `**` | Exponent | `5 ** 2 = 25` |

**2. Relational (Comparison) Operators**: result is `True` or `False`.
`==`, `!=`, `>`, `<`, `>=`, `<=`

**3. Logical Operators**: `and`, `or`, `not`

**4. Assignment Operators**: `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`
```python
x = 10
x += 5     # x = x + 5  → 15
```

**5. Bitwise Operators** (work on bits)
| Operator | Meaning | Example (a=5, b=3) |
|---|---|---|
| `&` | AND | `5 & 3 = 1` |
| `\|` | OR | `5 \| 3 = 7` |
| `^` | XOR | `5 ^ 3 = 6` |
| `~` | NOT | `~5 = -6` |
| `<<` | Left shift | `5 << 1 = 10` |
| `>>` | Right shift | `5 >> 1 = 2` |

**6. Membership Operators**: `in`, `not in` (check presence in a sequence).
```python
"a" in "apple"        # True
3 not in [1, 2, 3]    # False
```

**7. Identity Operators**: `is`, `is not` (compare memory identity).

**Operator precedence (high → low):** `**` → `*`, `/`, `//`, `%` → `+`, `-` → comparison → `not` → `and` → `or`.

### Comments
- **Single-line:** starts with `#`
- **Multi-line / docstring:** enclosed in triple quotes `""" ... """`
```python
# This is a single-line comment
"""
This is a
multi-line comment
"""
```

### Input / Output Functions

**`print()`**: displays output.
```python
print("Hello", "World")             # Hello World
print("a", "b", sep="-")            # a-b
print("Hi", end=" ")                # no newline at the end
name = "Riya"
print("Name:", name)
print(f"My name is {name}")         # f-string
```

**`input()`**: reads input from the user **always as a string**.
```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))    # convert to int
print("Hello", name, "you are", age)
```

---

## 1.2 Control Structures

Control structures decide the **flow of execution** of a program. Python uses **indentation** (spaces) to define blocks.

### Conditional Statements: `if`, `else`, `elif`

**Simple if**
```python
age = 20
if age >= 18:
    print("Adult")
```

**if-else**
```python
num = 7
if num % 2 == 0:
    print("Even")
else:
    print("Odd")
```

**if-elif-else** (ladder)
```python
marks = 72
if marks >= 75:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
elif marks >= 40:
    print("Grade C")
else:
    print("Fail")
```

**Nested if:** an `if` inside another `if`.

### `for` Loop
Used to iterate over a sequence (list, string, range, etc.).
```python
for ch in "Hi":
    print(ch)

fruits = ["apple", "mango"]
for f in fruits:
    print(f)
```

**`for` loop using `range()`**
| Syntax | Meaning |
|---|---|
| `range(n)` | 0 to n-1 |
| `range(start, stop)` | start to stop-1 |
| `range(start, stop, step)` | with a step value |
```python
for i in range(5):          # 0 1 2 3 4
    print(i)

for i in range(1, 11, 2):   # 1 3 5 7 9
    print(i)

for i in range(10, 0, -1):  # 10 down to 1
    print(i)
```

### `while` Loop
Repeats **as long as the condition is True**.
```python
i = 1
while i <= 5:
    print(i)
    i += 1
```
> Make sure the condition becomes False eventually, otherwise you get an **infinite loop**.

### Loop Manipulation: `break`, `continue`, `else`, `pass`

- **`break`**: exits the loop immediately.
- **`continue`**: skips the current iteration and goes to the next one.
- **`else` with loops**: runs when the loop finishes **normally** (without `break`).
- **`pass`**: does nothing (placeholder).

```python
for i in range(1, 6):
    if i == 3:
        continue        # skips 3
    if i == 5:
        break           # stops at 5
    print(i)            # 1 2 4

for i in range(3):
    print(i)
else:
    print("Loop completed")   # runs, as no break happened
```

---

## 1.3 String Handling

### What is a String?
A **string** is a sequence of characters enclosed in single `' '`, double `" "`, or triple `''' '''` quotes.
```python
s1 = 'Hello'
s2 = "Python"
s3 = """Multi
line string"""
```

### String Characteristics
- **Immutable**: cannot be changed after creation (`s[0] = 'X'` gives an error).
- **Indexed**: each character has a position (index) starting from 0.
- **Iterable**: can be looped through character by character.

### Accessing String Elements

**Indexing**
```
 P   y   t   h   o   n
 0   1   2   3   4   5      (positive index)
-6  -5  -4  -3  -2  -1      (negative index)
```
```python
s = "Python"
print(s[0])     # P
print(s[-1])    # n
```

**Slicing**: `s[start:stop:step]` (stop is excluded)
```python
s = "Python"
print(s[0:3])     # Pyt
print(s[2:])      # thon
print(s[:4])      # Pyth
print(s[::2])     # Pto
print(s[::-1])    # nohtyP  (reverse)
```

**Looping through strings**
```python
for ch in "Python":
    print(ch)

for i in range(len("Hi")):
    print(i, "Hi"[i])
```

### Searching in a String
| Method | Description |
|---|---|
| `find(sub)` | Returns first index of `sub`, or **-1** if not found |
| `index(sub)` | Returns first index, raises **ValueError** if not found |
| `count(sub)` | Number of occurrences |
```python
s = "banana"
print(s.find("an"))      # 1
print(s.find("z"))       # -1
print(s.index("na"))     # 2
print(s.count("a"))      # 3
```

### String Methods
| Method | Purpose | Example → Result |
|---|---|---|
| `upper()` | All uppercase | `"abc".upper()` → `ABC` |
| `lower()` | All lowercase | `"ABC".lower()` → `abc` |
| `title()` | First letter of each word capital | `"hello world".title()` → `Hello World` |
| `swapcase()` | Swap upper ↔ lower | `"PyThon".swapcase()` → `pYtHON` |
| `capitalize()` | Only first character capital | `"hello world".capitalize()` → `Hello world` |
| `replace(old, new)` | Replace substring | `"cat".replace("c","b")` → `bat` |
| `split(sep)` | Split into a **list** | `"a,b,c".split(",")` → `['a','b','c']` |
| `join(iterable)` | Join list into a string | `"-".join(["a","b"])` → `a-b` |
| `startswith(x)` | True if starts with x | `"Python".startswith("Py")` → `True` |
| `endswith(x)` | True if ends with x | `"file.txt".endswith(".txt")` → `True` |
| `isalpha()` | True if all letters | `"abc".isalpha()` → `True` |
| `isdigit()` | True if all digits | `"123".isdigit()` → `True` |

> Since strings are immutable, these methods **return a new string**; the original is unchanged.

### String Comparison
Strings are compared **character by character using Unicode (ASCII) values**.
```python
"apple" == "apple"     # True
"apple" < "banana"     # True  ('a' < 'b')
"Zebra" < "apple"      # True  (uppercase has lower ASCII value)
```
Operators: `==`, `!=`, `<`, `>`, `<=`, `>=`

### String Operations
```python
# Concatenation (+)
"Hello" + " " + "World"     # Hello World

# Repetition (*)
"Hi" * 3                    # HiHiHi

# Membership testing (in, not in)
"Py" in "Python"            # True
"z" not in "Python"         # True
```

---

# Unit II: Python Data Structures, Functions and Modules

## 2.1 Lists and Tuples

## Lists

### Introduction to List
A **list** is an **ordered, mutable (changeable)** collection that can hold items of different types. Written in square brackets `[ ]`.

### List Characteristics
- **Ordered**: items keep their insertion order.
- **Mutable**: items can be changed, added, removed.
- **Allows duplicates**.
- **Indexed**: starting at 0.
- Can store **mixed data types** and even other lists.

### Creating a List
```python
a = [1, 2, 3]
b = ["apple", 10, 3.5, True]       # mixed
c = []                              # empty list
d = list((1, 2, 3))                 # using list()
e = list(range(5))                  # [0,1,2,3,4]
```

### Accessing and Updating Elements
```python
nums = [10, 20, 30, 40, 50]
print(nums[0])       # 10     (indexing)
print(nums[-1])      # 50
print(nums[1:4])     # [20, 30, 40]   (slicing)
nums[2] = 99         # update → [10, 20, 99, 40, 50]
```

**Nested List** (list inside a list)
```python
m = [[1, 2, 3], [4, 5, 6]]
print(m[1][2])       # 6
```

### Traversing a List
```python
for item in nums:
    print(item)

for i in range(len(nums)):
    print(i, nums[i])
```

### Deleting Elements
```python
a = [1, 2, 3, 4, 5]
del a[1]          # delete by index → [1,3,4,5]
a.remove(4)       # delete by value → [1,3,5]
a.pop()           # removes & returns last item → 5
a.pop(0)          # removes & returns item at index 0
del a             # deletes the entire list
```

### List Operations
```python
[1, 2] + [3, 4]      # [1,2,3,4]    concatenation
[1, 2] * 3           # [1,2,1,2,1,2]   repetition
3 in [1, 2, 3]       # True          membership
```

### Built-in List Functions
| Function | Description |
|---|---|
| `len(list)` | Number of items |
| `max(list)` | Largest item |
| `min(list)` | Smallest item |
| `sum(list)` | Sum of items (numbers) |
| `list.clear()` | Removes all items |

### List Methods
| Method | Description | Example |
|---|---|---|
| `append(x)` | Add item at the end | `a.append(5)` |
| `extend(iterable)` | Add all items of another list | `a.extend([6,7])` |
| `insert(i, x)` | Insert x at index i | `a.insert(1, 99)` |
| `remove(x)` | Remove first occurrence of x | `a.remove(3)` |
| `pop(i)` | Remove & return item at i (default last) | `a.pop()` |
| `index(x)` | Index of first occurrence | `a.index(20)` |
| `count(x)` | Number of occurrences | `a.count(2)` |
| `sort()` | Sort in place (ascending); `reverse=True` for descending | `a.sort()` |
| `reverse()` | Reverse the list in place | `a.reverse()` |

```python
a = [3, 1, 2]
a.append(4)         # [3,1,2,4]
a.sort()            # [1,2,3,4]
a.reverse()         # [4,3,2,1]
a.insert(1, 10)     # [4,10,3,2,1]
```

## Tuples

### Introduction to Tuples
A **tuple** is an **ordered, immutable** collection. Written in round brackets `( )`.

### Tuple Characteristics
- **Ordered** and **indexed**.
- **Immutable**: cannot add, change, or remove items after creation.
- **Allows duplicates** and mixed types.
- Faster and uses less memory than lists.

### Creating a Tuple
```python
t1 = (1, 2, 3)
t2 = 1, 2, 3                # without brackets
t3 = ("a",)                 # single-element tuple needs a comma!
t4 = ()                     # empty tuple
t5 = tuple([1, 2, 3])       # using tuple()
```

### Accessing Values in Tuples
```python
t = (10, 20, 30, 40, 50)
print(t[0])        # 10           indexing
print(t[-1])       # 50           negative indexing
print(t[1:4])      # (20,30,40)   slicing
```
**Nested tuples**
```python
n = ((1, 2), (3, 4))
print(n[1][0])     # 3
```

### Tuple Assignment, Packing and Unpacking
```python
# Packing: multiple values → one tuple
person = ("Ravi", 21, "Pune")

# Unpacking: tuple → separate variables
name, age, city = person

# Swapping using tuple assignment
a, b = 10, 20
a, b = b, a
```

### Tuples as Return Values
A function can return multiple values as a tuple.
```python
def min_max(lst):
    return min(lst), max(lst)

lo, hi = min_max([4, 9, 1])
print(lo, hi)      # 1 9
```

### Variable-Length Argument Tuples (`*args`)
`*args` collects any number of positional arguments into a **tuple**.
```python
def total(*nums):
    return sum(nums)

print(total(1, 2, 3, 4))   # 10
```

### Tuple Operations and Iteration
```python
(1, 2) + (3, 4)     # (1,2,3,4)
(1, 2) * 2          # (1,2,1,2)
2 in (1, 2, 3)      # True

for x in (10, 20, 30):
    print(x)
```

### Built-in Tuple Functions
| Function | Description |
|---|---|
| `len(t)` | Number of items |
| `max(t)` / `min(t)` | Largest / smallest |
| `t.count(x)` | Occurrences of x |
| `sum(t)` | Sum of items |
| `sorted(t)` | Returns a **sorted list** from tuple items |

### List vs Tuple
| List | Tuple |
|---|---|
| `[ ]` | `( )` |
| Mutable | Immutable |
| Slower | Faster |
| Many methods | Few methods |

---

## 2.2 Dictionary and Set

## Dictionary

### What is a Dictionary?
A **dictionary** stores data as **key : value pairs** inside curly braces `{ }`. Keys are used to access values.

### Properties of a Dictionary
- Stores **key-value pairs**.
- **Keys must be unique** and **immutable** (string, number, tuple).
- **Values** can be of any type and can repeat.
- **Mutable**: can be modified.
- **Ordered by insertion** (Python 3.7+).

### Creating a Dictionary
```python
student = {"name": "Asha", "age": 19, "city": "Mumbai"}
empty = {}
d = dict(a=1, b=2)
```

### Accessing Values
```python
print(student["name"])          # Asha
print(student.get("age"))       # 19
print(student.get("marks"))     # None  (no error)
print(student.get("marks", 0))  # 0     (default value)
```
> `student["marks"]` would raise a **KeyError** if the key does not exist.

### Updating a Dictionary
```python
student["age"] = 20             # update existing
student["marks"] = 85           # add new key
student.update({"city": "Pune", "grade": "A"})
```

### Deleting Elements
```python
del student["city"]        # delete a key
student.pop("age")         # remove key & return its value
student.clear()            # remove all items
del student                # delete the dictionary
```

### Dictionary Comprehension
```python
squares = {x: x**2 for x in range(1, 6)}
# {1:1, 2:4, 3:9, 4:16, 5:25}
```

### Built-in Dictionary Methods
| Method | Description |
|---|---|
| `clear()` | Removes all items |
| `copy()` | Returns a shallow copy |
| `get(key, default)` | Value for key (or default if missing) |
| `items()` | View of `(key, value)` pairs |
| `keys()` | View of all keys |
| `values()` | View of all values |
| `pop(key)` | Removes key and returns its value |
| `update(other)` | Adds/updates from another dict |

```python
d = {"a": 1, "b": 2}
for k, v in d.items():
    print(k, v)
print(list(d.keys()))     # ['a', 'b']
print(list(d.values()))   # [1, 2]
```

## Set

### What is a Set?
A **set** is an **unordered collection of unique elements**, written in `{ }`. Duplicates are automatically removed. Items are **not indexed**.

### Creating a Set
```python
s = {1, 2, 3, 3, 2}        # {1, 2, 3}
t = set([1, 2, 2, 3])      # using set()
e = set()                  # empty set ({} creates a dict!)
```

### Accessing Set Items
Sets have no index, so use a loop or membership test.
```python
for x in s:
    print(x)
print(2 in s)      # True
```

### Adding Items
```python
s.add(10)               # add one item
s.update([20, 30])      # add multiple items
```

### Removing Items
| Method | Description |
|---|---|
| `remove(x)` | Removes x; **error** if not found |
| `discard(x)` | Removes x; **no error** if not found |
| `pop()` | Removes an arbitrary item |
| `clear()` | Empties the set |

### Set Operations
```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

A | B     # union → {1,2,3,4,5,6}          A.union(B)
A & B     # intersection → {3,4}           A.intersection(B)
A - B     # difference → {1,2}             A.difference(B)
A ^ B     # symmetric difference → {1,2,5,6}   A.symmetric_difference(B)
```

| Operation | Meaning |
|---|---|
| Union | All items in A or B |
| Intersection | Items common to both |
| Difference | Items in A but not in B |
| Symmetric difference | Items in either, but not in both |

---

## 2.3 Functions and Modules

## Functions

### What is a Function?
A **function** is a named, reusable block of code that performs a specific task. It helps in **modularity, reusability, and readability**.

### Types of Functions
1. **Built-in functions**: already available (`print()`, `len()`, `max()`, `type()`).
2. **User-defined functions**: created by the programmer using `def`.
3. **Lambda (anonymous) functions**: single-expression functions (see Unit IV).
4. **Recursive functions**: functions that call themselves.

### Defining and Calling a Function
```python
def greet(name):            # defining
    print("Hello", name)

greet("Asha")               # calling
```
**Syntax:**
```
def function_name(parameters):
    statements
    return value
```

### `return` Statement
Sends a value back to the caller and ends the function.
```python
def add(a, b):
    return a + b

result = add(5, 3)    # 8
```

**Returning multiple values** (returned as a tuple)
```python
def calc(a, b):
    return a + b, a - b, a * b

s, d, p = calc(10, 5)
```

### Function Arguments

**1. Positional arguments**: matched **by position/order**.
```python
def info(name, age):
    print(name, age)
info("Ravi", 20)
```

**2. Keyword arguments**: matched **by name**, order does not matter.
```python
info(age=20, name="Ravi")
```

**3. Default arguments**: used if no value is passed.
```python
def greet(name="Guest"):
    print("Hello", name)
greet()          # Hello Guest
greet("Neha")    # Hello Neha
```

**4. Variable-length arguments**
```python
def show(*args):          # many positional → tuple
    print(args)

def details(**kwargs):    # many keyword → dictionary
    print(kwargs)

show(1, 2, 3)                    # (1, 2, 3)
details(name="Ravi", age=20)     # {'name': 'Ravi', 'age': 20}
```

### Recursive Functions
A function that **calls itself**. It must have a **base condition** to stop.
```python
def factorial(n):
    if n == 0 or n == 1:      # base case
        return 1
    return n * factorial(n - 1)   # recursive case

print(factorial(5))   # 120
```
```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

## Modules

### What is a Module?
A **module** is a file containing Python code (functions, variables, classes) that can be **imported and reused** in other programs. A module is saved with the `.py` extension.

### Ways to Import
```python
import math                    # import whole module
from math import sqrt, pi      # import specific items
import math as m               # alias
from math import *             # import everything (not recommended)
```

### Standard Library Modules

**`math`**
```python
import math
math.sqrt(16)      # 4.0
math.pow(2, 3)     # 8.0
math.ceil(4.2)     # 5
math.floor(4.8)    # 4
math.factorial(5)  # 120
math.pi            # 3.14159...
```

**`random`**
```python
import random
random.random()            # float between 0 and 1
random.randint(1, 10)      # integer from 1 to 10 (inclusive)
random.choice([1, 2, 3])   # random item from a sequence
random.shuffle(lst)        # shuffles a list in place
```

**`os`** (interact with the operating system)
```python
import os
os.getcwd()               # current working directory
os.listdir(".")           # list files in a folder
os.mkdir("newfolder")     # create a directory
os.rename("a.txt","b.txt")
os.remove("b.txt")        # delete a file
os.path.exists("file.txt")
```

### Creating Custom Modules
**Step 1:** Create a file `mymodule.py`
```python
# mymodule.py
def add(a, b):
    return a + b

def greet(name):
    return "Hello " + name

PI = 3.14
```
**Step 2:** Import it in another file in the **same folder**
```python
# main.py
import mymodule

print(mymodule.add(5, 3))
print(mymodule.greet("Asha"))
```
or
```python
from mymodule import add
print(add(2, 3))
```

---

# Unit III: File Handling, GUI Development and Exception Handling

## 3.1 File Handling

### Types of Files
1. **Text files**: store data as readable characters (`.txt`, `.csv`, `.py`).
2. **Binary files**: store data as bytes (images, audio, `.pkl`, `.exe`).

### Opening a Text File
```python
f = open("data.txt", "r")
```
Syntax: `open(filename, mode)`

### File Modes
| Mode | Meaning |
|---|---|
| `r` | Read (default). Error if file doesn't exist |
| `w` | Write. Creates file; **overwrites** existing content |
| `a` | Append. Adds at the end of the file |
| `r+` | Read and write |
| `w+` | Write and read (overwrites) |
| `a+` | Append and read |
| `rb`, `wb`, `ab` | Binary versions of read / write / append |

### Reading a File
```python
f = open("data.txt", "r")
print(f.read())          # reads the entire content
f.close()
```
| Method | Description |
|---|---|
| `read()` | Reads the whole file as one string (`read(n)` reads n characters) |
| `readline()` | Reads **one line** at a time |
| `readlines()` | Reads all lines and returns a **list** of lines |

```python
f = open("data.txt")
print(f.readline())      # first line
print(f.readlines())     # remaining lines as a list
f.close()
```

### Writing to a File
```python
f = open("data.txt", "w")
f.write("Hello\n")                       # writes a string
f.writelines(["Line 1\n", "Line 2\n"])   # writes a list of strings
f.close()
```
> `write()` and `writelines()` do **not** add a newline automatically; use `\n`.

### Closing a File
`close()` saves data and frees resources. The better way is the **`with` statement**, which closes the file automatically:
```python
with open("data.txt", "r") as f:
    content = f.read()
# file is closed automatically here
```

### Handling File Exceptions
```python
try:
    f = open("missing.txt", "r")
    print(f.read())
except FileNotFoundError:
    print("File does not exist")
except IOError:
    print("Error reading the file")
finally:
    print("Done")
```

### `seek()` and `tell()`
- **`tell()`**: returns the **current position** of the file pointer.
- **`seek(offset, whence)`**: moves the file pointer to a given position.
  (`whence`: 0 = start, 1 = current, 2 = end)
```python
f = open("data.txt", "r")
print(f.tell())      # 0
f.read(5)
print(f.tell())      # 5
f.seek(0)            # go back to the beginning
print(f.read())
f.close()
```
> **Note:** In **text mode**, `seek(offset, 1)` and `seek(offset, 2)` work only with `offset = 0` (e.g., `f.seek(0, 2)` jumps to the end). To use non-zero offsets from the current position or the end, open the file in **binary mode** (`"rb"`).

### The Pickle Module (Binary Files)
**Pickling** = converting a Python object into a byte stream (**serialization**).
**Unpickling** = converting bytes back into a Python object (**deserialization**).

```python
import pickle

data = {"name": "Asha", "marks": [80, 90, 85]}

# Using dumps() and loads()  (work with bytes in memory)
b = pickle.dumps(data)        # object → bytes
obj = pickle.loads(b)         # bytes → object

# Writing to a binary file
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)

# Reading from a binary file
with open("data.pkl", "rb") as f:
    result = pickle.load(f)
print(result)
```

---

## 3.2 GUI Programming Using Tkinter

**Tkinter** is Python's standard library for creating **Graphical User Interfaces (GUI)**.

### Basic Structure
```python
import tkinter as tk

root = tk.Tk()                 # create main window
root.title("My App")
root.geometry("300x200")       # width x height

label = tk.Label(root, text="Hello Tkinter")
label.pack()

root.mainloop()                # keeps the window running
```

### Layout Management
Used to position widgets in the window. **Do not mix `pack` and `grid` in the same container.**

| Manager | Description |
|---|---|
| `pack()` | Places widgets in blocks, one after another (top to bottom by default). Options: `side`, `fill`, `padx`, `pady` |
| `grid()` | Places widgets in **rows and columns** (table-like). Options: `row`, `column`, `padx`, `pady`, `sticky` |
| `place()` | Places widgets at **exact x, y coordinates**. Options: `x`, `y` |

```python
label.pack(side="top", pady=10)
button.grid(row=0, column=1)
entry.place(x=50, y=100)
```

### Common Widgets
| Widget | Purpose | Example |
|---|---|---|
| **Button** | Clickable button | `tk.Button(root, text="OK", command=func)` |
| **Entry** | Single-line text input | `e = tk.Entry(root)`; read with `e.get()` |
| **Frame** | Container to group widgets | `tk.Frame(root)` |
| **Label** | Displays text/image | `tk.Label(root, text="Name")` |
| **Listbox** | List of selectable items | `lb = tk.Listbox(root)`; `lb.insert(tk.END, "item")` |
| **Checkbutton** | Tick box (on/off) | `tk.Checkbutton(root, text="Agree", variable=var)` |
| **Radiobutton** | Choose one from many | `tk.Radiobutton(root, text="Male", variable=v, value=1)` |
| **Scrollbar** | Scrolls content of another widget | `tk.Scrollbar(root)` |
| **Menu** | Menu bar with options | `tk.Menu(root)` |
| **Progressbar** | Shows task progress (`ttk`) | `ttk.Progressbar(root, length=200)` |
| **Spinbox** | Number selector with up/down arrows | `tk.Spinbox(root, from_=0, to=10)` |
| **Scale** | Slider to pick a value | `tk.Scale(root, from_=0, to=100, orient="horizontal")` |
| **ComboBox** | Drop-down list (`ttk`) | `ttk.Combobox(root, values=["A","B"])` |

> `Progressbar` and `Combobox` are in the `tkinter.ttk` module: `from tkinter import ttk`.

### Example: Simple Form
```python
import tkinter as tk
from tkinter import ttk

def show():
    result.config(text="Hello, " + name_entry.get())

root = tk.Tk()
root.title("Greeting")

tk.Label(root, text="Name:").grid(row=0, column=0, padx=5, pady=5)
name_entry = tk.Entry(root)
name_entry.grid(row=0, column=1)

tk.Button(root, text="Submit", command=show).grid(row=1, column=0, columnspan=2)
result = tk.Label(root, text="")
result.grid(row=2, column=0, columnspan=2)

root.mainloop()
```

### Example: Checkbutton, Radiobutton, Combobox
```python
var = tk.IntVar()
tk.Checkbutton(root, text="Subscribe", variable=var).pack()

gender = tk.StringVar(value="M")
tk.Radiobutton(root, text="Male", variable=gender, value="M").pack()
tk.Radiobutton(root, text="Female", variable=gender, value="F").pack()

combo = ttk.Combobox(root, values=["Pune", "Mumbai", "Delhi"])
combo.pack()
```

### Example: Listbox with Scrollbar
```python
frame = tk.Frame(root)
frame.pack()
sb = tk.Scrollbar(frame)
sb.pack(side="right", fill="y")
lb = tk.Listbox(frame, yscrollcommand=sb.set)
for i in range(30):
    lb.insert(tk.END, "Item " + str(i))
lb.pack(side="left")
sb.config(command=lb.yview)
```

---

## 3.3 Exception Handling

### Types of Errors in Python
1. **Syntax errors**: mistakes in the structure of code (e.g., missing colon). Detected **before** running.
2. **Runtime errors (Exceptions)**: occur **while** the program runs (e.g., dividing by zero).
3. **Logical errors**: program runs but gives a **wrong output** (e.g., wrong formula).

An **exception** is an event that disrupts the normal flow of a program. Exception handling prevents the program from crashing.

### Common Built-in Exceptions
| Exception | When it occurs |
|---|---|
| `ZeroDivisionError` | Division by zero |
| `ValueError` | Right type, wrong value (`int("abc")`) |
| `TypeError` | Operation on wrong type (`"a" + 5`) |
| `NameError` | Variable not defined |
| `IndexError` | List index out of range |
| `KeyError` | Key not found in dictionary |
| `FileNotFoundError` | File does not exist |
| `ImportError` | Module cannot be imported |
| `AttributeError` | Attribute/method doesn't exist |
| `IndentationError` | Incorrect indentation |

### `try–except` Block
```python
try:
    a = int(input("Enter a number: "))
    print(10 / a)
except ZeroDivisionError:
    print("Cannot divide by zero")
```

### Multiple `except` Blocks
```python
try:
    a = int(input("Enter number: "))
    print(10 / a)
except ValueError:
    print("Please enter a valid number")
except ZeroDivisionError:
    print("Cannot divide by zero")
except Exception as e:
    print("Some other error:", e)
```

### `try–except–else` Block
`else` runs **only if no exception occurs**.
```python
try:
    n = int(input("Enter number: "))
except ValueError:
    print("Invalid input")
else:
    print("You entered", n)
```

### `try–except–finally` Block
`finally` **always runs**, whether an exception occurred or not (used for cleanup, such as closing files).
```python
try:
    f = open("data.txt")
    print(f.read())
except FileNotFoundError:
    print("File not found")
finally:
    print("Execution finished")
```

### `raise` Keyword
Used to **manually raise** an exception.
```python
age = -5
if age < 0:
    raise ValueError("Age cannot be negative")
```

### User-Defined Exceptions
Create a class that inherits from `Exception`.
```python
class NegativeNumberError(Exception):
    pass

def check(n):
    if n < 0:
        raise NegativeNumberError("Negative number not allowed")
    return n

try:
    check(-3)
except NegativeNumberError as e:
    print("Error:", e)
```

---

# Unit IV: OOP, Iterators, Generators, Comprehensions, Higher-Order Functions

## 4.1 Classes and Objects (OOP)

### Object-Oriented Programming (OOP)
A programming style that organizes code around **objects** (data + behaviour). Main concepts: **Class, Object, Inheritance, Polymorphism, Encapsulation** (and Abstraction).

### Creating Classes and Objects
- **Class**: a blueprint/template for creating objects.
- **Object**: an instance of a class.
```python
class Student:
    def __init__(self, name, marks):   # constructor
        self.name = name
        self.marks = marks

    def display(self):
        print("Name:", self.name, "Marks:", self.marks)

s1 = Student("Asha", 85)    # creating object
s1.display()
```

### The `__init__()` Method
A special method called the **constructor**. It runs **automatically** when an object is created and is used to initialize the object's attributes.

### The `self` Parameter
`self` refers to the **current object**. It must be the first parameter of every instance method and is used to access the object's attributes and methods.

### Class Properties and Methods
```python
class Employee:
    company = "TechCorp"            # class property (shared by all objects)

    def __init__(self, name, salary):
        self.name = name            # instance property (separate for each object)
        self.salary = salary

    def show(self):                 # instance method
        print(self.name, self.salary, Employee.company)

    @classmethod
    def change_company(cls, new):   # class method
        cls.company = new

    @staticmethod
    def info():                     # static method
        print("This is an Employee class")
```

### Inheritance
A class (**child / derived**) acquires properties and methods of another class (**parent / base**). Promotes **code reuse**.
```python
class Person:
    def __init__(self, name):
        self.name = name
    def show(self):
        print("Name:", self.name)

class Student(Person):                 # single inheritance
    def __init__(self, name, roll):
        super().__init__(name)         # call parent constructor
        self.roll = roll
```

**Types of inheritance**
| Type | Description |
|---|---|
| Single | One parent → one child |
| Multiple | Child has more than one parent |
| Multilevel | A → B → C (chain) |
| Hierarchical | One parent → many children |
| Hybrid | Combination of the above |

**Multilevel example**
```python
class Person:
    def __init__(self, name):
        self.name = name

class Employee(Person):
    def __init__(self, name, emp_id):
        super().__init__(name)
        self.emp_id = emp_id

class Manager(Employee):
    def __init__(self, name, emp_id, dept):
        super().__init__(name, emp_id)
        self.dept = dept
```

### Polymorphism
"Many forms": the **same method name** behaves differently for different classes.
```python
class Circle:
    def __init__(self, r):
        self.r = r
    def area(self):
        return 3.14 * self.r * self.r

class Rectangle:
    def __init__(self, l, b):
        self.l, self.b = l, b
    def area(self):
        return self.l * self.b

for shape in [Circle(5), Rectangle(4, 6)]:
    print(shape.area())          # same call, different behaviour
```
Also includes **method overriding**: a child class redefines a method of its parent.

### Encapsulation
**Wrapping data and methods together** in a class and **restricting direct access** to data (data hiding).

| Notation | Meaning |
|---|---|
| `name` | Public: accessible everywhere |
| `_name` | Protected: should be used only inside class/subclasses (convention) |
| `__name` | Private: name-mangled, not directly accessible from outside |

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance      # private

    def deposit(self, amt):
        self.__balance += amt

    def withdraw(self, amt):
        if amt <= self.__balance:
            self.__balance -= amt
        else:
            print("Insufficient balance")

    def get_balance(self):
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())     # 1500
# print(acc.__balance)       # AttributeError
```

---

## 4.2 Iterators and Generators

### Iterables and Iterators
- **Iterable**: an object that can be looped over (list, tuple, string, dict, set, range). It has an `__iter__()` method.
- **Iterator**: an object that produces items **one at a time**. It has `__iter__()` and `__next__()` methods and remembers its position.

```python
nums = [10, 20, 30]
it = iter(nums)         # get an iterator from an iterable
print(next(it))         # 10
print(next(it))         # 20
print(next(it))         # 30
# next(it) → StopIteration error (no more items)
```
> A `for` loop internally calls `iter()` and `next()` until `StopIteration`.

### Which to Use When?
| Situation | Use |
|---|---|
| Data is small and needs indexing / reuse many times | **List** (iterable) |
| Large or infinite data, want to save memory | **Iterator / Generator** |
| Need to process items one at a time, lazily | **Generator** |
| Need custom iteration logic in a class | **User-defined iterator** |

### The `zip()` Function
Combines multiple iterables **element by element** into tuples.
```python
names = ["Asha", "Ravi", "Neha"]
marks = [85, 70, 92]

for n, m in zip(names, marks):
    print(n, m)

print(list(zip(names, marks)))   # [('Asha',85), ('Ravi',70), ('Neha',92)]
print(dict(zip(names, marks)))   # {'Asha':85, 'Ravi':70, 'Neha':92}
```
(Stops at the shortest iterable.)

### Generators
A **generator** is a function that uses **`yield`** instead of `return`. It produces values **one at a time** and **pauses** between each, saving memory.
```python
def count_up(n):
    for i in range(1, n + 1):
        yield i

for x in count_up(5):
    print(x)          # 1 2 3 4 5

g = count_up(3)
print(next(g))        # 1
```

| `return` | `yield` |
|---|---|
| Ends the function | Pauses the function, resumes later |
| Returns one value | Produces a sequence of values |
| Uses more memory for large data | Memory efficient |

### Generator Expressions
Like list comprehension but with **round brackets**; creates a generator (lazy evaluation).
```python
gen = (x * x for x in range(5))
print(next(gen))      # 0
print(list(gen))      # [1, 4, 9, 16]

print(sum(x for x in range(10)))   # 45
```

### User-Defined Iterators
Create a class with `__iter__()` and `__next__()`.
```python
class CountDown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

for n in CountDown(5):
    print(n)          # 5 4 3 2 1
```

---

## 4.3 Comprehensions and Higher-Order Functions

## Comprehensions
A **short, readable way** to create a new collection from an existing iterable.

### List Comprehension
Syntax: `[expression for item in iterable if condition]`
```python
squares = [x**2 for x in range(1, 6)]            # [1,4,9,16,25]
evens   = [x for x in range(1, 11) if x % 2 == 0]  # [2,4,6,8,10]
upper   = [s.upper() for s in ["a", "b"]]        # ['A','B']
```

### Set Comprehension
Syntax: `{expression for item in iterable}`
```python
s = {x % 3 for x in range(10)}      # {0, 1, 2}  (duplicates removed)
```

### Dictionary Comprehension
Syntax: `{key: value for item in iterable}`
```python
d = {x: x**3 for x in range(1, 5)}   # {1:1, 2:8, 3:27, 4:64}
```

## Higher-Order Functions
A **higher-order function** is a function that **takes another function as an argument** or **returns a function**.

### Lambda Functions
A small **anonymous (nameless)** function with **one expression**.
Syntax: `lambda arguments: expression`
```python
square = lambda x: x * x
print(square(5))          # 25

add = lambda a, b: a + b
print(add(2, 3))          # 5
```

### `map()`
Applies a function to **every item** of an iterable and returns a map object.
Syntax: `map(function, iterable)`
```python
nums = [1, 2, 3, 4]
print(list(map(lambda x: x * x, nums)))     # [1, 4, 9, 16]
```

### `filter()`
Keeps only items for which the function returns **True**.
Syntax: `filter(function, iterable)`
```python
nums = [1, 2, 3, 4, 5, 6]
print(list(filter(lambda x: x % 2 == 0, nums)))   # [2, 4, 6]
```

### `reduce()`
Applies a function **cumulatively** to items, reducing them to a **single value**. It must be imported from `functools`.
Syntax: `reduce(function, iterable)`
```python
from functools import reduce

nums = [1, 2, 3, 4]
print(reduce(lambda a, b: a + b, nums))     # 10  (sum)
print(reduce(lambda a, b: a * b, nums))     # 24  (product)
```

### Using Lambda with `map()`, `filter()`, `reduce()` (Combined)
```python
from functools import reduce

nums = [1, 2, 3, 4, 5, 6]

evens   = list(filter(lambda x: x % 2 == 0, nums))   # [2, 4, 6]
squares = list(map(lambda x: x ** 2, evens))         # [4, 16, 36]
total   = reduce(lambda a, b: a + b, squares)        # 56
print(total)
```

| Function | Input → Output |
|---|---|
| `map()` | Transforms each item → same number of items |
| `filter()` | Selects items → fewer (or equal) items |
| `reduce()` | Combines all items → **single value** |
