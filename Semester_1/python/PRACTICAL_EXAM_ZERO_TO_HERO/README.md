# Python Practical Exam — Zero to Hero

**Starting level:** Absolute beginner. Type every program yourself and run it.

## Study order

### 1. Python introduction and setup
- What Python is; interpreted, high-level, general-purpose language.
- Install/run Python, use VS Code, save a `.py` file.
- `print()`, comments, indentation and basic syntax.
```python
print("Hello, Python!")
# This is a comment
```

### 2. Variables and input/output
- Variables are names that refer to values; no type declaration needed.
- `input()` reads text; convert using `int()` or `float()`.
- Output with `print()`; separators and end parameter.
```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))
print("Name:", name)
print("Age:", age)
```

### 3. Data types and type conversion
- int, float, complex, str, bool, NoneType.
- `type()`, `isinstance()`, explicit conversion.
- Difference between a number and a numeric string.
```python
a = 10
b = 2.5
c = "10"
print(type(a), type(b), type(c))
print(int(c) + a)
```

### 4. Operators and expressions
- Arithmetic: `+`, `-`, `*`, `/`, `//`, `%`, `**`.
- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`.
- Logical: `and`, `or`, `not`; assignment and membership if taught.
- Operator precedence and expression output.

### 5. Conditional statements
- `if`, `elif`, `else`, nested conditions.
- Indentation defines the block.
- Practice: even/odd, positive/negative/zero, largest of three, grade.

### 6. Loops
- `for`, `while`, `range(start, stop, step)`.
- Nested loops; `break`, `continue`, `pass`.
- Predict output by tracing each iteration.
```python
for i in range(1, 6):
    print(i)

n = 5
while n > 0:
    print(n)
    n -= 1
```

### 7. Strings
- Indexing, slicing, length, concatenation and repetition.
- Common methods: `lower()`, `upper()`, `strip()`, `replace()`, `split()`, `find()`.
- String formatting: concatenation, `format()`, and f-strings if taught.
```python
name = "Divyansh"
print("Hello " + name)
print("Hello {}".format(name))
print(f"Hello {name}")
```

### 8. Functions
- Define with `def`; call using function name and parentheses.
- Parameters, arguments, return, default arguments.
- Local vs global variables; simple recursion if taught.
```python
def add(a, b):
    return a + b

answer = add(10, 20)
print("Sum:", answer)
```

### 9. Lists, tuples and dictionaries — syllabus check
These topics appeared in earlier practice, but the exam scope can vary. Do not spend your limited revision time here unless your teacher's practical list includes them. If included, revise creation, indexing/access, update, traversal and common methods.

### 10. File handling and JSON — only if taught for this practical
- `open()`, read/write modes, `with open(...)`, `read()`, `write()`.
- JSON: `json.load()` reads a JSON file; `json.dump()` writes one.
- `json.loads()` parses a string; `json.dumps()` creates a JSON string.
- For output labels without f-strings, use comma-separated print or `+` with `str()`.
```python
student_name = "Aman"
age = 18
print("The student name is", student_name)
print("The student age is " + str(age))
```

## Must-practice programs
1. Print name, branch and college.
2. Take two inputs and display sum, difference, product and division.
3. Convert Celsius to Fahrenheit.
4. Calculate area of a rectangle and circle.
5. Check even/odd and positive/negative.
6. Find the largest of three numbers.
7. Print multiplication table.
8. Find sum of first n natural numbers.
9. Calculate factorial using a loop.
10. Check prime number.
11. Reverse a string and check palindrome.
12. Count vowels in a string.
13. Write a function to calculate simple interest.
14. Predict output of nested loops.
15. Read a JSON student record if JSON is part of the practical syllabus.

## Viva quick questions
- What is Python? A high-level, interpreted programming language.
- What is a variable? A name used to refer to a value.
- What does input() return? A string.
- Why use int(input())? To convert entered text into an integer.
- What is indentation? Leading whitespace that defines code blocks.
- Difference between = and ==? Assignment vs comparison.
- Difference between / and //? True division vs floor division.
- What does range(1, 5) produce? 1, 2, 3, 4.
- What is a function? A reusable block defined with def.
- What does return do? Sends a result back to the caller.
- What is a module? A Python file containing reusable code.
- What is JSON? A text format for storing and exchanging structured data.

## Self-test checklist
- [ ] I can take input and convert its type.
- [ ] I can use if/elif/else correctly.
- [ ] I can write for and while loops.
- [ ] I can trace nested-loop output.
- [ ] I can write and call a function.
- [ ] I can explain each line of my practical code.
