# Python Semester 1 — Short Notes

> Quick revision notes based on the topics and learning material in this folder. Examples use Python 3.

## 0. Setup
- Install Python 3 and an editor such as VS Code.
- Check installation: `python --version` (or `py --version` on Windows).
- Run a file: `python filename.py`.
- Python is interpreted, high-level, general-purpose and dynamically typed.
- Indentation defines code blocks; normally use 4 spaces.

## 1. Introduction to Python
- A **program** is a set of instructions that solves a problem.
- Python syntax is readable; it supports procedural, object-oriented and functional programming.
- Comments: `# single-line comment`; docstrings: `"""description""" `.
- Output: `print("Hello")`.
- Python is case-sensitive: `name` and `Name` are different.

## 2. Variables
- A variable is a name referring to a value: `age = 17`.
- No type declaration is required; type is decided at runtime.
- Naming: start with a letter or underscore; may contain digits after the first character; no spaces; don't use keywords.
- Multiple assignment: `a, b = 2, 5`; swapping: `a, b = b, a`.
- Constants are conventionally written in uppercase: `PI = 3.14`.

## 3. Data Types and Type Casting
- Common types: `int`, `float`, `complex`, `str`, `bool`, `list`, `tuple`, `set`, `dict`, `NoneType`.
- Check type: `type(x)`; identity of object: `id(x)).
- Explicit conversion: `int("12")`, `float("2.5")`, `str(10)`, `bool(1)`.
- `input()` always returns a string; convert it before numeric calculations.
- Mutable examples: list, set, dictionary. Immutable examples: int, float, bool, string, tuple.

## 4. Arithmetic Operators
- `+` addition, `-` subtraction, `*` multiplication, `/` true division.
- `//` floor division, `%` remainder, `**` exponent.
- Example: `7 / 2 == 3.5`, `7 // 2 == 3`, `7 % 2 == 1`, `2 ** 3 == 8`.
- Assignment operators: `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`.
- Precedence (high to low, simplified): parentheses, exponent, unary, multiply/divide/floor-divide/modulo, add/subtract.

## 5. String Operations
- String is an immutable sequence of characters: `s = "Python"`.
- Indexing starts at 0; negative indexing starts from the end: `s[0]`, `s[-1]`.
- Slicing: `s[start:stop:step]`; stop index is excluded. Example: `s[1:4]`.
- Common methods: `lower()`, `upper()`, `title()`, `capitalize()`, `strip()`, `replace(old,new)`, `find()`, `count()`, `split()`, `join()`.
- Membership: `"Py" in s`; length: `len(s)`.
- Formatting: `f"Hello {name}"`. Escape sequences: `\n` newline, `\t` tab, `\\` backslash.

