<!-- Complete subject notes copied from the repository's existing end-semester preparation guide. Preserve source coverage; use faculty's latest scope as final authority. -->

# PYTHON — END-SEMESTER EXAM PREPARATION NOTES
**Semester 1 | Concepts, exam answers, programs and practice questions**

**Coverage:** Introduction, variables, data types, operators, strings, Boolean logic, input/output, conditions, problem solving, loops, match-case, break/continue/pass, input validation, functions, scope, recursion, lambda, modules, lists, tuples, sets and dictionaries.

> These notes follow the topic folders in your Semester 1 Python repository. Check the final faculty syllabus and class announcements before the exam.

## How to prepare each topic
1. Memorise the definition and key points.
2. Understand the syntax and trace the example.
3. Write the program yourself without copying.
4. Practise output questions and variations.
5. Revise the question bank and model paper at the end.

---

## 1. Introduction to Python

**Definition:** Python is a high-level, interpreted, general-purpose programming language known for simple and readable syntax.

**Features**
- Easy to learn: syntax is clear and readable.
- Interpreted: source code is executed by the Python interpreter.
- High-level: many low-level details are handled automatically.
- Dynamically typed: a variable's type is determined at runtime.
- Object-oriented: supports classes and objects.
- Portable: programs can run on different operating systems with the required interpreter and libraries.
- Large standard library: provides reusable modules.

**Applications:** Web development, automation, data analysis, AI, machine learning, scientific computing and scripting.

**Script mode vs interactive mode**
| Script mode | Interactive mode |
|---|---|
| Code is saved in a .py file. | Commands are entered at the Python prompt. |
| Suitable for larger programs. | Useful for quick experiments. |
| Can be saved and run again. | Commands execute as entered. |

Example:
    print("Hello, Python!")
Output: Hello, Python!

**Likely questions**
- (2 marks) Define Python.
- (3 marks) Write any three features of Python.
- (5 marks) Explain Python and its major features with applications.

**Answer tip:** For 5 marks, write the definition, explain five features and mention applications.

---

## 2. Variables and identifiers

**Variable:** A variable is a name that refers to a value used by a program.

    name = "Aman"
    age = 18
    marks = 87.5

Python does not require a separate declaration of the variable's type.

**Identifier rules**
1. Must begin with a letter or underscore.
2. Cannot begin with a digit.
3. May contain letters, digits and underscores.
4. Cannot contain spaces or special symbols such as @ or $.
5. Cannot be a Python keyword.
6. Identifiers are case-sensitive: age and Age are different.

Valid: student_name, _count, marks2  
Invalid: 2marks, student name, class

**Multiple assignment and swapping**
    a, b, c = 10, 20, 30
    x = y = 5

    a = 10
    b = 20
    a, b = b, a
    print(a, b)
Output: 20 10

**Likely questions**
- Define variable and identifier.
- State five rules for naming identifiers.
- Identify valid and invalid identifiers: total, 2num, first_name, class, _value.
- Write a program to swap two numbers.

---

## 3. Data types and type casting

**Data type:** A data type specifies the kind of value a variable refers to and the operations that can be performed on it.

| Type | Meaning | Example |
|---|---|---|
| int | Integer | 25 |
| float | Decimal number | 3.14 |
| complex | Complex number | 2+3j |
| str | Text | "Python" |
| bool | Boolean | True, False |
| list | Ordered, mutable collection | [1, 2, 3] |
| tuple | Ordered, immutable collection | (1, 2, 3) |
| set | Collection of unique elements | {1, 2, 3} |
| dict | Key-value mapping | {"a": 1} |

Check type:
    x = 10
    print(type(x))
Output: <class 'int'>

**Type casting:** Conversion of a value from one data type to another.

    a = int("25")
    b = float("4.5")
    c = str(100)
    d = int(3.9)
    print(a, b, c, d)
Output: 25 4.5 100 3

Note: int(3.9) truncates the decimal part; it does not round to 4.

**Implicit vs explicit conversion**
| Implicit | Explicit |
|---|---|
| Performed automatically in supported operations. | Requested by programmer. |
| Example: 5 + 2.0 gives 7.0. | Example: int("5") gives 5. |

**Likely questions**
- Define data type and type casting.
- Differentiate implicit and explicit conversion.
- Find outputs of type(10/2), int(8.9) and float("12").
- Write a program to convert two numeric strings to integers and add them.

---

## 4. Operators

**Operator:** A symbol or keyword that performs an operation on one or more operands.

