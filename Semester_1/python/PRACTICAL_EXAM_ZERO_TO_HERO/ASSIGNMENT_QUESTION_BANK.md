# Python — Complete Practical Question Bank

This is a structured practice bank based on the Semester 1 Python topic folders and existing assignment themes in this repository. It is an additional practice document, not an official paper. Study the matching topic in \`COMPLETE_EXAM_NOTES.md\` before attempting questions.

## A. Short-answer / viva questions

1. What is Python? Why is it called a high-level language?
2. What is an interpreter?
3. What is the difference between interactive mode and script mode?
4. What is a variable? Does Python require declaration before assignment?
5. State the rules for naming identifiers.
6. What is dynamic typing?
7. Differentiate int, float, complex, str and bool.
8. What is type casting? Explain implicit and explicit conversion.
9. What is the difference between \`input()\` and \`print()\`?
10. Why does \`input()\` return a string?
11. Differentiate \`=\`, \`==\` and \`!=\`.
12. Differentiate \`and\`, \`or\` and \`not\`.
13. What is operator precedence?
14. What is string indexing? What is negative indexing?
15. Explain string slicing with an example.
16. Differentiate \`for\` and \`while\`.
17. What does \`range(start, stop, step)\` return?
18. What is a nested loop?
19. Differentiate \`break\`, \`continue\` and \`pass\`.
20. What is the purpose of \`else\` with a loop?
21. What is \`match-case\`? When is it useful?
22. What is input validation?
23. What is an algorithm? What is a flowchart?
24. What is a function? Why do we use functions?
25. Differentiate parameter and argument.
26. Differentiate \`return\` and \`print()\`.
27. Explain positional, keyword and default arguments.
28. What are \`*args\` and \`**kwargs\`?
29. What is local scope and global scope?
30. What is recursion? What is a base case?
31. What is a lambda function?
32. What is a module? How do you import one?
33. What is a list? Explain indexing and slicing.
34. Differentiate list and tuple.
35. What is a set? Why does it remove duplicates?
36. What is a dictionary? Explain keys and values.
37. What is file handling?
38. Differentiate read, write and append modes.
39. What is JSON? What do \`json.load()\` and \`json.dump()\` do?
40. What is exception handling? Explain \`try\`, \`except\` and \`finally\`.

**Scope note:** The repository contains topics through lists, tuples, sets, dictionaries, file handling and JSON. If the faculty has excluded any of these from a particular practical/test, mark them as extra and follow the latest class instruction.

## B. Output-prediction questions

Try each first, then run it in Python.

### Q1 — Types and reassignment
\`\`\`python
x = 10
print(type(x))
x = "10"
print(type(x))
\`\`\`

### Q2 — Integer division
\`\`\`python
print(17 / 5)
print(17 // 5)
print(17 % 5)
\`\`\`

### Q3 — String indexing
\`\`\`python
word = "PYTHON"
print(word[0])
print(word[-1])
print(word[1:4])
\`\`\`

### Q4 — Boolean expression
\`\`\`python
a = 8
b = 3
print(a > 5 and b < 5)
print(a < 5 or b == 3)
print(not(a == 8))
\`\`\`

### Q5 — for loop
\`\`\`python
for i in range(2, 8, 2):
    print(i, end=" ")
\`\`\`

### Q6 — while loop
\`\`\`python
n = 3
while n > 0:
    print(n)
    n -= 1
print("Done")
\`\`\`

### Q7 — continue
\`\`\`python
for i in range(1, 6):
    if i == 3:
        continue
    print(i, end=" ")
\`\`\`

### Q8 — nested loops
\`\`\`python
for i in range(1, 4):
    for j in range(1, 3):
        print(i, j)
\`\`\`

### Q9 — function return
\`\`\`python
def add(a, b):
    print(a + b)
result = add(2, 5)
print(result)
\`\`\`

### Q10 — scope
\`\`\`python
x = 10
def show():
    x = 20
    print(x)
show()
print(x)
\`\`\`

### Q11 — list mutation
\`\`\`python
items = [10, 20, 30]
items.append(40)
items.pop()
print(items)
\`\`\`

### Q12 — dictionary lookup
\`\`\`python
student = {"name": "Aman", "age": 18}
print(student["name"])
print(student.get("branch", "Not given"))
\`\`\`

## C. Must-write programming questions

### Beginner: input, output, operators
1. Print your name, course and college on separate lines.
2. Take two numbers as input and display their sum, difference, product and quotient.
3. Convert Celsius to Fahrenheit.
4. Calculate the area and perimeter of a rectangle.
5. Calculate simple interest from principal, rate and time.
6. Swap two variables.
7. Convert total seconds into hours, minutes and seconds.
8. Take marks in five subjects and calculate total and average.
9. Convert a numeric string to an integer and add 10.
10. Display the type of values entered/created.

### Conditions and logical operators
11. Check whether a number is positive, negative or zero.
12. Check even or odd.
13. Find the largest of two numbers.
14. Find the largest of three numbers.
15. Check whether a year is a leap year.
16. Check whether a character is a vowel or consonant.
17. Calculate grade from marks using if-elif-else.
18. Check whether a person is eligible according to an entered age.
19. Build a basic calculator using if-elif.
20. Make a menu-driven calculator using match-case (if included in class scope).

### Loops and nested loops
21. Print numbers from 1 to N.
22. Print all even numbers between 1 and N.
23. Find the sum of first N natural numbers.
24. Find the factorial of a number using a loop.
25. Print the multiplication table of a number.
26. Count the digits of an integer.
27. Find the sum of digits of a number.
28. Reverse a number.
29. Check whether a number is a palindrome.
30. Check whether a number is prime.
31. Print all prime numbers in a given range.
32. Print the Fibonacci series up to N terms.
33. Print a right-angled star triangle.
34. Print an inverted star triangle.
35. Print a number triangle.
36. Print a multiplication grid using nested loops.
37. Print a hollow square pattern.
38. Use nested loops to print coordinate pairs for given ranges.
39. Demonstrate break by stopping at a target value.
40. Demonstrate continue by skipping multiples of a number.

### Strings
41. Find the length of a string without using len().
42. Count vowels and consonants in a string.
43. Reverse a string using a loop.
44. Check whether a string is a palindrome.
45. Count uppercase letters, lowercase letters, digits and spaces.
46. Count the frequency of a chosen character.
47. Remove spaces from a string.
48. Find the number of words in a sentence.
49. Print every second character using slicing.
50. Check whether two strings are anagrams (if taught).

### Functions and problem solving
51. Write a function to add two numbers.
52. Write a function that returns the largest of three numbers.
53. Write a function to check even/odd.
54. Write a function to calculate factorial.
55. Write a function to check prime.
56. Demonstrate positional, keyword and default arguments.
57. Write a function accepting any number of values using *args.
58. Write a function accepting keyword data using **kwargs.
59. Write a recursive function for factorial.
60. Write a recursive function for Fibonacci (small input).
61. Write a lambda function to square a number.
62. Create a module with arithmetic functions and import it into another file.

### Collections — do only if included in the current scope
63. Find sum, average, minimum and maximum of a list.
64. Find the largest element without using max().
65. Count even and odd elements in a list.
66. Remove duplicate values from a list.
67. Search for an element and report its index.
68. Merge two lists.
69. Find common elements of two sets.
70. Find union, intersection and difference of sets.
71. Create a student dictionary and print each key-value pair.
72. Count the frequency of each word using a dictionary.
73. Sort a list of student marks.
74. Convert two lists into a dictionary.

### Files and JSON — do only if included in the current scope
75. Write user-entered text to a file.
76. Read and display a text file.
77. Append a new line without deleting existing content.
78. Count lines, words and characters in a text file.
79. Store student information in a JSON file using json.dump().
80. Read student JSON using json.load() and print selected fields.
81. Read a list of student records and display each student's name and marks.
82. Handle a missing file using try-except.

## D. Practical mini-tasks

1. Student marks calculator with validation.
2. ATM menu simulation using loops and conditions.
3. Number guessing game (fixed secret number).
4. Simple billing system with item, quantity, price and total.
5. Login-attempt counter with a maximum number of tries.
6. Student record display using a dictionary (if taught).
7. Text-file contact list (if taught).
8. JSON-based student profile reader (if taught).

## E. Assignment completion tracker

- [ ] Solve all questions in the source assignment files in the Python folder.
- [ ] Practise all nested-loop and string-loop assignments.
- [ ] Write every program without copying.
- [ ] Run each program with normal, boundary and invalid inputs.
- [ ] Explain each line and the output during viva.
- [ ] Confirm collections, recursion, lambda, file handling and JSON scope with faculty.

## F. How to answer in the practical exam

1. Read the complete problem and identify input, process and output.
2. Write the algorithm in short steps if asked.
3. Choose meaningful variable names.
4. Indent every block correctly.
5. Test normal and edge-case inputs.
6. Do not print extra text if the expected output format is strict.