## 6. Boolean and Logical Expressions
- Boolean values: `True` and `False`.
- Comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`.
- Logical operators: `and` (both true), `or` (at least one true), `not` (reverses truth value).
- Membership: `in`, `not in`; identity: `is`, `is not`.
- `==` compares values; `is` checks whether two references point to the same object.
- Falsy values include `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`.

## 7. Input and Output
- `name = input("Name: ")` reads text from the user.
- Numeric input: `age = int(input("Age: "))`.
- `print(a, b, sep="-", end="!")` controls separator and ending.
- f-string example: `print(f"Hi {name}")`.
- Type conversion is important because `input()` returns `str`.

## 8. Conditional Statements
- Use conditions to select which block executes.
- Syntax:
  ```python
  if marks >= 90:
      grade = "A"
  elif marks >= 60:
      grade = "B"
  else:
      grade = "C"
  ```
- Nested `if`: an `if` statement inside another conditional.
- Indentation is mandatory; conditions evaluate to truth values.

## 9. Problem Solving Basics
- Understand the problem, identify inputs and expected outputs, then design steps.
- **IPO** = Input → Processing → Output.
- Algorithm: finite, ordered steps to solve a problem.
- Pseudocode: language-independent, informal description of an algorithm.
- Flowchart symbols: oval = Start/End; parallelogram = Input/Output; rectangle = Process; diamond = Decision; arrows = flow.
- Dry run/trace: manually follow values step by step to find mistakes.

## 10. For Loop
- Used to iterate over items in a sequence or iterable.
- Syntax: `for item in iterable:`.
- `range(stop)`, `range(start, stop)`, `range(start, stop, step)`; stop is excluded.
- Example: `for i in range(1, 5): print(i)` prints 1 to 4.
- Nested loops: one loop inside another; inner loop completes for each outer iteration.

## 11. While Loop
- Repeats while a condition remains true.
  ```python
  i = 1
  while i <= 3:
      print(i)
      i += 1
  ```
- Update the loop variable to avoid an unintended infinite loop.
- `for` is commonly used when iterating over a sequence/range; `while` when repetition depends on a condition.

## 12. Match-Case
- Python's structural pattern matching (Python 3.10+); useful for matching a value against cases.
  ```python
  match day:
      case 1:
          print("Monday")
      case 2:
          print("Tuesday")
      case _:
          print("Other day")
  ```
- `case _` is the default/wildcard case.
- Use `if` for general conditions and `match` when matching patterns/known alternatives.

## 13. break, continue, pass and loop-else
- `break`: immediately exits the nearest loop.
- `continue`: skips the rest of the current iteration and moves to the next.
- `pass`: does nothing; placeholder where a statement is syntactically required.
- Loop `else`: executes when the loop finishes normally, not when terminated by `break`.

## 14. Input Validation
- Validation checks whether entered data is acceptable before processing.
- Check type/format, range, empty input and allowed choices.
- Example:
  ```python
  age = int(input("Age: "))
  if 0 <= age <= 120:
      print("Valid")
  else:
      print("Invalid")
  ```
- Use `try/except` to handle conversion errors such as non-numeric text passed to `int()`.

## 15. Functions
- A function is a reusable block of code, defined using `def`.
  ```python
  def add(a, b):
      return a + b
  result = add(2, 3)
  ```
- Parameters appear in the definition; arguments are values passed during the call.
- `return` sends a result back; without it, a function returns `None`.
- Positional arguments use order; keyword arguments use parameter names.
- Default parameter: `def greet(name="Guest"):`.
- `*args` collects extra positional arguments into a tuple; `**kwargs` collects extra keyword arguments into a dictionary.
- A function call executes the function; defining it alone does not execute it.

## 16. Variable Scope and Lifetime
- Local variable: created inside a function; normally accessible only there.
- Global variable: defined at module level.
- `global x` allows reassignment of a global name inside a function.
- `nonlocal x` refers to a variable in the nearest enclosing (non-global) function scope.
- Scope determines where a name can be accessed; lifetime is how long its object/reference remains available.

## 17. Recursion
- Recursion occurs when a function calls itself.
- Every correct recursive solution needs:
  1. **Base case** — stopping condition.
  2. **Recursive case** — reduces the problem toward the base case.
- Example:
  ```python
  def factorial(n):
      if n <= 1:
          return 1
      return n * factorial(n - 1)
  ```
- Missing/incorrect base case can cause infinite recursion and a recursion-depth error.

## 18. Lambda Functions
- Lambda creates a small anonymous function containing one expression.
- Syntax: `lambda arguments: expression`.
- Example: `square = lambda x: x * x`; then `square(4)` gives 16.
- Commonly used for short functions passed to tools such as `sorted()`, `map()` and `filter()`.
- Use normal `def` for complex logic or multiple statements.

## 19. Modules and Imports
- A module is a Python file containing reusable code.
- Import whole module: `import math`; use `math.sqrt(25)`.
- Import selected name: `from math import pi`.
- Alias: `import numpy as np`.
- Standard library examples: `math`, `random`, `datetime`.
- `if __name__ == "__main__":` runs code only when the file is executed directly, not when imported.

## 20. Lists (reference topic)
- Ordered, mutable collection; allows duplicates: `nums = [10, 20, 20]`.
- Indexing/slicing work like strings.
- Methods: `append(x)`, `extend(iterable)`, `insert(i,x)`, `remove(x)`, `pop()`, `sort()`, `reverse()`, `index(x)`, `count(x)`, `clear()`.
- `len(nums)` gives length; `x in nums` checks membership.

## 21. Tuples (reference topic)
- Ordered, immutable collection; allows duplicates: `point = (2, 4)`.
- Single-item tuple needs comma: `(5,)`.
- Supports indexing, slicing, iteration and unpacking: `x, y = point`.
- Often used for fixed data; methods include `count()` and `index()`.

## 22. Sets (reference topic)
- Unordered collection of unique, hashable elements: `s = {1, 2, 3}`.
- Empty set: `set()` (not `{}`, which creates a dictionary).
- Methods: `add()`, `update()`, `remove()`, `discard()`, `pop()`, `clear()`.
- Operations: union `|`, intersection `&`, difference `-`, symmetric difference `^`.
- Sets remove duplicates and do not support indexing.

## 23. Dictionaries (reference topic)
- Mutable key-value mapping: `student = {"name": "Aman", "age": 18}`.
- Access: `student["name"]` or safe lookup `student.get("name")`.
- Add/update: `student["age"] = 19`; delete: `del student["age"]`.
- Methods: `keys()`, `values()`, `items()`, `get()`, `update()`, `pop()`, `clear()`.
- Keys must be unique and hashable; values can be of any type.

## Quick Exam Reminders
- `input()` returns a string.
- `=` assigns; `==` compares.
- `/` gives true division; `//` gives floor division.
- String and tuple are immutable; list, set and dictionary are mutable.
- `break` exits loop; `continue` skips one iteration; `pass` is a placeholder.
- In `range(start, stop)`, stop is excluded.
- Function parameters are in definition; arguments are supplied in call.
- Recursion must move toward a base case.
- `==` checks equality; `is` checks object identity.

---
**Study tip:** First revise topics 0–19 and practise the examples. Topics 20–23 are included as reference because they are present in the repository; check your faculty's current test syllabus before prioritising them.