### Arithmetic operators
| Operator | Meaning | Example |
|---|---|---|
| + | Addition | 7 + 2 = 9 |
| - | Subtraction | 7 - 2 = 5 |
| * | Multiplication | 7 * 2 = 14 |
| / | True division | 7 / 2 = 3.5 |
| // | Floor division | 7 // 2 = 3 |
| % | Remainder | 7 % 2 = 1 |
| ** | Exponentiation | 2 ** 3 = 8 |

### Other operators
- Comparison: ==, !=, >, <, >=, <=. They return True or False.
- Logical: and, or, not.
- Assignment: =, +=, -=, *=, /=, //=, %=, **=.
- Membership: in, not in.
- Identity: is, is not. These check whether references point to the same object.

Example:
    x = 10
    x += 5
    print(x > 10 and x < 20)
Output: True

**Important differences**
- / performs true division; // performs floor division; % returns remainder.
- == compares values; = assigns a value.
- Use == for value equality. Do not use is as a replacement for ordinary value comparison.

**Likely questions**
- List and explain categories of Python operators.
- Differentiate /, // and %.
- Differentiate == and is.
- Evaluate: 2 + 3 * 4 ** 2.
- Find the output of a program using arithmetic and logical operators.

---

## 5. String operations

**String:** An immutable sequence of Unicode characters enclosed in single, double or triple quotes.

    s1 = 'Python'
    s2 = "Programming"
    s3 = """Multiple line
    string"""

### Indexing
Positive indexing starts at 0. Negative indexing starts at -1 from the end.

    s = "PYTHON"
    print(s[0])
    print(s[-1])
Output: P then N.

### Slicing
Syntax: string[start:stop:step]. Start is included and stop is excluded.

    s = "PYTHON"
    print(s[1:4])
    print(s[:3])
    print(s[::2])
    print(s[::-1])
Output: YTH, PYT, PTO, NOHTYP.

### Common string methods
| Method | Use |
|---|---|
| upper() | Converts to uppercase |
| lower() | Converts to lowercase |
| title() | Capitalizes each word |
| capitalize() | Capitalizes first character |
| strip() | Removes leading/trailing whitespace |
| replace(old, new) | Replaces a substring |
| split() | Splits into a list |
| find(sub) | Returns first index, or -1 |
| count(sub) | Counts occurrences |
| startswith(x) | Checks starting text |
| endswith(x) | Checks ending text |

**Immutability:** Individual characters of a string cannot be changed in place. Methods such as upper() return a new string.

**Program: count vowels**
    text = input("Enter a string: ")
    count = 0
    for ch in text.lower():
        if ch in "aeiou":
            count += 1
    print("Vowels:", count)
Example input: Education. Output: Vowels: 5.

**Program: palindrome check**
    text = input("Enter text: ")
    if text == text[::-1]:
        print("Palindrome")
    else:
        print("Not palindrome")
This checks exact characters, including spaces and letter case.

**Likely questions**
- Define string. Explain indexing and slicing.
- What is string immutability?
- Differentiate find() and index(): find returns -1 if absent; index raises ValueError.
- Write programs to count vowels and check palindrome.

---

## 6. Boolean values and logical expressions

A Boolean value is either True or False. The bool type represents truth values.

Common false values include False, None, numeric zero and empty strings/collections. Most other values are truthy.

    print(bool(0))
    print(bool(5))
    print(bool(""))
    print(bool("Hello"))
Output: False, True, False, True.

### Truth table
| A | B | A and B | A or B |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

not True is False; not False is True.

**Short-circuit evaluation**
- A and B: if A is false, Python does not need to evaluate B.
- A or B: if A is true, Python does not need to evaluate B.

**Likely questions**
- Define Boolean data type.
- Construct truth tables for AND, OR and NOT.
- Explain short-circuit evaluation.
- Evaluate: (5 > 2) and not (3 == 4). Answer: True.

---

## 7. Input and output

### print()
print() displays information.

    name = "Riya"
    age = 19
    print("Name:", name, "Age:", age)
    print("A", "B", "C", sep="-")
    print("Hello", end=" ")
    print("World")

Output:
    Name: Riya Age: 19
    A-B-C
    Hello World

- sep specifies the separator between values.
- end specifies what is printed at the end. Default is a newline.

### input()
input() reads user input and returns it as a string.

    name = input("Enter name: ")
    age = int(input("Enter age: "))
    print(name, age)

### f-strings
    name = "Aman"
    marks = 92
    print(f"{name} scored {marks} marks")
Output: Aman scored 92 marks.

**Likely questions**
- Explain input() and print().
- Why is type conversion often needed after input()?
- Explain sep and end.
- Write a program to input two numbers and display sum, difference, product and quotient.

