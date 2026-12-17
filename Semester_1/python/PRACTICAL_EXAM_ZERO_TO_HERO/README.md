# START HERE — Complete Preparation Pack

**Read this first:** [COMPLETE_EXAM_NOTES.md](./COMPLETE_EXAM_NOTES.md). This contains the detailed subject preparation notes, including definitions, explanations, examples, question banks, output-tracing questions, programming/command practice and a model paper where provided.

**Preparation order:** 1) Study the complete notes unit by unit. 2) Write every listed program/command yourself. 3) Solve the question bank and model paper without looking at answers. 4) Complete the original assignments listed below. 5) Revise viva questions and the checklist.

---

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


---

## Existing repository assignments — do not ignore

This repository already contains **28 assignment/task Markdown files** for this subject. Complete the relevant ones after learning the matching topic. The links below point to the original class material; this guide does not replace it.

- [01.Python_If_Else_30_Problem_Solving.md](../00.Problem_Solving_Assignments/01.Python_If_Else_30_Problem_Solving.md)
- [02.Nested_For_Loop_Assignment.md](../00.Problem_Solving_Assignments/02.Nested_For_Loop_Assignment.md)
- [03.For_Loops_Strings_Conditional_Statements_Problem_Solving.md](../00.Problem_Solving_Assignments/03.For_Loops_Strings_Conditional_Statements_Problem_Solving.md)
- [04.nested_for_loop.md](../00.Problem_Solving_Assignments/04.nested_for_loop.md)
- [05.python_string_loop_practice1.md](../00.Problem_Solving_Assignments/05.python_string_loop_practice1.md)
- [06.python_string_loop_practice2.md](../00.Problem_Solving_Assignments/06.python_string_loop_practice2.md)
- [Assignment.md](../01.Introduction_to_Python/Assignment.md)
- [Assignment.md](../02.Variables/Assignment.md)
- [Assignment.md](../03.Data_Types_and_Type_Casting/Assignment.md)
- [Assignment.md](../04.Arithmetic_Operators/Assignment.md)
- [Assignment.md](../05.Python_String_Operations/Assignment.md)
- [Assignment.md](../06.boolean_and_logical_expressions/Assignment.md)
- [Assignment.md](../07.input_and_output/Assignment.md)
- [Assignment.md](../08.conditional_statements/Assignment.md)
- [Assignment.md](../10.For_Loop/Assignment.md)
- [Assignment.md](../12.Match_Case/Assignment.md)
- [Practice.md](../12.Match_Case/Practice.md)
- [Assignment.md](../13.Break_Continue_Pass_For_Else/Assignment.md)
- [Practice.md](../13.Break_Continue_Pass_For_Else/Practice.md)
- [Assignment.md](../14.Input_Validation/Assignment.md)
- [Assignment.md](../17.Recursion/Assignment.md)
- [Assignment2.md](../17.Recursion/Assignment2.md)
- [Assignnment3.md](../17.Recursion/Assignnment3.md)
- [Assignment.md](../18.Lambda_Functions/Assignment.md)
- [Assignment.md](../20.Lists/Assignment.md)
- [Assignment.md](../21.Tuple/Assignment.md)
- [Assignment.md](../22.Set/Assignment.md)
- [Assignment.md.md](../23.Dictionary/Assignment.md.md)

## How to use the assignments
1. First read the matching topic notes in the parent subject folder.
2. Attempt each assignment yourself without opening its solution (where one is provided).
3. Run the code, test normal and edge cases, and write down errors you fixed.
4. Prepare to explain the logic line by line in the viva.
5. Prioritise topics listed in `00.syllabus.md` and the practical instructions from your teacher. Files from another semester or advanced topics are reference-only unless confirmed in scope.

## Exam readiness — final checklist
- [ ] Read the subject `00.syllabus.md` and mark every included topic.
- [ ] Complete all assignments matching included topics.
- [ ] Practise every practical program from a blank file, not by copy-paste.
- [ ] Revise output prediction, common errors and edge cases.
- [ ] Practise short viva answers and explain your own code aloud.
- [ ] Do one timed mock practical without notes.


## IMPORTANT: Study these actual preparation files

1. **Complete notes:** open `COMPLETE_EXAM_NOTES.md` for topic explanations, syntax, examples, revision and exam-style questions.
2. **Question/program bank:** open `ASSIGNMENT_QUESTION_BANK.md` and solve the questions and practical tasks. For JavaScript, this is the consolidated original assignment question bank; for the other subjects, it is the subject-specific practical question bank.
3. **Original class assignments:** also complete the source assignment sheets in the parent subject folder. The question bank is a preparation aid and does not replace faculty-issued assignment instructions.
4. **Exam scope:** use the latest faculty-confirmed scope. Repository material may contain extra, older or next-unit topics; those are labelled for scope confirmation rather than silently removed.

**Recommended routine:** concept → example by hand → type and run code/commands → output questions → assignment → viva aloud. Do not only read the answers.


## Dedicated Practical + Viva preparation

- `PRACTICAL_EXAM_GUIDE.md` — hands-on programs, command/code practice and practical checklist.
- `VIVA_QUESTION_BANK.md` — short viva questions with answers and demonstration prompts.
- `COMPLETE_EXAM_NOTES.md` — learn concepts before attempting practicals.
- `ASSIGNMENT_QUESTION_BANK.md` — solve the larger assignment and question set.

**Recommended order:** Complete notes → practical guide (type and run every program) → assignment bank → viva bank (answer aloud without reading).
