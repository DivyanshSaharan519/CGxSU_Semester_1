# Python Practical Exam Guide

Type and run these programs yourself. Practise normal, boundary and invalid inputs.

## Solved core programs

### 1. Arithmetic
```python
a = int(input("First number: "))
b = int(input("Second number: "))
print("Sum:", a+b)
print("Difference:", a-b)
print("Product:", a*b)
if b != 0:
    print("Division:", a/b)
else:
    print("Cannot divide by zero")
```

### 2. Even or odd
```python
n = int(input("Number: "))
if n % 2 == 0:
    print("Even")
else:
    print("Odd")
```

### 3. Largest of three
```python
a,b,c = 10,25,18
if a>=b and a>=c: largest=a
elif b>=a and b>=c: largest=b
else: largest=c
print("Largest:",largest)
```

### 4. Grade calculator
```python
marks = float(input("Marks: "))
if marks < 0 or marks > 100: print("Invalid")
elif marks >= 90: print("A")
elif marks >= 75: print("B")
elif marks >= 60: print("C")
elif marks >= 40: print("D")
else: print("Fail")
```

### 5. Sum of first N numbers
```python
n=int(input("N: "))
total=0
for i in range(1,n+1): total+=i
print(total)
```

### 6. Factorial
```python
n=int(input("Number: "))
fact=1
if n<0: print("Not defined for negative integers")
else:
    for i in range(1,n+1): fact*=i
    print(fact)
```

### 7. Multiplication table
```python
n=int(input("Number: "))
for i in range(1,11): print(n,"x",i,"=",n*i)
```

### 8. Prime check
```python
n=int(input("Number: "))
is_prime=n>=2
for i in range(2,int(n**0.5)+1):
    if n%i==0:
        is_prime=False
        break
print("Prime" if is_prime else "Not prime")
```

### 9. Reverse a string
```python
text=input("Text: ")
reversed_text=""
for ch in text: reversed_text=ch+reversed_text
print(reversed_text)
```

### 10. Count vowels
```python
text=input("Text: ").lower()
count=0
for ch in text:
    if ch in "aeiou": count+=1
print("Vowels:",count)
```

### 11. Nested-loop star pattern
```python
for i in range(1,6):
    for j in range(i):
        print("*",end=" ")
    print()
```

### 12. Function and return
```python
def rectangle_area(length,width):
    return length*width
print(rectangle_area(8,4))
```

## Independent practical tasks
1. Swap two numbers and convert Celsius to Fahrenheit.
2. Check leap year and positive/negative/zero.
3. Print Fibonacci series and prime numbers in a range.
4. Reverse an integer; check number palindrome; sum digits.
5. Print multiplication, star, inverted and number patterns using nested loops.
6. Count uppercase, lowercase, digits and spaces in a string.
7. Check string palindrome and count character frequency.
8. Demonstrate positional, keyword and default arguments.
9. Practise recursion and lambda if included.
10. Practise list, tuple, set and dictionary programs if included.
11. Practise file handling and JSON only if included.

## Mini practical paper
1. Check even/odd.
2. Find factorial using for loop.
3. Print a multiplication table.
4. Check prime.
5. Count vowels.
6. Print a nested-loop pattern.
7. Write a function returning the largest of three.
8. Predict and explain nested-loop output.

## Exam checklist
- [ ] Identify input, processing and output.
- [ ] Write correct indentation.
- [ ] Dry-run before execution.
- [ ] Test boundary cases.
- [ ] Explain each condition and loop.
- [ ] Handle invalid input when required.

Collections, recursion, lambda, files and JSON appear in repository materials; confirm which are included in the latest practical scope.