---

## 8. Conditional statements

Conditional statements execute different blocks depending on whether a condition is true or false.

### if
    if condition:
        statements

### if-else
    if condition:
        statements_if_true
    else:
        statements_if_false

### if-elif-else
    if condition1:
        block1
    elif condition2:
        block2
    else:
        default_block

Python uses indentation to define blocks. A colon follows the condition.

**Nested if:** An if statement inside another if statement.

**Program: largest of three numbers**
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))
    c = int(input("Enter third number: "))

    if a >= b and a >= c:
        print("Largest:", a)
    elif b >= a and b >= c:
        print("Largest:", b)
    else:
        print("Largest:", c)

**Program: even or odd**
    n = int(input("Enter a number: "))
    if n % 2 == 0:
        print("Even")
    else:
        print("Odd")

**Likely questions**
- Explain if, if-else and if-elif-else with syntax.
- What is nested if?
- Write programs for leap year and grade calculation.
- Predict output of nested conditional statements.

---

## 9. Problem solving: IPO, algorithms, flowcharts and pseudocode

**Problem solving:** A systematic process of understanding a problem and developing steps to obtain a correct solution.

### IPO cycle
1. Input: data supplied to the program.
2. Process: operations performed on input.
3. Output: result produced.

Example: Add two numbers. Input two values; process their sum; output the sum.

### Algorithm
An algorithm is a finite, ordered set of clear steps used to solve a problem.

Characteristics: input, output, definiteness (clear steps), finiteness (must terminate) and effectiveness (steps are practical).

### Flowchart
A flowchart is a graphical representation of an algorithm using standard symbols.

| Symbol | Purpose |
|---|---|
| Oval | Start/Stop |
| Rectangle | Process/calculation |
| Parallelogram | Input/Output |
| Diamond | Decision |
| Arrow | Flow direction |

### Pseudocode
Pseudocode is an informal, language-independent way of writing algorithm steps.

Example: even or odd
    START
    INPUT number
    IF number MOD 2 = 0
        DISPLAY "Even"
    ELSE
        DISPLAY "Odd"
    END IF
    STOP

**Likely questions**
- Define algorithm and write its characteristics.
- Explain IPO with an example.
- Explain common flowchart symbols.
- Differentiate algorithm, flowchart and pseudocode.
- Write an algorithm and pseudocode to find the largest of two numbers.

---

## 10. for loop

A for loop repeats a block for each item in an iterable sequence.

Syntax:
    for variable in sequence:
        statements

### range()
range(stop), range(start, stop), range(start, stop, step). Stop is excluded.

    for i in range(1, 5):
        print(i)
Output: 1, 2, 3, 4 (each on a separate line).

**Program: sum of first n natural numbers**
    n = int(input("Enter n: "))
    total = 0
    for i in range(1, n + 1):
        total += i
    print("Sum:", total)

**Program: multiplication table**
    n = int(input("Enter number: "))
    for i in range(1, 11):
        print(n, "x", i, "=", n * i)

**Nested loops:** A loop inside another loop. For each outer-loop iteration, the inner loop completes its iterations unless control flow changes.

**Likely questions**
- Define for loop and explain syntax.
- Explain range() with examples.
- Differentiate for and while.
- Write programs for factorial, multiplication table and sum of natural numbers.
- Predict output of nested loops.

---

## 11. while loop

A while loop repeatedly executes a block as long as its condition remains true.

Syntax:
    while condition:
        statements
        update

**Program: print 1 to 5**
    i = 1
    while i <= 5:
        print(i)
        i += 1

**Program: factorial**
    n = int(input("Enter a non-negative number: "))
    fact = 1
    i = 1
    while i <= n:
        fact *= i
        i += 1
    print("Factorial:", fact)

**Infinite loop:** A loop that never terminates. It can occur when the condition never becomes false, often because the loop variable is not updated.

**Likely questions**
- Define while loop with syntax.
- Differentiate for and while.
- What is an infinite loop and how can it be avoided?
- Write programs to reverse digits and calculate factorial.

---

## 12. match-case statement

The match-case statement selects a block by matching a value against patterns. It is available in Python 3.10 and later.

Syntax:
    match expression:
        case pattern1:
            statements
        case pattern2:
            statements
        case _:
            default_statements

The underscore _ is the wildcard/default case.

Example:
    choice = int(input("Enter 1 for Add, 2 for Subtract: "))
    a = 10
    b = 5
    match choice:
        case 1:
            print(a + b)
        case 2:
            print(a - b)
        case _:
            print("Invalid choice")

**Likely questions**
- What is match-case? In which Python version was it introduced?
- Explain the wildcard pattern _.
- Differentiate match-case and if-elif-else.
- Write a menu-driven calculator using match-case.

---

## 13. break, continue, pass and loop-else

- break: terminates the nearest enclosing loop immediately.
- continue: skips the remaining statements in the current iteration and moves to the next iteration.
- pass: a null statement; it performs no action and is used as a placeholder.
- Loop else: executes when the loop finishes normally, not when terminated by break.

| Keyword | Purpose |
|---|---|
| break | Exits the loop |
| continue | Skips current iteration |
| pass | Does nothing; placeholder |

Example:
    for i in range(1, 6):
        if i == 3:
            continue
        if i == 5:
            break
        print(i)
    else:
        print("Completed")
Output:
    1
    2
    4
The loop else does not run because the loop ended through break.

**Likely questions**
- Explain break, continue and pass with examples.
- Differentiate break and continue.
- Explain loop-else with an example.
- Predict output of a loop containing break and continue.

---

## 14. Input validation and exception handling

**Input validation:** Checking whether user-provided data meets required conditions before using it.

    age = int(input("Enter age: "))
    if age >= 0:
        print("Valid age")
    else:
        print("Invalid age")

**Exception:** An error event during program execution that disrupts normal flow.

### try-except
    try:
        number = int(input("Enter an integer: "))
        print(number)
    except ValueError:
        print("Please enter a valid integer")

### try-except-else-finally
- try: contains code that may raise an exception.
- except: handles a matching exception.
- else: executes if no exception occurs in try.
- finally: executes whether an exception occurred or not.

Example:
    try:
        a = int(input("Enter numerator: "))
        b = int(input("Enter denominator: "))
        result = a / b
    except ValueError:
        print("Enter integers only")
    except ZeroDivisionError:
        print("Cannot divide by zero")
    else:
        print("Result:", result)
    finally:
        print("Program finished")

**Likely questions**
- Define input validation and explain its importance.
- What is an exception?
- Explain try, except, else and finally.
- Write a program to handle invalid input and division by zero.

---

## 15. Functions

**Definition:** A function is a reusable block of code designed to perform a particular task. It executes when called.

### Defining and calling
    def greet():
        print("Hello!")

    greet()

**Parameters and arguments**
- Parameter: variable listed in the function definition.
- Argument: actual value passed during the function call.

### return
return sends a result back to the caller and ends that function call.

    def add(a, b):
        return a + b

    answer = add(4, 6)
    print(answer)
Output: 10.

### Types of arguments
1. Positional: matched by position.
2. Keyword: passed using parameter names.
3. Default: parameter has a default value.
4. Variable-length: accepts a variable number using *args or **kwargs.

    def greet(name, message="Welcome"):
        print(message, name)

    greet("Aman")
    greet(name="Riya", message="Hello")

### *args and **kwargs
- *args collects extra positional arguments into a tuple.
- **kwargs collects extra keyword arguments into a dictionary.

    def show(*args, **kwargs):
        print(args)
        print(kwargs)

    show(10, 20, name="Aman", city="Jodhpur")

### return vs print
| return | print |
|---|---|
| Sends a value back to caller. | Displays a value on screen. |
| Value can be stored or reused. | Display alone does not return that displayed value. |
| Ends current function call. | Does not by itself end a function. |

**Program: prime check using function**
    def is_prime(n):
        if n < 2:
            return False
        for i in range(2, int(n ** 0.5) + 1):
            if n % i == 0:
                return False
        return True

    number = int(input("Enter number: "))
    if is_prime(number):
        print("Prime")
    else:
        print("Not prime")

**Likely questions**
- Define function and explain its advantages.
- Differentiate parameter and argument.
- Explain positional, keyword and default arguments.
- Explain *args and **kwargs.
- Differentiate print and return.
- Write functions for factorial, prime checking and largest of two numbers.

---

## 16. Variable scope

Scope is the region of a program in which a variable can be accessed.

- Local variable: created inside a function and normally accessible only within that function.
- Global variable: defined at module level and accessible throughout the module, subject to scope rules.
- global keyword: allows a function to rebind a module-level variable.
- nonlocal keyword: refers to a variable in the nearest enclosing function scope, not the global scope.

Example:
    count = 0
    def update():
        global count
        count = count + 1
    update()
    print(count)
Output: 1.

**Likely questions**
- Define scope.
- Differentiate local and global variables.
- Explain global and nonlocal with examples.
- Predict output of a program containing local and global variables.

---

## 17. Recursion

**Definition:** Recursion is a technique in which a function calls itself to solve a smaller version of a problem.

Two essential parts:
1. Base case: stops further recursive calls.
2. Recursive case: calls the function with a smaller or simpler input.

**Program: factorial using recursion**
    def factorial(n):
        if n == 0 or n == 1:
            return 1
        return n * factorial(n - 1)

    print(factorial(5))
Output: 120.

**Program: sum of first n natural numbers**
    def natural_sum(n):
        if n <= 0:
            return 0
        return n + natural_sum(n - 1)
    print(natural_sum(5))
Output: 15.

**Advantages and limitations**
- Can make tree traversal and divide-and-conquer easier to express.
- Uses function-call stack memory.
- Missing or incorrect base cases can cause RecursionError.

### Recursion vs iteration
| Recursion | Iteration |
|---|---|
| Function calls itself. | Uses loops such as for/while. |
| Needs a base case. | Needs a loop termination condition. |
| Uses function-call stack. | Usually avoids repeated recursive calls. |

**Likely questions**
- Define recursion. Explain base and recursive cases.
- Write recursive factorial or sum program.
- Differentiate recursion and iteration.
- What happens if a recursive function has no proper base case?

---

## 18. Lambda functions

**Definition:** A lambda function is a small anonymous function created using the lambda keyword. It contains a single expression.

Syntax:
    lambda arguments: expression

Example:
    square = lambda x: x * x
    print(square(5))
Output: 25.

Multiple arguments:
    add = lambda a, b: a + b
    print(add(3, 4))
Output: 7.

| Lambda | Normal function |
|---|---|
| Created with lambda. | Defined with def. |
| Contains one expression. | Can contain multiple statements. |
| Often used for short operations. | Suitable for larger reusable logic. |

**Likely questions**
- Define lambda and write syntax.
- Differentiate lambda and normal functions.
- Write lambda functions for square and sum of two numbers.

---

## 19. Modules and imports

**Module:** A Python file containing definitions and statements, such as functions, variables and classes, that can be imported and reused.

Import methods:
    import math
    print(math.sqrt(25))

    from math import pi
    print(pi)

    import math as m
    print(m.factorial(5))

Common modules:
- math: mathematical functions.
- random: pseudo-random values.
- datetime: date and time operations.

Common math functions: math.sqrt(x), math.factorial(x), math.ceil(x), math.floor(x), math.pow(x, y).

**Advantages:** code reuse, better organization, easier maintenance and access to tested functionality.

**Likely questions**
- Define module and state its advantages.
- Explain different ways to import a module.
- Write a program using math module for square root and factorial.
- Differentiate import math and from math import sqrt.

---

## 20. Lists

**Definition:** A list is an ordered, mutable collection that can store elements of different data types. Lists allow duplicate values.

Creating lists:
    numbers = [10, 20, 30]
    mixed = [10, "Python", 2.5, True]
    empty = []

Accessing and modifying:
    a = [10, 20, 30]
    print(a[0])
    a[1] = 99
    print(a)
Output: 10 then [10, 99, 30].

### Common list methods
| Method | Purpose |
|---|---|
| append(x) | Adds x at the end |
| extend(iterable) | Adds all items from iterable |
| insert(i, x) | Inserts x at index i |
| remove(x) | Removes first matching x |
| pop([i]) | Removes and returns item; last by default |
| clear() | Removes all items |
| index(x) | Returns index of first match |
| count(x) | Counts occurrences |
| sort() | Sorts list in place |
| reverse() | Reverses list in place |
| copy() | Creates a shallow copy |

### Slicing
    a = [10, 20, 30, 40, 50]
    print(a[1:4])
    print(a[::-1])
Output: [20, 30, 40] and [50, 40, 30, 20, 10].

### List comprehension
A concise way to create a list.
    squares = [x * x for x in range(1, 6)]
    print(squares)
Output: [1, 4, 9, 16, 25].

### Program: sum and average
    numbers = [10, 20, 30, 40]
    total = sum(numbers)
    average = total / len(numbers)
    print("Sum:", total)
    print("Average:", average)

### Program: largest element without max()
    numbers = [12, 5, 28, 9]
    largest = numbers[0]
    for n in numbers:
        if n > largest:
            largest = n
    print(largest)
Output: 28.

**Likely questions**
- Define list and explain its characteristics.
- Explain any five list methods with examples.
- Explain indexing, slicing and list comprehension.
- Differentiate append() and extend().
- Write programs for sum, average, largest, smallest and searching an element.

---

## 21. Tuples

**Definition:** A tuple is an ordered, immutable collection that can contain different data types and duplicate values.

Creating tuples:
    t = (10, 20, 30)
    single = (5,)   # comma is necessary
    empty = ()

Parentheses are commonly used, but commas define a tuple.

Accessing and slicing:
    t = (10, 20, 30, 40)
    print(t[1])
    print(t[1:3])
Output: 20 and (20, 30).

Methods:
- count(x): number of occurrences.
- index(x): index of first occurrence.

Tuples do not provide list methods such as append() or remove() because they are immutable.

### Packing and unpacking
    student = ("Aman", 18, 90)
    name, age, marks = student
    print(name, age, marks)

### List vs tuple
| List | Tuple |
|---|---|
| Mutable | Immutable |
| Uses square brackets [] | Commonly uses parentheses () |
| More modification methods | Fewer methods |
| Suitable for changeable collections | Suitable for fixed collections |

**Likely questions**
- Define tuple and explain features.
- Explain tuple packing and unpacking.
- Why is a single-element tuple written as (5,)?
- Differentiate list and tuple.
- Write a program to find maximum value in a tuple.

---

## 22. Sets

**Definition:** A set is an unordered, mutable collection of unique hashable elements. Duplicate elements are removed automatically.

Creating sets:
    s = {1, 2, 3}
    empty_set = set()  # {} creates an empty dictionary

### Common methods
| Method | Purpose |
|---|---|
| add(x) | Adds one element |
| update(iterable) | Adds multiple elements |
| remove(x) | Removes x; raises KeyError if absent |
| discard(x) | Removes x if present; no error if absent |
| pop() | Removes and returns an arbitrary element |
| clear() | Removes all elements |

### Set operations
Let A = {1, 2, 3} and B = {3, 4, 5}.

| Operation | Symbol/method | Result |
|---|---|---|
| Union | A | B or A.union(B) | {1, 2, 3, 4, 5} |
| Intersection | A & B or A.intersection(B) | {3} |
| Difference | A - B | {1, 2} |
| Symmetric difference | A ^ B | {1, 2, 4, 5} |

Program: remove duplicates:
    numbers = [1, 2, 2, 3, 3, 4]
    unique_numbers = set(numbers)
    print(unique_numbers)
The set contains 1, 2, 3, 4; display order is not guaranteed.

**Likely questions**
- Define set and state its characteristics.
- Explain union, intersection, difference and symmetric difference.
- Differentiate remove() and discard().
- Why use set() instead of {} for an empty set?
- Write a program to remove duplicate elements from a list using a set.

---

## 23. Dictionaries

**Definition:** A dictionary is a mutable mapping that stores data as key-value pairs. Keys must be unique and hashable; values can be of any type.

Creating a dictionary:
    student = {
        "name": "Aman",
        "age": 18,
        "marks": 90
    }

Accessing values:
    print(student["name"])
    print(student.get("city", "Not found"))

A missing key accessed with square brackets raises KeyError; get() can return a default value.

Adding and updating:
    student["city"] = "Jodhpur"
    student["marks"] = 95

Removing elements:
- pop(key): removes a key and returns its value.
- popitem(): removes and returns the last inserted pair.
- del: deletes a specified key or the dictionary.
- clear(): removes all items.

### Important methods
| Method | Purpose |
|---|---|
| keys() | Returns a view of keys |
| values() | Returns a view of values |
| items() | Returns key-value pairs |
| get(key) | Gets a value safely |
| update(other) | Updates dictionary |
| copy() | Creates a shallow copy |

Traversing:
    student = {"name": "Aman", "marks": 90}
    for key, value in student.items():
        print(key, value)

### Program: character frequency
    text = "banana"
    frequency = {}
    for ch in text:
        frequency[ch] = frequency.get(ch, 0) + 1
    print(frequency)
Output: {'b': 1, 'a': 3, 'n': 2}.

**Likely questions**
- Define dictionary and explain key-value pairs.
- Explain any five dictionary methods.
- Differentiate dict[key] and dict.get(key).
- Write a program to count character frequency in a string.
- Write a program to store student names and marks in a dictionary and display them.

---

# HIGH-VALUE DIFFERENCE QUESTIONS

## Mutable vs immutable
| Mutable | Immutable |
|---|---|
| Can be changed after creation. | Cannot be changed after creation. |
| Examples: list, set, dictionary. | Examples: int, float, bool, string, tuple. |

## List vs tuple vs set vs dictionary
| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | [] | () | {} / set() | {key: value} |
| Main structure | Elements | Elements | Unique elements | Key-value pairs |
| Ordered | Yes | Yes | No positional order | Insertion order preserved |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Allowed | Allowed | Not allowed | Keys unique; values may repeat |
| Access | Index | Index | No indexing | Key |

## for vs while
| for loop | while loop |
|---|---|
| Iterates over an iterable. | Repeats while condition is true. |
| Useful for sequences/ranges. | Useful when repetition depends on a condition. |
| Often manages iteration automatically. | Programmer usually updates condition variable. |

## break vs continue vs pass
| break | continue | pass |
|---|---|---|
| Ends loop. | Skips current iteration. | Does nothing. |
| Control moves outside loop. | Moves to next iteration. | Execution continues to next statement. |

---

# IMPORTANT PROGRAMMING PRACTICE BANK

Practise writing each program from memory and test boundary cases.

1. Print Hello World.
2. Input two numbers and perform arithmetic operations.
3. Swap two variables.
4. Convert Celsius to Fahrenheit.
5. Check even or odd.
6. Find largest of three numbers.
7. Check positive, negative or zero.
8. Check leap year.
9. Print multiplication table.
10. Find sum of first n natural numbers.
11. Find factorial using a loop.
12. Reverse digits of an integer.
13. Check whether a number is palindrome.
14. Check whether a number is prime.
15. Print prime numbers in a range.
16. Count vowels in a string.
17. Reverse a string.
18. Check whether a string is palindrome.
19. Find sum and average of list elements.
20. Find largest and smallest list elements.
21. Remove duplicates from a list using a set.
22. Find common elements of two sets.
23. Create a dictionary of student marks.
24. Count character frequency using a dictionary.
25. Write a function for factorial.
26. Write a recursive function for factorial.
27. Use lambda to calculate square.
28. Use math module to calculate square root.
29. Build a menu-driven calculator using match-case.
30. Handle invalid input and division by zero using try-except.

---

# OUTPUT-BASED QUESTIONS — TRY FIRST

### Q1
    print(10 / 2)
    print(10 // 3)
    print(10 % 3)

### Q2
    x = 5
    x += 3
    print(x * 2)

### Q3
    s = "PYTHON"
    print(s[1:5:2])
    print(s[::-1])

### Q4
    for i in range(1, 5):
        if i == 3:
            continue
        print(i, end=" ")

### Q5
    x = [1, 2, 3]
    x.append([4, 5])
    print(x)

### Q6
    x = [1, 2, 3]
    x.extend([4, 5])
    print(x)

### Q7
    t = (10, 20, 10, 30)
    print(t.count(10))
    print(t.index(20))

### Q8
    a = {1, 2, 3}
    b = {3, 4}
    print(a & b)
    print(a | b)

### Q9
    d = {"a": 10, "b": 20}
    print(d.get("c", 0))
    print("a" in d)

### Q10
    def add(a, b=2):
        return a + b
    print(add(5))
    print(add(5, 4))

### Q11
    def f(n):
        if n == 0:
            return 0
        return n + f(n - 1)
    print(f(4))

### Q12
    x = 10
    def show():
        x = 5
        print(x)
    show()
    print(x)

## Answer key
1. 5.0, 3, 1
2. 16
3. YH, NOHTYP
4. 1 2 4
5. [1, 2, 3, [4, 5]]
6. [1, 2, 3, 4, 5]
7. 2, 1
8. {3}, {1, 2, 3, 4} (set display order may vary)
9. 0, True
10. 7, 9
11. 10
12. 5 then 10

---

# EXAM-STYLE QUESTION BANK WITH ANSWER POINTS

## 2-mark questions
1. **What is Python?** A high-level, interpreted, general-purpose programming language with readable syntax.
2. **What is a variable?** A named reference used to store or refer to a value in a program.
3. **What is type casting?** Conversion of a value from one data type to another.
4. **What is an algorithm?** A finite sequence of clear steps to solve a problem.
5. **What is a function?** A reusable block of code designed to perform a task.
6. **What is recursion?** A technique in which a function calls itself.
7. **What is a module?** A Python file containing reusable code such as functions and variables.
8. **What is a lambda function?** A small anonymous function defined using lambda.
9. **What is a list?** An ordered, mutable collection that allows duplicates.
10. **What is a tuple?** An ordered, immutable collection that allows duplicates.
11. **What is a set?** An unordered collection of unique hashable elements.
12. **What is a dictionary?** A mutable mapping of unique keys to values.
13. **What is input validation?** Checking input against required rules before processing.
14. **What is a base case?** The condition that stops recursive calls.

## 3-mark questions
1. Explain any three features of Python.
2. Explain arithmetic, comparison and logical operators with examples.
3. Explain positive and negative string indexing.
4. Explain the three forms of conditional statements.
5. Differentiate for and while loops.
6. Explain break, continue and pass.
7. Explain positional, keyword and default arguments.
8. Explain local and global scope.
9. Explain tuple packing and unpacking.
10. Explain set union, intersection and difference.
11. Explain dictionary keys(), values() and items().
12. Explain try and except with an example.

## 5-mark questions
1. Explain Python data types with examples.
2. Explain categories of Python operators with examples.
3. Explain string indexing, slicing and common methods.
4. Explain algorithm, flowchart and pseudocode with suitable examples.
5. Explain for and while loops and write a factorial program.
6. Explain functions, parameters, arguments and return values.
7. Explain recursion and write a recursive factorial program.
8. Explain lists and any five list methods with examples.
9. Explain tuples and differentiate them from lists.
10. Explain sets and demonstrate four major set operations.
11. Explain dictionaries and their important methods with examples.
12. Explain exception handling using try-except-else-finally.

---

# MODEL PRACTICE PAPER

**Time:** 2 hours (practice suggestion)  
**Maximum marks:** 50 (practice format only; not an official university paper)

## Section A — Very short answers (10 × 1 = 10)
1. Which function checks the type of a value?
2. What is the result of 9 // 2?
3. Which data type stores True or False?
4. Which keyword defines a function?
5. Which keyword exits a loop?
6. Which collection stores unique elements?
7. Are strings mutable or immutable?
8. What does input() return by default?
9. Which keyword creates an anonymous function?
10. Which dictionary method safely reads a key with a default value?

## Section B — Short answers (5 × 3 = 15)
11. Differentiate list and tuple.
12. Explain break, continue and pass.
13. Explain positional and keyword arguments with examples.
14. Explain string slicing with an example.
15. Explain set union and intersection with examples.

## Section C — Long answers/programs (5 × 5 = 25)
16. Explain Python data types with suitable examples.
17. Write a program to check whether a number is prime.
18. Write a function to find factorial of a number.
19. Write a program to count character frequency using a dictionary.
20. Explain exception handling and write a program to handle ValueError and ZeroDivisionError.

### Section A answer key
1. type()
2. 4
3. bool
4. def
5. break
6. set
7. Immutable
8. String (str)
9. lambda
10. get()

---

# HOW TO WRITE ANSWERS FOR MAXIMUM MARKS

1. Start with a clear definition.
2. For 3- or 5-mark answers, use headings and numbered points.
3. Write correct syntax and explain it.
4. Add a small, relevant example.
5. For programs, use proper indentation and meaningful variable names.
6. Write expected output wherever asked.
7. For difference questions, use a table with at least 3–5 clear points.
8. Underline key terms when writing by hand, if permitted.
9. Understand input, process and output before writing code.
10. Check spelling of keywords, colons, brackets and indentation.

# FINAL REVISION CHECKLIST

- [ ] Python definition, features and applications
- [ ] Variables, identifiers and naming rules
- [ ] Data types and type casting
- [ ] Arithmetic, comparison, logical, assignment, membership and identity operators
- [ ] String indexing, slicing, methods and immutability
- [ ] Boolean values and truth tables
- [ ] input(), print(), sep, end and f-strings
- [ ] if, if-else, elif and nested conditions
- [ ] IPO, algorithms, flowcharts and pseudocode
- [ ] for, while, range() and nested loops
- [ ] match-case
- [ ] break, continue, pass and loop-else
- [ ] Input validation and exception handling
- [ ] Functions, arguments, return, *args and **kwargs
- [ ] Local/global/nonlocal scope
- [ ] Recursion and base cases
- [ ] Lambda functions
- [ ] Modules and imports
- [ ] Lists and list methods
- [ ] Tuples, packing and unpacking
- [ ] Sets and set operations
- [ ] Dictionaries and dictionary methods
- [ ] Output tracing and common programs

**Reminder:** These are comprehensive revision notes based on the repository topic list, not a prediction or guarantee of the exact exam paper. Give priority to your faculty's syllabus, class notes, assignments and previous papers.


---

## How to use this guide

1. Read each concept and definition.
2. Type every code/command example yourself and check its output.
3. Attempt every question before checking notes.
4. Practise the relevant assignment files in the parent subject folder; do not skip teacher-assigned work.
5. Ask for a viva round after finishing each unit.

**Scope reminder:** This guide reflects the repository's current preparation document. Where it differs from the latest faculty instructions, follow the faculty's confirmed exam scope. Topics explicitly excluded by your teacher should be treated as out of scope for that exam.
