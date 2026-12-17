# JavaScript — Original Repository Assignment Question Bank

This file compiles the actual Markdown assignment/task files already present in the subject folder. Source wording is preserved; this is not a rewritten or predicted question list. Complete these after studying COMPLETE_EXAM_NOTES.md. Empty or non-Markdown files are not included.

**Included source files:** 17



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/00.Introduction_to_JavaScript/Assignment.md`


# Assignment: Introduction to JavaScript

---

## Section A: Short Answer Questions (1 Mark each)

**Q1.** What does it mean when we say JavaScript is a **high-level** programming language?

**Q2.** Is JavaScript a compiled language or an interpreted language? Explain briefly.

**Q3.** Name the JavaScript engines used by the following browsers:
- Google Chrome
- Mozilla Firefox
- Apple Safari

**Q4.** What is **Dynamic Typing** in JavaScript?

**Q5.** Expanin **ECMAScript**. What is its relation with JavaScript?

---

## Section B: Conceptual Questions (2 Marks each)

**Q6.** Differentiate between a **static website** and a **dynamic website**. Give one real-world example of each.

**Q7.** Explain any two features of JavaScript that make it suitable for creating interactive web pages.

**Q8.** List any four areas (apart from web browsers) where JavaScript is used today. Mention one popular framework/library for each (if applicable).

**Q9.** What is the difference between writing JavaScript code:
- Inside an HTML file using `<script>` tag, and
- In an external `.js` file?

Mention two advantages of using an external JavaScript file.

---

## Section C: Code-Based Questions (3 Marks each)

**Q10.** Predict the output of the following code and explain why:

```javascript
let value = 25;
console.log(typeof value);

value = "JavaScript";
console.log(typeof value);

value = false;
console.log(typeof value);
```

**Q11.** Write a simple HTML + JavaScript program that displays an alert box with the message **"Welcome to JavaScript!"** when a button is clicked.

**Q12.** Write JavaScript code to demonstrate **event-driven programming**.  
When a user clicks a button with id `"myBtn"`, the text of a paragraph with id `"demo"` should change to `"Button was clicked!"`.

---

## Section D: Practical / Application Based (5 Marks)

**Q13.** Create a complete web page (HTML + JavaScript) that includes the following:

1. A heading: **"My First JavaScript Page"**
2. A button labeled **"Click Me"**
3. When the button is clicked:
   - Show an alert: `"Hello, B.Tech Student!"`
   - Change the background color of the page to light blue
4. Also print `"JavaScript is running successfully!"` in the browser console.

**Write the complete code** (HTML + JavaScript together or using external file structure).

---

## Section E: Higher Order Thinking (Bonus - 3 Marks)

**Q14.** JavaScript was originally created only for browsers. Today it is used in frontend, backend, mobile apps, desktop apps, and even AI/ML.  

In your own words, explain why JavaScript became so popular and multipurpose. Mention the role of **Node.js** and **ECMAScript** updates in this growth.

---

### Submission Guidelines
- Write your answers in a notebook or type them in a document.
- For coding questions, you can test your code using browser console or any online editor (like CodePen, JSFiddle, or VS Code Live Server).
- Submit on or before the given deadline.

**All the Best!**

---

### Deadline : 12th September, 2026.

---



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/01.Variables_And_Data_Types/Assignment.md`



# Assignments: Variables and Data Types in JavaScript

Use the notes you were given. Write all code in a single `.js` file per question or in an online editor (like Online Js Compiler, Replit, CodePen, or JSFiddle, OneCompiler).

***

## Assignment 1: Variable Declaration Practice

**Goal:** Practice `var`, `let`, and `const`.

1. Create a file `q1.js`.
2. Do the following:
   - Declare a variable `name` using `var` and assign your name.
   - Declare a variable `age` using `let` and assign your age.
   - Declare a variable `PI` using `const` and assign `3.14159`.
3. Print all three variables using `console.log`.

**Check:**  
- You should see your name, age, and the value of PI in the console.

***

## Assignment 2: Changing and Not Changing Values

**Goal:** Understand when to use `let` vs `const`.

1. Create a file `q2.js`.
2. Do the following:
   - Use `let` to create a variable `score` with value `0`.
   - Increase `score` by 10, then by 5, then subtract 3 using `+=` and `-=`.
   - Print `score` after each change.
   - Use `const` to create a variable `maxScore` with value `100`.
3. Try to change `maxScore` (e.g., `maxScore = 120;`) and observe the error in the console.

**Check:**  
- `score` should change correctly.
- Changing `maxScore` should give an error.

***

## Assignment 3: Primitive Data Types

**Goal:** Use all primitive data types.

1. Create a file `q3.js`.
2. Declare one variable for each primitive type:
   - `let myNumber = 42;`
   - `let myDecimal = 3.14;`
   - `let myText = "Hello";`
   - `let isReady = true;`
   - `let notReady = false;`
   - `let nothing;` (do not assign a value)
   - `let emptyValue = null;`
   - `let myBigInt = 123456789012345678901234567890n;`
3. Print each variable with its type using `typeof`:

```javascript
console.log("myNumber:", myNumber, "Type:", typeof myNumber);
// Do similar for all variables
```

**Check:**  
- You should see correct values and types: `"number"`, `"string"`, `"boolean"`, `"undefined"`, `"object"` (for `null`), `"bigint"`.

***

## Assignment 4: Understanding `undefined` vs `null`

**Goal:** See the difference between `undefined` and `null`.

1. Create a file `q4.js`.
2. Write:

```javascript
let x;
let y = null;

console.log("x =", x);
console.log("y =", y);

console.log("typeof x:", typeof x);
console.log("typeof y:", typeof y);

console.log("x == y:", x == y);
console.log("x === y:", x === y);
```

3. Run the code and note the output.

**Task:**  
In comments below the code, write in your own words:
- When is a variable `undefined`?
- When do you use `null`?

***

## Assignment 5: Objects, Arrays, and Functions

**Goal:** Practice non‑primitive data types.

1. Create a file `q5.js`.

### Part A – Object

2. Create an object `student` with:
   - `name` (string)
   - `age` (number)
   - `isEnrolled` (boolean)

```javascript
let student = {
  name: "YourName",
  age: 17,
  isEnrolled: true
};
```

3. Print:
   - The whole object.
   - Only the `name`.
   - Only the `age`.

### Part B – Array

4. Create:
   - A simple array `numbers` with 5 numbers.
   - A mixed array `mixed` with at least 4 different types (number, string, boolean, null).

```javascript
let numbers = [1, 2, 3, 4, 5];
let mixed = [1, "hello", true, null];
```

5. Print:
   - The first and last element of `numbers`.
   - The whole `mixed` array.

**Write in comments:**  
Why is it better to keep arrays with a single data type?

### Part C – Function

6. Write a function `greet` that takes a `name` and returns a greeting string.

```javascript
function greet(name) {
  return "Hello, " + name + "!";
}
```

7. Call `greet` twice with different names and store the results in `message1` and `message2`. Print both.

***

## Assignment 6: Using `typeof` Operator

**Goal:** Practice checking types.

1. Create a file `q6.js`.
2. Create variables of different types:

```javascript
let a = 10;
let b = "10";
let c = true;
let d;
let e = null;
let f = { name: "Ali" };
let g = [1, 2, 3];
let h = function() { return 5; };
```

3. For each variable, print its value and its type:

```javascript
console.log("a =", a, "Type:", typeof a);
// Do this for b, c, d, e, f, g, h
```

**Task:**  
In comments, write:
- Which variable’s `typeof` gives `"object"` even though it is “empty”?  
- Which variable’s `typeof` gives `"function"`?

***

## Assignment 7: Variable Naming Rules

**Goal:** Practice valid and invalid variable names.

1. Create a file `q7.js`.
2. Create at least **four valid** variable names using:
   - letters
   - underscore
   - dollar sign
   - numbers (not at the start)

Example:

```javascript
let firstName;
let _private;
let $element;
let user123;
```

3. Below, write some **invalid** names as comments and explain why they are invalid:

```javascript
// let 123user;   // Why invalid?
// let my-var;    // Why invalid?
// let function;  // Why invalid?
```

Write a short comment next to each explaining the rule it breaks.

***

## Assignment 8: Declaration and Assignment Practice

**Goal:** Practice separate and combined declaration/assignment.

1. Create a file `q8.js`.
2. Do the following:
   - Declare a variable `message` without assigning a value. Print it.
   - Then assign `"Hello, World!"` to `message`. Print it again.
   - Declare and assign in one line:
     - `let name = "Alice";`
     - `let age = 25;`
     - `let isStudent = true;`
   - Declare a constant `MAX_USERS = 100`.
3. Print all variables.

***

## Assignment 9: Best Practices Refactoring

**Goal:** Improve bad code using best practices.

1. Create a file `q9.js`.
2. Start with this “bad” code:

```javascript
let x;
let a = 1, b = 2, c = 3;
let pi = 3.14159;
let username = "John";
let itemcount = 0;
```

3. Improve it:
   - Initialize `x` with a meaningful default value and rename it to something clear (e.g., `count`).
   - Split `a`, `b`, `c` into separate lines with meaningful names.
   - Change `pi` to `const` and rename to `PI` (uppercase).
   - Rename `username` to `userName` (camelCase).
   - Rename `itemcount` to `itemCount` (camelCase).
4. Add comments explaining each change.

***





***



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/02.Operators/Assignment.md`

# Assignment: JavaScript Operators

## Instructions

1. You can use any online JavaScript compiler to solve the questions.  
2. Alternatively, you can use Visual Studio Code if required.  
3. Add your code in a JavaScript file named `js-operators-assignment.js` for submission and upload on GitHub.  
4. Use `let` or `const` to declare variables.  
5. Use `console.log()` to display the output.  
6. Do not use functions, loops, arrays, or advanced concepts.  
7. Write clear and meaningful variable names.  
8. Solve every question independently.  
9. Add comments to explain your code where needed.

***

# Part A: Arithmetic Operators

***

## 1. Addition `+`

Write a JavaScript program to solve each problem:

1. A school collected ₹15,000 from one class and ₹12,500 from another class. Find the total collection.  
2. A person reads 18 pages in the morning and 25 pages in the evening. Find the total pages read.  
3. A shop sold 125 items on Monday and 178 items on Tuesday. Find the total items sold.

### Additional Questions (Addition `+`)

4. Predict the output:
   ```js
   let a = "10";
   let b = 5;
   let result = a + b;
   console.log(result);
   ```

5. Predict the output:
   ```js
   let x = 5;
   let y = "3";
   let result = x + y;
   console.log(result);
   ```

6. Predict the output:
   ```js
   let p = "Hello";
   let q = "World";
   let result = p + " " + q;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let m = 0;
   let n = false;
   let result = m + n;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let val1 = 100;
   let val2 = "200";
   let val3 = val1 + val2;
   console.log(val3);
   ```

***

## 2. Subtraction `-`

Write a JavaScript program to solve each problem:

1. A bus has 80 seats, and 53 seats are occupied. Find the number of empty seats.  
2. A student has 500 marks and loses 35 marks due to incorrect answers. Find the final marks.  
3. A warehouse has 2,500 boxes and sends 875 boxes to a store. Find the remaining boxes.

### Additional Questions (Subtraction `-`)

4. Predict the output:
   ```js
   let a = "10";
   let b = 3;
   let result = a - b;
   console.log(result);
   ```

5. Predict the output:
   ```js
   let x = "20";
   let y = "5";
   let result = x - y;
   console.log(result);
   ```

6. Predict the output:
   ```js
   let p = "abc";
   let q = 1;
   let result = p - q;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let m = 10;
   let n = 0;
   let result = m / n;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let val = 0 / 0;
   console.log(val);
   ```

***

## 3. Multiplication `*`

Write a JavaScript program to solve each problem:

1. One notebook costs ₹45. Calculate the cost of buying 8 notebooks.  
2. A machine produces 120 bottles per hour. Calculate its production in 6 hours.  
3. A garden has 7 rows with 15 plants in each row. Find the total number of plants.

### Additional Questions (Multiplication `*`)

4. Predict the output:
   ```js
   let a = "5";
   let b = 4;
   let result = a * b;
   console.log(result);
   ```

5. Predict the output:
   ```js
   let x = "10";
   let y = "2";
   let result = x * y;
   console.log(result);
   ```

6. Predict the output:
   ```js
   let p = "hello";
   let q = 2;
   let result = p * q;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let m = 5;
   let n = "0";
   let result = m * n;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let val1 = 3;
   let val2 = "4";
   let val3 = val1 * val2;
   console.log(val3);
   ```

***

## 4. Division `/`

Write a JavaScript program to solve each problem:

1. A teacher distributes 144 pencils equally among 12 students. Find the number of pencils each student receives.  
2. A train travels 360 kilometres in 6 hours. Find its average distance travelled per hour.  
3. A company distributes ₹72,000 equally among 9 departments. Find the amount received by each department.

### Additional Questions (Division `/`)

4. Predict the output:
   ```js
   let a = "20";
   let b = 4;
   let result = a / b;
   console.log(result);
   ```

5. Predict the output:
   ```js
   let x = "100";
   let y = "5";
   let result = x / y;
   console.log(result);
   ```

6. Predict the output:
   ```js
   let p = 10;
   let q = 0;
   let result = p / q;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let m = -10;
   let n = 0;
   let result = m / n;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let val = 0 / 0;
   console.log(val);
   ```

***

## 5. Modulus `%`

Write a JavaScript program to solve each problem:

1. A teacher has 53 students and forms groups of 5. Find the number of students left over.  
2. A shop has 128 candies and packs 10 candies in each box. Find the number of candies left unpacked.  
3. A number is given by the user. Check whether it is even or odd using the modulus operator.  
4. A factory produces 237 toys and packs them in boxes of 6. Find how many toys are left after packing full boxes.  
5. A bus can carry 40 passengers. If 185 people are waiting, find how many people will be left after filling as many full buses as possible.

### Additional Questions (Modulus `%`)

6. Predict the output:
   ```js
   let a = 10;
   let b = 0;
   let result = a % b;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let x = 0;
   let y = 5;
   let result = x % y;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let p = -10;
   let q = 3;
   let result = p % q;
   console.log(result);
   ```

9. Predict the output:
   ```js
   let m = 10;
   let n = -3;
   let result = m % n;
   console.log(result);
   ```

10. Predict the output:
    ```js
    let val1 = -10;
    let val2 = -3;
    let val3 = val1% val2;
    console.log(val3);
    ```

***

## 6. Exponentiation `**`

Write a JavaScript program to solve each problem:

1. Find the volume of a cube with a side length of 6 cm using `side ** 3`.  
2. A bacteria culture doubles every hour. Calculate the number of bacteria after 4 hours using exponentiation (start with 1 bacterium: `1 * 2 ** 4`).  
3. Calculate the total number of cells in a square arrangement with 9 cells on each side using `side ** 2`.  
4. Find the value of \( 5^4 \) (5 raised to the power 4) using the exponentiation operator.  
5. A digital image has 1,024 pixels on each side (square image). Find the total number of pixels using `pixels ** 2`.

### Additional Questions (Exponentiation `**`)

6. Predict the output:
   ```js
   let side = -2;
   let area = side ** 2;
   console.log(area);
   ```

7. Predict the output:
   ```js
   let base = 2;
   let power = -1;
   let result = base ** power;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let val = 2 ** -2;
   console.log(val);
   ```

9. Predict the output:
   ```js
   let x = 3;
   let y = 2;
   let z = x ** y;
   console.log(z);
   ```

10. Predict the output:
    ```js
    let a = 10;
    let b = 0;
    let result = a ** b;
    console.log(result);
    ```

***

# Part B: Assignment Operators

Use variables and assignment operators to solve the following. For each question, start with the given initial value and then apply the assignment operator as described. Print the final value.

***

## 1. Simple Assignment `=`

Write a JavaScript program for each:

1. Store your age in a variable `age` and print it.  
2. Store the price of a pen (₹15) in a variable `penPrice` and print it.  
3. Store the number of days in a week in a variable `daysInWeek` and print it.  
4. Store your city name in a variable `city` and print it.  
5. Store the value of PI (3.14159) in a variable `piValue` and print it.

### Additional Questions (Simple Assignment `=`)

6. Predict the output:
   ```js
   let a, b, c;
   a = b = c = 10;
   console.log(a, b, c);
   ```

7. Predict the output:
   ```js
   let x = 5;
   let y = x;
   x = 10;
   console.log(x, y);
   ```

8. Predict the output:
   ```js
   let p = 100;
   let q = p;
   let r = q;
   console.log(p, q, r);
   ```

9. Predict the output:
   ```js
   let m = "Hello";
   let n = m;
   m = "World";
   console.log(m, n);
   ```

10. Predict the output:
    ```js
    let val1 = 25;
    let val2 = val1;
    let val3 = val2;
    console.log(val1, val2, val3);
    ```

***

## 2. Add and Assign `+=`

Start with the given value, then use `+=` to update it:

1. A student has 200 marks. He gets 35 more marks. Use `+=` to update the total and print it.  
2. A savings account has ₹5,000. ₹1,200 is deposited. Use `+=` to update the balance and print it.  
3. A phone battery is at 45%. It gets charged by 30%. Use `+=` to update the battery percentage and print it.  
4. A game player has 1,250 points. He earns 375 more points. Use `+=` to update the score and print it.  
5. A library has 840 books. 160 new books are added. Use `+=` to update the total number of books and print it.

### Additional Questions (Add and Assign `+=`)

6. Predict the output:
   ```js
   let a = "10";
   a += 5;
   console.log(a);
   ```

7. Predict the output:
   ```js
   let x = 5;
   x += "3";
   console.log(x);
   ```

8. Predict the output:
   ```js
   let p = 0;
   p += false;
   console.log(p);
   ```

9. Predict the output:
   ```js
   let m = 10;
   m += true;
   console.log(m);
   ```

10. Predict the output:
    ```js
    let val = "Hello";
    val += "World";
    console.log(val);
    ```

***

## 3. Subtract and Assign `-=`

Start with the given value, then use `-=` to update it:

1. A water tank has 1,000 litres. 375 litres are used. Use `-=` to update the remaining water and print it.  
2. A student has 500 rupees. He spends 180 rupees. Use `-=` to update the remaining money and print it.  
3. A phone battery is at 90%. It uses 45% during the day. Use `-=` to update the battery percentage and print it.  
4. A warehouse has 2,400 boxes. 950 boxes are sent out. Use `-=` to update the remaining boxes and print it.  
5. A game player has 2,000 points. He loses 625 points. Use `-=` to update the score and print it.

### Additional Questions (Subtract and Assign `-=`)

6. Predict the output:
   ```js
   let a = "20";
   a -= 5;
   console.log(a);
   ```

7. Predict the output:
   ```js
   let x = "100";
   x -= "50";
   console.log(x);
   ```

8. Predict the output:
   ```js
   let p = 10;
   p -= "abc";
   console.log(p);
   ```

9. Predict the output:
   ```js
   let m = 5;
   m -= true;
   console.log(m);
   ```

10. Predict the output:
    ```js
    let val = 20;
    val -= false;
    console.log(val);
    ```

***

## 4. Multiply and Assign `*=`

Start with the given value, then use `*=` to update it:

1. A population of a town is 5,000. It becomes 3 times larger. Use `*=` to update the population and print it.  
2. A factory produces 120 units per day. Production becomes 4 times due to new machines. Use `*=` to update the daily production and print it.  
3. A savings amount is ₹2,000. It doubles (becomes 2 times). Use `*=` to update the amount and print it.  
4. A garden has 50 plants. After a season, the number of plants becomes 5 times. Use `*=` to update the total plants and print it.  
5. A game score is 150. A bonus multiplies the score by 3. Use `*=` to update the score and print it.

### Additional Questions (Multiply and Assign `*=`)

6. Predict the output:
   ```js
   let a = "10";
   a *= 2;
   console.log(a);
   ```

7. Predict the output:
   ```js
   let x = "5";
   x *= "4";
   console.log(x);
   ```

8. Predict the output:
   ```js
   let p = "hello";
   p *= 2;
   console.log(p);
   ```

9. Predict the output:
   ```js
   let m = 5;
   m *= "0";
   console.log(m);
   ```

10. Predict the output:
    ```js
    let val = 3;
    val *= "4";
    console.log(val);
    ```

***

## 5. Divide and Assign `/=`

Start with the given value, then use `/=` to update it:

1. A total of 1,200 metres of cloth is divided equally into 4 parts. Use `/=` to update the length of one part and print it.  
2. A company has ₹80,000 budget. It is divided equally among 8 projects. Use `/=` to update the budget per project and print it.  
3. A jar has 960 grams of sugar. It is divided equally into 6 packets. Use `/=` to update the sugar in one packet and print it.  
4. A distance of 450 km is covered in 5 equal trips. Use `/=` to update the distance per trip and print it.  
5. A total of 2,500 marks is divided equally among 10 students. Use `/=` to update the marks per student and print it.

### Additional Questions (Divide and Assign `/=`)

6. Predict the output:
   ```js
   let a = "100";
   a /= 5;
   console.log(a);
   ```

7. Predict the output:
   ```js
   let x = "200";
   x /= "4";
   console.log(x);
   ```

8. Predict the output:
   ```js
   let p = 10;
   p /= 0;
   console.log(p);
   ```

9. Predict the output:
   ```js
   let m = -10;
   m /= 0;
   console.log(m);
   ```

10. Predict the output:
    ```js
    let val = 0;
    val /= 0;
    console.log(val);
    ```

***

## 6. Modulus and Assign `%=`

1. A shop has 137 candies and packs them in boxes of 10; find the candies left using `%=`.  
2. A coach has 250 students and makes teams of 7; find the students left using `%=`.  
3. A project runs for 1,000 days; find the days left after full weeks using `%=`.  
4. A hall has 89 chairs arranged in rows of 5; find the chairs left using `%=`.  
5. A loan runs for 365 months; find the months left after full years using `%=`.

### Additional Questions (Modulus and Assign `%=`)

6. Predict the output:
   ```js
   let a = 10;
   a %= 0;
   console.log(a);
   ```

7. Predict the output:
   ```js
   let x = 0;
   x %= 5;
   console.log(x);
   ```

8. Predict the output:
   ```js
   let p = -10;
   p %= 3;
   console.log(p);
   ```

9. Predict the output:
   ```js
   let m = 10;
   m %= -3;
   console.log(m);
   ```

10. Predict the output:
    ```js
    let val = -10;
    val %= -3;
    console.log(val);
    ```

***

## 7. Exponentiation and Assign `**=`

1. A square garden has side 10 m; find its area using `**=`.  
2. A cube box has edge 4 cm; find its volume using `**=`.  
3. An image’s size factor is 3; find the total area growth factor using `**=`.

### Additional Questions (Exponentiation and Assign `**=`)

4. Predict the output:
   ```js
   let side = -2;
   side **= 2;
   console.log(side);
   ```

5. Predict the output:
   ```js
   let base = 2;
   base **= -1;
   console.log(base);
   ```

6. Predict the output:
   ```js
   let val = 2;
   val **= -2;
   console.log(val);
   ```

7. Predict the output:
   ```js
   let x = 3;
   x **= 0;
   console.log(x);
   ```

8. Predict the output:
   ```js
   let a = 10;
   a **= 1;
   console.log(a);
   ```

***

# Part C: Comparison & Relational Operators

For each question, declare variables, perform the comparison, and print `true` or `false`.  
Use meaningful variable names and add brief comments.

***

## 1. Loose Equality `==`

1. Stored password is `1234`, user enters `"1234"`. Check if they are equal using `==`.  
2. User answer is `0`, default answer is `false`. Check if they are equal using `==`.  
3. User input is `""`, submitted flag is `false`. Check if they are equal using `==`.  
4. Backend returns `null`, frontend has `undefined`. Check if both mean “no value” using `==`.  
5. Two devices send scores `500` and `"500"`. Check if they are equal using `==`.

### Additional Questions (Loose Equality `==`)

6. Predict the output:
   ```js
   let a = 0;
   let b = false;
   console.log(a == b);
   ```

7. Predict the output:
   ```js
   let x = "";
   let y = false;
   console.log(x == y);
   ```

8. Predict the output:
   ```js
   let p = "0";
   let q = 0;
   console.log(p == q);
   ```

9. Predict the output:
   ```js
   let m = [];
   let n = 0;
   console.log(m == n);
   ```

10. Predict the output:
    ```js
    let val1 = [];
    let val2 = false;
    console.log(val1 == val2);
    ```

***

## 2. Loose Inequality `!=`

1. Two discount codes are `"SAVE10"` and `"SAVE20"`. Check if they are different using `!=`.  
2. User role is `"admin"`, default role is `"guest"`. Check if they are not equal using `!=`.  
3. Correct answer is `42`, user answer is `"40"`. Check if they are not equal using `!=`.  
4. Email input is `""`, empty flag is `false`. Check if they are not equal using `!=`.  
5. User ID is `null`, valid ID is `101`. Check if they are not equal using `!=`.

### Additional Questions (Loose Inequality `!=`)

6. Predict the output:
   ```js
   let a = 0;
   let b = false;
   console.log(a != b);
   ```

7. Predict the output:
   ```js
   let x = "";
   let y = false;
   console.log(x != y);
   ```

8. Predict the output:
   ```js
   let p = "0";
   let q = 0;
   console.log(p != q);
   ```

9. Predict the output:
   ```js
   let m = null;
   let n = undefined;
   console.log(m != n);
   ```

10. Predict the output:
    ```js
    let val1 = [];
    let val2 = 0;
    console.log(val1 != val2);
    ```

***

## 3. Strict Equality `===`

1. Stored password is `1234`, entered password is `"1234"`. Check strict equality using `===`.  
2. Two account numbers are `1234567890` and `1234567890`. Check if they are strictly equal.  
3. Feature flag is `true`, required state is `1`. Check if they are strictly equal.  
4. Database value is `null`, cache value is `undefined`. Check strict equality.  
5. Two scores are `85` and `85`. Check if they are strictly equal.

### Additional Questions (Strict Equality `===`)

6. Predict the output:
   ```js
   let a = 0;
   let b = false;
   console.log(a === b);
   ```

7. Predict the output:
   ```js
   let x = "";
   let y = false;
   console.log(x === y);
   ```

8. Predict the output:
   ```js
   let p = "0";
   let q = 0;
   console.log(p === q);
   ```

9. Predict the output:
   ```js
   let m = null;
   let n = undefined;
   console.log(m === n);
   ```

10. Predict the output:
    ```js
    let val = NaN;
    console.log(val === val);
    ```

***

## 4. Strict Inequality `!==`

1. String ID is `"101"`, number ID is `101`. Check if they are strictly not equal.  
2. Boolean status is `true`, numeric status is `1`. Check if they are strictly not equal.  
3. Password is `"abc123"`, confirm password is `"abc124"`. Check strict inequality.  
4. Server data is `null`, local data is `undefined`. Check if they are strictly not equal.  
5. Player IDs are `10` and `20`. Check if they are strictly not equal.

### Additional Questions (Strict Inequality `!==`)

6. Predict the output:
   ```js
   let a = 0;
   let b = false;
   console.log(a !== b);
   ```

7. Predict the output:
   ```js
   let x = "";
   let y = false;
   console.log(x !== y);
   ```

8. Predict the output:
   ```js
   let p = "0";
   let q = 0;
   console.log(p !== q);
   ```

9. Predict the output:
   ```js
   let m = null;
   let n = undefined;
   console.log(m !== n);
   ```

10. Predict the output:
    ```js
    let val = NaN;
    console.log(val !== val);
    ```

***

## 5. Greater Than `>`

1. Age is `20`, voting age is `18`. Check if the person can vote.  
2. Cart total is `650`, free shipping limit is `500`. Check if shipping is free.  
3. Player score is `1200`, required score is `1000`. Check if level is unlocked.  
4. Monthly income is `40000`, minimum required is `30000`. Check if loan is approved.  
5. Steps today are `11000`, target is `10000`. Check if target is exceeded.

### Additional Questions (Greater Than `>`)

6. Predict the output:
   ```js
   let a = 5;
   let b = 5;
   console.log(a > b);
   ```

7. Predict the output:
   ```js
   let x = "10";
   let y = "2";
   console.log(x > y);
   ```

8. Predict the output:
   ```js
   let p = "5";
   let q = 10;
   console.log(p > q);
   ```

9. Predict the output:
   ```js
   let m = null;
   let n = 0;
   console.log(m > n);
   ```

10. Predict the output:
    ```js
    let val = undefined;
    console.log(val > 0);
    ```

***

## 6. Less Than `<`

1. Marks are `30`, fail threshold is `35`. Check if the student has failed.  
2. Expenses are `8000`, budget is `10000`. Check if expenses are under budget.  
3. Items left are `7`, low stock limit is `10`. Check if stock is low.  
4. Vehicle speed is `40`, minimum speed is `50`. Check if vehicle is too slow.  
5. Remaining time is `4` minutes, warning limit is `5`. Check if warning is needed.

### Additional Questions (Less Than `<`)

6. Predict the output:
   ```js
   let a = 5;
   let b = 5;
   console.log(a < b);
   ```

7. Predict the output:
   ```js
   let x = "10";
   let y = "2";
   console.log(x < y);
   ```

8. Predict the output:
   ```js
   let p = null;
   let q = 1;
   console.log(p < q);
   ```

9. Predict the output:
   ```js
   let m = null;
   let n = 0;
   console.log(m < n);
   ```

10. Predict the output:
    ```js
    let val = undefined;
    console.log(val < 0);
    ```

***

## 7. Greater Than or Equal `>=`

1. Age is `18`, voting age is `18`. Check if the person is eligible to vote.  
2. Percentage is `75`, minimum required is `75`. Check if scholarship is granted.  
3. User age is `14`, minimum age is `13`. Check if subscription is allowed.  
4. Current score is `500`, minimum score is `500`. Check if player can proceed.  
5. Experience is `3` years, required is `2` years. Check if candidate is eligible.

### Additional Questions (Greater Than or Equal `>=`)

6. Predict the output:
   ```js
   let a = 5;
   let b = 5;
   console.log(a >= b);
   ```

7. Predict the output:
   ```js
   let x = null;
   let y = 0;
   console.log(x >= y);
   ```

8. Predict the output:
   ```js
   let p = undefined;
   let q = 0;
   console.log(p >= q);
   ```

9. Predict the output:
   ```js
   let m = "5";
   let n = 5;
   console.log(m >= n);
   ```

10. Predict the output:
    ```js
    let val = "10";
    let limit = 5;
    console.log(val >= limit);
    ```

***

## 8. Less Than or Equal `<=`

1. People in lift are `7`, max capacity is `8`. Check if it is safe to add one more.  
2. File size is `5` MB, max allowed is `5` MB. Check if upload is allowed.  
3. Participant age is `12`, max junior age is `12`. Check if they qualify as junior.  
4. Data used is `9.5` GB, limit is `10` GB. Check if user is within limit.  
5. Class strength is `40`, max allowed is `40`. Check if class is at valid capacity.

### Additional Questions (Less Than or Equal `<=`)

6. Predict the output:
   ```js
   let a = 5;
   let b = 5;
   console.log(a <= b);
   ```

7. Predict the output:
   ```js
   let x = null;
   let y = 0;
   console.log(x <= y);
   ```

8. Predict the output:
   ```js
   let p = undefined;
   let q = 0;
   console.log(p <= q);
   ```

9. Predict the output:
   ```js
   let m = "5";
   let n = 5;
   console.log(m <= n);
   ```

10. Predict the output:
    ```js
    let val = "3";
    let limit = 5;
    console.log(val <= limit);
    ```

***

# Part D: Logical Operators

***

## 1. Logical AND `&&`

Write a JavaScript program for each:

1. Stored username is `"admin"` and password is `1234`. Check if both are valid using `&&` and print the result.  
2. A user is logged in (`isLoggedIn = true`) and has permission (`hasPermission = true`). Check if they can access a page using `&&`.  
3. A product is in stock (`inStock = true`) and its price is less than ₹1000 (`price = 800`). Check if it can be bought using `&&`.  
4. A student has marks `75` and attendance `80`. Passing requires marks greater than `65` **and** attendance greater than `70`. Check using `&&`.  
5. Two conditions: `isWeekend = true` and `isHoliday = false`. A party happens only if both are true. Check using `&&`.

### Additional Questions (Logical AND `&&`)

6. Predict the output:
   ```js
   let a = 0;
   let b = 10;
   let result = a && b;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let x = 5;
   let y = 10;
   let result = (x > 3 && y) || 0;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let p = "Hello";
   let q = "";
   let r = "World";
   let result = p && q && r;
   console.log(result);
   ```

9. Predict the output:
   ```js
   let val = 5;
   let condition = val && (val = 0);
   console.log(condition);
   console.log(val);
   ```

10. Predict the output:
    ```js
    let x = 10;
    let y = 20;
    let result = (x && y) && (x > y);
    console.log(result);
    ```

***

## 2. Logical OR `||`

Write a JavaScript program for each:

1. A user can login with either a correct password (`passwordCorrect = true`) or a valid OTP (`otpValid = false`). Check if login is allowed using `||`.  
2. A discount applies if the user is a member (`isMember = false`) or has a coupon (`hasCoupon = true`). Check using `||`.  
3. Entry is allowed if age is above `18` (`age = 16`) **or** height is above `150` cm (`height = 155`). Check using `||`.  
4. A form is valid if either email is given (`emailGiven = true`) or phone is given (`phoneGiven = false`). Check using `||`.  
5. A game level opens if score is above `1000` (`score = 900`) **or** time bonus is collected (`timeBonus = true`). Check using `||`.

### Additional Questions (Logical OR `||`)

6. Predict the output:
   ```js
   let a = 0;
   let b = false;
   let c = "";
   let d = null;
   let e = 42;
   let result = a || b || c || d || e;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let x = "Hello" || 0;
   let y = 0 || "Hi";
   console.log(x, y);
   ```

8. Predict the output:
   ```js
   let a = 10;
   let b = 20;
   let result = (a < 5) || (b > 15);
   console.log(result);
   ```

9. Predict the output:
   ```js
   let val = 5;
   let condition = val || (val = 0);
   console.log(condition);
   console.log(val);
   ```

10. Predict the output:
    ```js
    let x = "" || 0 || false || null || undefined || "OK";
    console.log(x);
    ```

***

## 3. Logical NOT `!`

Write a JavaScript program for each:

1. A user is not banned (`isBanned = false`). Check if they can login by negating `isBanned` using `!`.  
2. A task is not completed (`isCompleted = false`). Check if it is still pending using `!`.  
3. A light is on (`isOn = true`). Check if it is off using `!`.  
4. A subscription is not active (`isActive = false`). Check if the user cannot access premium content using `!`.  
5. A file is not read‑only (`isReadOnly = false`). Check if it can be edited using `!`.

### Additional Questions (Logical NOT `!`)

6. Predict the output:
   ```js
   let a = 0;
   let b = 1;
   console.log(!a, !b);
   ```

7. Predict the output:
   ```js
   let x = "Hello";
   let y = "";
   console.log(!x, !y);
   ```

8. Predict the output:
   ```js
   let val = 5;
   let result = !val;
   console.log(result);
   ```

9. Predict the output:
   ```js
   let a = 10;
   let b = 20;
   let result = !(a && b);
   console.log(result);
   ```

10. Predict the output:
    ```js
    let x = 0;
    let y = 1;
    let result = !(x || y);
    console.log(result);
    ```

***

## 4. Mixed Logical Operators (`&&`, `||`, `!`)

Write a JavaScript program for each:

1. A user can enter if they are a member (`isMember = true`) **and** not banned (`isBanned = false`). Check using `&&` and `!`.  
2. A discount is given if the user is a student (`isStudent = true`) **or** a senior (`isSenior = false`), but not if they are banned (`isBanned = true`). Check using `||`, `&&`, and `!`.  
3. A form is valid if name is given (`nameGiven = true`) **and** (email or phone is given: `emailGiven = false`, `phoneGiven = true`). Check using `&&` and `||`.  
4. Access is allowed if (user is admin `isAdmin = true` **or** has a token `hasToken = false`) **and** not suspended (`isSuspended = false`). Check using `||`, `&&`, and `!`.  
5. A game level opens if score is above `1000` (`score = 1200`) **and** (time bonus collected `timeBonus = false` **or** extra life `extraLife = true`). Check using `&&` and `||`.

### Additional Questions (Mixed Logical Operators)

6. Predict the output:
   ```js
   let a = 0;
   let b = 10;
   let c = 20;
   let result = a || b && c;
   console.log(result);
   ```

7. Predict the output:
   ```js
   let p = true;
   let q = false;
   let r = true;
   let result = p && q || r;
   console.log(result);
   ```

8. Predict the output:
   ```js
   let x = 10;
   let y = 20;
   let result = !(x && y) || (x > 5 && y < 30) && true;
   console.log(result);
   ```

9. Predict the output:
   ```js
   let a = 5;
   let b = 0;
   let c = 10;
   let result = a && b || c;
   console.log(result);
   ```

10. Predict the output:
    ```js
    let val1 = false;
    let val2 = true;
    let val3 = false;
    let result = !(val1 || val2) && val3 || true;
    console.log(result);
    ```
---


# Part E: Increment / Decrement Operators (`++` / `--`)

## Part a:

1. A counter starts at `5`. Use the increment operator to increase it by 1 and print the new value.  
2. A player has `3` lives. Use the decrement operator to reduce one life and print the remaining lives.  
3. Start with `score = 10`. Increase the score using `++` and print it.  
4. Start with `items = 8`. Decrease the items using `--` and print it.  
5. Declare `count = 0`. Increment it twice and print the final value.

## Part b:

6. Start with `x = 5`.  
   - Create `y = x++`  
   - Print both `x` and `y`.  
   Explain why the values are different.

7. Start with `a = 5`.  
   - Create `b = ++a`  
   - Print both `a` and `b`.  
   Explain the difference from the previous question.

8. Start with `lives = 3`.  
   - Use post-decrement (`lives--`) and store the result in `previousLives`.  
   - Print both variables.

9. Start with `attempts = 0`.  
   - Use pre-increment (`++attempts`) and store the result in `currentAttempts`.  
   - Print both variables.

10. Start with `points = 100`.  
    - Increase it using `++`  
    - Then decrease it using `--`  
    - Print the final value.

## Part c:

11. Predict the output:
    ```js
    let x = 10;
    let y = x++;
    let z = ++x;
    console.log(x, y, z);
    ```

12. Predict the output:
    ```js
    let a = 5;
    let b = a-- + ++a;
    console.log(a, b);
    ```

13. Predict the output:
    ```js
    let m = 7;
    let n = --m + m++;
    console.log(m, n);
    ```

14. Predict the output:
    ```js
    let p = 3;
    let q = p++ + ++p + p;
    console.log(p, q);
    ```

15. Predict the output:
    ```js
    let val = 0;
    val = val++ + ++val;
    console.log(val);
    ```

---

# Part F: `typeof` Operator

## Part a: 

1. Declare a variable `name = "Rahul"` and print its type using `typeof`.  
2. Declare a variable `age = 25` and print its type.  
3. Declare a variable `isStudent = true` and print its type.  
4. Declare a variable `city` (without assigning a value) and print its type.  
5. Print the type of the value `null`.

## Part b:

6. Predict the output:
   ```js
   console.log(typeof 42);
   console.log(typeof "Hello");
   console.log(typeof true);
   console.log(typeof undefined);
   ```

7. Predict the output:
   ```js
   console.log(typeof null);
   console.log(typeof {});
   console.log(typeof []);
   ```

8. Predict the output:
   ```js
   console.log(typeof NaN);
   console.log(typeof Infinity);
   console.log(typeof function(){});
   ```

9. Create three variables:
   - `price = 99.99`
   - `message = "Welcome"`
   - `isActive = false`  
   Print the type of each variable with a clear message.

10. Predict the output:
    ```js
    let value = null;
    console.log(typeof value);
    console.log(typeof value === "object");
    ```

## Part c:

11. Predict the output:
    ```js
    console.log(typeof typeof 100);
    console.log(typeof typeof "Hi");
    console.log(typeof typeof true);
    ```

12. Predict the output:
    ```js
    let a = 10;
    let b = "10";
    console.log(typeof a === typeof b);
    console.log(typeof a == typeof b);
    ```

13. Predict the output:
    ```js
    console.log(typeof null === "object");
    console.log(typeof [] === "object");
    console.log(typeof {} === "object");
    ```

14. Predict the output:
    ```js
    let x;
    console.log(typeof x);
    x = null;
    console.log(typeof x);
    x = 0;
    console.log(typeof x);
    ```

15. Predict the output:
    ```js
    console.log(typeof NaN === "number");
    console.log(typeof Infinity === "number");
    console.log(typeof (1 / 0));
    ```

---

# Part G: Type Coercion

## Part a:

1. Convert the string `"25"` into a number using `Number()` and add `10` to it. Print the result.  
2. Convert the number `100` into a string using `String()` and join it with `" rupees"`. Print the result.  
3. Convert the value `0` into a boolean using `Boolean()` and print it.  
4. Convert the value `"Hello"` into a boolean and print it.  
5. Use the unary `+` operator to convert `"50"` into a number and multiply it by `2`.

## Part b:

6. Predict the output:
   ```js
   console.log("10" - 5);
   console.log("10" + 5);
   console.log("10" * 2);
   console.log("10" / 2);
   ```

7. Predict the output:
   ```js
   console.log("5" - "2");
   console.log("5" + "2");
   console.log("5" * "2");
   console.log("5" / "2");
   ```

8. Predict the output:
   ```js
   console.log(Number("123"));
   console.log(Number("123abc"));
   console.log(Number(true));
   console.log(Number(false));
   console.log(Number(null));
   console.log(Number(undefined));
   ```

9. Predict the output:
   ```js
   console.log(Boolean(0));
   console.log(Boolean(""));
   console.log(Boolean("0"));
   console.log(Boolean([]));
   console.log(Boolean({}));
   console.log(Boolean(null));
   ```

10. Predict the output:
    ```js
    console.log(String(100));
    console.log(String(true));
    console.log(String(null));
    console.log(String(undefined));
    console.log(100 + "");
    ```

## Part c:

11. Predict the output:
    ```js
    console.log("5" + 3 + 2);
    console.log(5 + 3 + "2");
    console.log("5" - 3 + 2);
    console.log(5 - "3" + "2");
    ```

12. Predict the output:
    ```js
    console.log(true + true);
    console.log(true + false);
    console.log(true + "false");
    console.log(false + "true");
    ```

13. Predict the output:
    ```js
    console.log(null + 5);
    console.log(undefined + 5);
    console.log(null + "5");
    console.log(undefined + "5");
    ```

14. Predict the output:
    ```js
    console.log([] + []);
    console.log([] + {});
    console.log({} + []);
    console.log({} + {});
    ```

15. Predict the output:
    ```js
    let a = "10";
    let b = 5;
    let c = a + b;
    let d = a - b;
    let e = +a + b;
    console.log(c, typeof c);
    console.log(d, typeof d);
    console.log(e, typeof e);
    ```

16. Predict the output:
    ```js
    console.log(!!"Hello");
    console.log(!!"");
    console.log(!!0);
    console.log(!!1);
    console.log(!!null);
    console.log(!!undefined);
    ```

17. Predict the output:
    ```js
    console.log(Number(""));
    console.log(Number(" "));
    console.log(Number("0"));
    console.log(Number("  25  "));
    console.log(Number("25px"));
    ```

18. Predict the output:
    ```js
    let val1 = "5";
    let val2 = 2;
    console.log(val1 + val2);
    console.log(+val1 + val2);
    console.log(val1 - val2);
    console.log(val1 * val2);
    console.log(val1 / val2);
    ```

---

# Bonus Mixed Practice Questions:

19. Predict the output:
    ```js
    let count = 5;
    console.log(typeof count++);
    console.log(count);
    console.log(typeof ++count);
    console.log(count);
    ```

20. Predict the output:
    ```js
    let x = "10";
    let y = ++x;
    console.log(x, y, typeof x, typeof y);
    ```

21. Predict the output:
    ```js
    let a = "5";
    let b = a++;
    console.log(a, b, typeof a, typeof b);
    ```

22. Predict the output:
    ```js
    console.log(typeof (1 + "2"));
    console.log(typeof (1 - "2"));
    console.log(typeof (1 * "2"));
    console.log(typeof (1 / "2"));
    ```

23. Predict the output:
    ```js
    let val = null;
    console.log(typeof val);
    console.log(val + 1);
    console.log(val - 1);
    console.log(val * 1);
    console.log(Boolean(val));
    ```

---

**Remember**  
- Focus on understanding **when** and **why** JavaScript converts types automatically.  
- Pay special attention to the difference between `+` (concatenation) and other arithmetic operators.  
- Remember: `typeof null` is a famous historical quirk.  
- Practice predicting outputs before running the code — this builds strong intuition.
```



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/03.Control_Structures_Conditionals/Assignment.md`

# Assignment : Conditional Statements

---

### A] `if` Statement 

1. Write a program to check if a number is divisible by 5. If yes, print “Divisible by 5”.

2. Check if a person’s age is greater than or equal to 60. If true, print “Senior Citizen”.

3. Write a program that checks if a given number is greater than 100. If yes, print “Big Number”.

4. Check if the temperature is less than 10. If true, print “Very Cold”.

5. Write a program to check if a student scored full marks (100). If yes, print “Perfect Score”.

6. Check if a number is negative. If it is, print “Negative Number”.

7. Write a program that checks if a user has entered an empty string. If the string is empty, print “No input provided”.

8. Check if a given year is divisible by 100. If yes, print “Century Year”.

9. Write a program to check if a number is both positive and even using a single `if` condition. If true, print “Positive Even Number”.

10. Check if the value of a variable `marks` is greater than or equal to 35 **and** less than or equal to 100. If true, print “Valid Marks”.

---

### B] `if...else` Statement 

1. Write a program to check whether a number is even or odd.

2. Check if a person is eligible to vote (age ≥ 18). Print “Eligible” or “Not Eligible”.

3. Write a program that checks whether a number is positive or negative.

4. Check if a student has passed or failed based on marks (pass mark = 35).

5. Write a program to check whether a given character is an uppercase letter or not.  
   (Hint: Use character comparison)

6. Check if a number is divisible by 3 or not. Print appropriate messages.

7. Write a program that takes a password as input. If the password is “admin123”, print “Login Successful”, otherwise print “Incorrect Password”.

8. Check whether a given year is a leap year or not using the basic rule (divisible by 4).

9. Write a program to find the greater of two numbers using `if...else`.

10. Check if a number is positive, negative, or zero using only `if...else` (you may use nested or multiple conditions carefully).


**Assignment: `if...else if...else` & Nested `if` Statements**

---

### C] `if...else if...else` Statement 


1. Write a program that takes a month number (1–12) and prints the corresponding season:  
   Winter (12, 1, 2), Summer (3, 4, 5), Monsoon (6, 7, 8), Autumn (9, 10, 11).

2. Create a simple tax calculator based on income:  
   Income < 3,00,000 → No tax  
   3,00,000 – 7,00,000 → 5% tax  
   7,00,000 – 10,00,000 → 10% tax  
   Above 10,00,000 → 15% tax  
   Print the tax amount.

3. Write a program that checks a student’s score and prints:  
   “Outstanding” (90 and above), “Good” (70–89), “Average” (40–69), “Needs Improvement” (below 40).

4. Check the speed of a vehicle and print:  
   “Slow” (below 40), “Normal” (40–80), “Fast” (above 80).

5. Write a program that checks a person’s height (in cm) and prints:  
   “Short” (< 150), “Average” (150–170), “Tall” (> 170).

6. Check the day number (1–7) and print whether it is a Weekday or Weekend  
   (1 to 5 = Weekday, 6 and 7 = Weekend).

7. Write a program that calculates electricity bill based on units:  
   0–50 units → ₹2 per unit  
   51–150 units → ₹4 per unit  
   Above 150 units → ₹6 per unit  
   Print the total bill.

8. Create a program that checks a student’s attendance percentage and prints:  
   “Excellent” (≥ 90), “Good” (75–89), “Satisfactory” (50–74), “Poor” (< 50).

9. Write a program that takes three subject marks and finds the highest mark among them using `if...else if...else`.

10. Check a number and print one of the following:  
    “Positive Even”, “Positive Odd”, “Negative Even”, “Negative Odd”, or “Zero”.

---


### D] Nested `if` Statement 


1. Check if a number is greater than 10.  
   If yes, then check whether it is divisible by 3 and print the appropriate message.

2. Write a program that first checks if a person is 18 or older.  
   If yes, then check if they have a voter ID. Print “Can Vote” only if both conditions are true.

3. Check if a student has scored 40 or more marks.  
   If yes, then check if the score is 80 or above and print “Passed with Distinction”.

4. Create a simple ATM system:  
   First check if the PIN is correct.  
   If PIN is correct, then check if the account balance is sufficient for withdrawal.

5. Write a program that checks if a year is divisible by 4.  
   If yes, then further check if it is divisible by 100.  
   If it is divisible by 100, then check if it is also divisible by 400 to confirm it is a leap year.

6. Check if a user has entered a valid email (contains “@”).  
   If yes, then check if the email ends with “.com”.  
   If both are true, then check if the length of the email is greater than 10 characters and print “Valid Email”.

7. Write a program for online shopping:  
   First check if the cart total is ₹1000 or more.  
   If yes, then check if the user is a premium member.  
   If the user is premium, give 20% discount, otherwise give 10% discount.  
   Finally print the final amount after discount.

8. Check if a number is positive.  
   If yes, then check whether it is even.  
   If it is even, then further check if it is divisible by 4 and print “Positive Even and Divisible by 4”.

9. Create a job eligibility checker with multiple conditions:  
   First check if age is between 21 and 30.  
   If age is valid, then check if the candidate has a graduation degree.  
   If the degree is present, then check if the candidate has at least 2 years of experience.  
   Print “Eligible for Interview” only if all three conditions are true.

10. Write a nested program for exam eligibility:  
    First check if the student is present.  
    If present, then check if internal marks are ≥ 30.  
    If internal marks are valid, then check if external marks are ≥ 35.  
    Print “Eligible for Final Exam” only when all conditions are satisfied.

---

### E] `switch` Statement – 10 Questions

1. Write a program that takes a month number (1–12) and prints the number of days in that month using `switch`  
   (Hint: Consider 28/29 for February as 28 for simplicity).

2. Write a program that checks a character and prints whether it is a vowel or consonant using `switch`.

3. Create a program that takes a number from 1 to 4 and prints the season using multiple cases together:  
   1 or 2 → Winter  
   3 or 4 → Summer

4. Write a program using `switch (true)` to assign class based on marks:  
   ≥ 75 → Distinction  
   ≥ 60 → 1st class  
   ≥ 50 → 2nd class  
   ≥ 35 → 3rd class  
   below 35 → Failed

5. Create a nested `switch` program:  
   First take a role (“admin” or “user”).  
   If role is “admin”, then take an action (“create”, “edit”, “delete”) and print the corresponding message.  
   If role is “user”, print “Limited Access”.

6. Predict and explain the output of the following code. Then correct it so that only one message is printed:
```js
let fruit = "mango";

switch (fruit) {
  case "apple":
    console.log("Apple is red");
  case "mango":
    console.log("Mango is yellow");
  case "banana":
    console.log("Banana is yellow");
  default:
    console.log("Unknown fruit");
}
```

7. Write a program that takes a value which can be either a number or a string (`0`, `"0"`, `false`, `null`, `undefined`) and uses `switch` to correctly identify each one. Explain why some values may not match as expected.

8. Create a tricky calculator using `switch` that supports these operations:  
   `+`, `-`, `*`, `/`, `%`, and also `**` (exponentiation).  
   Handle division by zero properly inside the corresponding case.

9. Write a program using `switch` that takes a date (day number of the month) and prints:  
   “Beginning of the month” (1–10)  
   “Middle of the month” (11–20)  
   “End of the month” (21–31)  
   Use `switch (true)` technique for range checking.

10. Create a multi-level nested `switch` program for an online food ordering system:  
    First select Category: `"veg"` or `"nonveg"`.  
    Then select Item based on category.  
    Finally select Size: `"half"` or `"full"` and print the final order summary with price.

---

### F] Ternary Operator Questions  


1. Write a ternary operator to check whether a given number is divisible by 7. If yes, return `"Divisible by 7"`, otherwise `"Not Divisible by 7"`.

2. Using ternary operator, check if the temperature is greater than or equal to 30. Return `"Hot Day"` or `"Pleasant Day"`.

3. Write a ternary expression that checks if a string is empty. Return `"Empty String"` if it is empty, otherwise `"String has content"`.


4. Using nested ternary, check a person’s age and return:  
   - `"Child"` (age < 13)  
   - `"Teenager"` (13–19)  
   - `"Adult"` (20 and above)

5. Write a nested ternary to find the greater of three numbers (`a`, `b`, `c`) without using `Math.max`.

6. Create a nested ternary that classifies a student’s marks as:  
   - `"Distinction"` (≥ 75)  
   - `"First Class"` (60–74)  
   - `"Second Class"` (50–59)  
   - `"Pass"` (35–49)  
   - `"Fail"` (< 35)

7. Write a single nested ternary expression that returns one of the following based on a number:  
   `"Positive Even"`, `"Positive Odd"`, `"Negative Even"`, `"Negative Odd"`, or `"Zero"`.

8. Using only nested ternary operators, implement the full leap year logic  
   (divisible by 4 **and** (not divisible by 100 **or** divisible by 400)) and return `"Leap Year"` or `"Not a Leap Year"`.

9. Convert the following decision tree into **one single nested ternary** expression:  
   ```
   if (role === "admin") {
     if (action === "delete") → "Admin Delete"
     else if (action === "edit") → "Admin Edit"
     else → "Admin Other"
   } else if (role === "user") {
     if (action === "view") → "User View"
     else → "User Restricted"
   } else {
     → "Invalid Role"
   }
   ```

10. Write a complex nested ternary that calculates discount and final amount based on these rules:  
    - Cart total ≥ 5000 → 20% discount  
    - Cart total ≥ 2000 → 10% discount  
    - Cart total ≥ 1000 → 5% discount  
    - Otherwise → 0% discount  
    Return both the discount percentage and the final payable amount in a single expression (you may return an object or a formatted string).



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/04.Control_Structures_Loop/Assignement.md`

# Assignment : Loops in JavaScript

---

## Part I] - For Loop

1. Given an array of temperatures `[28, 32, 25, 40, 18, 35]`, use a `for` loop to count how many days were hotter than 30°C.  
2. Write a `for` loop that calculates the sum of all digits of a given number (example: 4729 → 4+7+2+9 = 22).  
3. Create a `for` loop that prints only the numbers between 1 and 100 that are divisible by both 3 and 5, but not by 7.  
4. Given the string `"JavaScript"`, use a `for` loop to create a new string that contains only the consonants (remove vowels).  
5. Write a `for` loop that finds the second-largest number in an array of positive integers without using any sorting method.  
6. Use a `for` loop to check whether a given number is a perfect number (a number equal to the sum of its proper divisors). Example: 28.  
7. Print the following series using a single `for` loop:  
   `1 2 4 8 16 32 64 128` 
8. Write a `for` loop that prints the first 20 Fibonacci numbers (starting with 0 and 1).
9. Given an array of student scores `[45, 78, 90, 32, 56, 88]`, use a `for` loop to calculate the average and also count how many students scored above the average.  
10. Write a `for` loop that converts a decimal number to its binary representation (without using built-in methods like `toString(2)`).

---

### Part I-a] `break` inside a  `for` Loop

1. Write a `for` loop that searches for the first occurrence of the number 7 in an array. As soon as it finds 7, print its index and stop the loop using `break`.  
2. Simulate a simple password checker: keep asking the user for a password (using a `for` loop that runs maximum 5 times). If the correct password is entered, print “Access granted” and `break`. If all 5 attempts fail, print “Account locked”.  
3. Write a `for` loop that adds numbers from 1 onwards until the sum exceeds 100. Print the last number that was added before the sum crossed 100 and stop using `break`.  
4. Given an array of names, use a `for` loop to find the first name that starts with the letter “S”. Print that name and immediately stop the loop with `break`.  
5. Create a `for` loop that prints numbers from 1 to 50. Stop completely (`break`) as soon as you encounter a number that is both a perfect square and greater than 20.

---

### Part I-b] `continue` inside a `for` Loop

1. Print all numbers from 1 to 30, but skip every number that is divisible by 4 using `continue`.  
2. Given an array of mixed positive and negative numbers, use a `for` loop with `continue` to calculate the sum of only the positive numbers.  
3. Write a `for` loop that prints every character of the string `"Hello World"`, but skips all spaces using `continue`.  
4. Print the multiplication table of 6 from 1 to 12, but skip the rows where the product is divisible by 5 (use `continue`).  
5. Given an array of ages `[12, 18, 25, 15, 30, 17, 22]`, use a `for` loop with `continue` to print only the ages of people who are eligible to vote (age ≥ 18).


### Part I-c] `Reverse` For Loop

1. Write a reverse `for` loop that prints all numbers from 50 down to 1 that are divisible by 3 but **not** divisible by 9.  

2. Given an array `[12, 45, 7, 23, 56, 89, 34]`, use a reverse `for` loop to find the largest number that is less than 50 (do **not** use any built-in methods).  

3. Write a reverse `for` loop that calculates the product of all odd digits of a given number (example: 4729 → 7 × 9 = 63).  

4. Given the string `"Programming"`, use a reverse `for` loop to create a new string that contains only the consonants in reverse order.  

5. Write a reverse `for` loop that prints the first 15 Fibonacci numbers in **reverse order** (starting from the 15th number down to 0).  

6. Use a reverse `for` loop to check whether a given number is a palindrome by comparing digits from both ends (without converting the number to a string).  

7. Given an array of temperatures `[32, 28, 41, 19, 35, 27, 38]`, use a reverse `for` loop to count how many days were colder than 30°C, starting from the last day.  

8. Write a reverse `for` loop that converts a decimal number to its binary representation but prints the binary digits in reverse order (example: 13 → 1011 becomes 1101).  

9. **(Reverse For Loop + `break`)**  
Given an array `[90, 85, 70, 95, 60, 88, 75]`, use a reverse `for` loop to find the first score (starting from the end) that is greater than 80. Print that score and its index, then stop the loop using `break`.  

10. **(Reverse For Loop + `continue`)**  
Write a reverse `for` loop that prints numbers from 40 down to 1, but skips every number that is a perfect square using `continue`.


### Part I-d] `Nested For Loop` Questions

1. Print the following right-triangle number pattern using nested `for` loops (without hard-coding any row):
```
1
2 3
4 5 6
7 8 9 10
```

2. Print the following right-triangle alphabet pattern using nested `for` loops (without hard-coding any row):
```
A
A B
A B C
A B C D
A B C D E
```

3. Print this hollow right-triangle star pattern using nested loops:
```
*
* *
*   *
*     *
* * * * *
```

4. Print the following reverse right-angle star pattern using nested `for` loops:
```
*****
****
***
**
*
```

5. Print the following reverse right-angle pattern where each row contains the row number repeated, using nested loops:
```
5 5 5 5 5
4 4 4 4
3 3 3
2 2
1
```


6. Print this reverse right-angle number pattern using nested `for` loops:
```
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1
```

7. Print the following reverse right-angle pattern of consecutive numbers using nested loops:
```
15 14 13 12 11
10  9  8  7
 6  5  4
 3  2
 1
```

8. Print this reverse right-angle hollow star pattern (only the borders should have stars) using nested `for` loops:
```
* * * * *
*     *
*   *
* *
*
```

9. Using nested `for` loops, print a 5×5 square of stars (`*`) but skip printing a star whenever the row number equals the column number (i.e., leave the main diagonal empty).

10. Write nested `for` loops that print the multiplication table of numbers from 1 to 5, but only show the products that are even. (Each table should start on a new line.)


11. Given a positive integer `n`, use nested `for` loops to print an `n × n` matrix where each cell contains the absolute difference of its row and column indices (0-based or 1-based — your choice, but be consistent).

12. Using nested `for` loops, generate and print all unique pairs `(i, j)` such that `1 ≤ i < j ≤ 10` and `i + j` is a perfect square. Print each pair on a new line.


13. Print the following diamond number pattern for `n = 5` using nested loops (no extra spaces or characters allowed beyond what’s shown):
```
    1
   121
  12321
 1234321
123454321
 1234321
  12321
   121
    1
```

14. Write nested `for` loops that print a 6×6 matrix filled with consecutive numbers starting from 1, but in spiral order (clockwise, starting from top-left).  
   Example start of the matrix:
```
 1  2  3  4  5  6
20 21 22 23 24  7
19 32 33 34 25  8
18 31 36 35 26  9
17 30 29 28 27 10
16 15 14 13 12 11
```

16. Using only nested `for` loops (no arrays or built-in reverse methods), print the Pascal’s Triangle up to 8 rows. Each row should be properly spaced so the triangle looks centered.

16. Given two positive integers `rows` and `cols`, use nested `for` loops to print a matrix where:  
    - The border cells contain the value `1`  
    - All inner cells contain the value `0`  
    - Additionally, if a cell’s row index + column index is divisible by 3, force the value to `2` (even if it is on the border).

---


# Part II: While Loop

### Q1. Print Numbers
Write a `while` loop to print numbers from 1 to 10.

### Q2. Sum of Natural Numbers
Write a `while` loop to calculate the sum of the first 10 natural numbers.

### Q3. Multiplication Table
Write a `while` loop to print the multiplication table of a given number from 1 to 10.

**Example:**
Input: 5

Output:
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50

### Q4. Count the Digits
Write a `while` loop to count the total number of digits in a given positive integer.

**Example:**
Input: 58372
Output: 5

### Q5. Reverse a Number
Write a `while` loop to reverse the digits of a given positive integer.

**Example:**
Input: 12345
Output: 54321

### Q6. Sum of Digits
Write a `while` loop to calculate the sum of all digits of a given number.

**Example:**
Input: 4729
Output: 22

### Q7. Print Numbers with Conditions
Write a `while` loop to print all numbers between 1 and 100 that are divisible by both 3 and 5 but not by 7.

### Q8. Calculate Factorial
Write a `while` loop to calculate the factorial of a given non-negative integer.

**Example:**
Input: 5
Output: 120

### Q9. Check a Palindrome Number
Write a `while` loop to check whether a given number is a palindrome without converting it into a string.

**Example:**
Input: 121
Output: Palindrome number

### Q10. Convert Decimal to Binary
Write a `while` loop to convert a positive decimal integer into its binary representation without using built-in methods such as `toString(2)`.

**Example:**
Input: 13
Output: 1101

---

# Part III: Do-While Loop

### Q1. Print Numbers in Reverse
Write a `do-while` loop to print numbers from 10 down to 1.

### Q2. Print Even Numbers
Write a `do-while` loop to print all even numbers between 1 and 20.

### Q3. Sum of Natural Numbers
Write a `do-while` loop to calculate the sum of the first `n` natural numbers.

**Example:**
Input: 5
Output: 15

### Q4. Product of Digits
Write a `do-while` loop to calculate the product of all digits of a given positive integer.

**Example:**
Input: 234
Output: 24

### Q5. Find the First Digit
Write a `do-while` loop to find the leftmost digit of a given positive integer.

**Example:**
Input: 58372
Output: 5

### Q6. Calculate a Power
Write a `do-while` loop to calculate the power of a number without using `Math.pow()` or the exponentiation operator `**`.

**Example:**
Input: Base = 3, Exponent = 4
Output: 81

### Q7. Print Multiples with Conditions
Write a `do-while` loop to print all numbers between 1 and 100 that are divisible by 4 but not by 8.

### Q8. Check a Palindrome Number
Write a `do-while` loop to check whether a given positive integer is a palindrome without converting it into a string.

**Example:**
Input: 1221
Output: Palindrome number

### Q9. Find the Greatest Common Divisor (GCD)
Write a `do-while` loop to find the greatest common divisor of two positive integers using the Euclidean algorithm.

**Example:**
Input: 48, 18
Output: 6

### Q10. Convert Decimal to Binary
Write a `do-while` loop to convert a non-negative decimal integer into binary without using built-in conversion methods.

**Example:**
Input: 13
Output: 1101

**Challenge:** Handle the input `0` correctly as well.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/05.functions_and_scope/01. Assignment_on_functions.md`

# Assignment : JavaScript Functions

---

### 1. Conceptual Understanding
What is a function in JavaScript? List any **four** advantages of using functions in a program.

### 2. Function Declaration
Write a function declaration named `greetStudent` that takes one parameter `name` and returns the string:  
`"Hello [name], welcome to CodingGita!"`  
Call the function with two different names and display the output.

### 3. Hoisting
Explain what is meant by **hoisting** in the context of function declarations.  
Write a code example that shows a function declaration being called **before** it is defined, and explain why it works.

### 4. Function Expression
Convert the following function declaration into a **function expression** and store it in a variable named `calculateAverage`:
```javascript
function calculateAverage(a, b, c) {
    return (a + b + c) / 3;
}
```
Then call the function with the values 80, 90 and 70 and print the result.

### 5. Parameters vs Arguments
Differentiate between **parameters** and **arguments** with the help of a suitable example.  
Identify the parameters and arguments in the following code:
```javascript
function multiply(x, y) {
    return x * y;
}
console.log(multiply(12, 5));
```

### 6. Return Statement
Write a function named `isEven` that takes one number as input and returns `true` if the number is even, otherwise returns `false`.  
Test the function with the numbers 24 and 17.

### 7. Multiple Parameters
Create a function declaration named `findPercentage` that accepts two parameters: `obtainedMarks` and `totalMarks`.  
The function should return the percentage.  
Call the function with the values 456 and 500 and display the result.

### 8. Function Without Return
What value does a function return if it does **not** contain a `return` statement?  
Write a short program that demonstrates this behaviour.

### 9. Practical Application – Simple Interest
Write a function expression named `calculateSimpleInterest` that takes three parameters: `principal`, `rate` and `time`.  
The function should calculate and return simple interest using the formula:  
`SI = (principal × rate × time) / 100`  
Call the function with principal = 10000, rate = 5 and time = 2 and print the result.

### 10. Mixed Concept Question
a) State one major difference between a **function declaration** and a **function expression**.  
b) Write a function (either declaration or expression) that takes a student’s name and marks as parameters and returns a message in this format:  
`"Student [name] has scored [marks] marks."`  
Call the function with any two different students.

---

### 11. Function Scope
a) Explain the difference between **local scope** and **global scope** with respect to functions.  
b) Write a program that demonstrates the following:
- A function `displayAge` that declares a local variable `age = 20` and prints it.
- Try printing `age` outside the function and observe/explain the error.
- Declare a global variable `course = "JavaScript"` and write a function that prints the value of `course`.

### 12. Combining Multiple Concepts
Write a function declaration named `analyzeStudent` that takes four parameters: `name`, `m1`, `m2`, and `m3`.  
Inside the function:
- Calculate the total marks
- Calculate the average
- Return a readable string in this format:  
  `"[name] scored total [total] with average [average]"`

Call the function with at least two different students and display the results.

### 13. Nested Functions
a) What is a nested function?  
b) Write a function `studentReport` that takes a student’s name and three subject marks.  
Inside it, create an inner function `total` that calculates the sum of the three marks.  
The outer function should return a string like:  
`"[name] total marks: [total]"`

Call `studentReport` with one set of values and print the result.

### 14. Practical – Report Card Generator
Write a function named `generateReport` that takes four parameters: `name`, `m1`, `m2`, `m3`.  
The function should calculate and return a well-formatted report containing:
- Student name
- Total marks
- Average
- Result (`"Pass"` if average ≥ 40, otherwise `"Fail"`)

Call the function with two different students and display both reports.

### 15. Practical – Multiple Utility Functions
Create the following functions (you may use either declarations or expressions):

1. `sumOfThree(a, b, c)` → returns the sum of three numbers  
2. `averageOfTwo(x, y)` → returns the average of two numbers  
3. `maxOfTwo(a, b)` → returns the larger of two numbers  
4. `fullName(first, last)` → returns the full name  

Test each function with suitable values and print the results.

### 16. Practical – Grade Calculator
Write a function expression named `calculateGrade` that takes a student’s percentage as input and returns the grade according to the following rules:
- ≥ 90 → `"A+"`
- ≥ 80 → `"A"`
- ≥ 70 → `"B"`
- ≥ 60 → `"C"`
- ≥ 40 → `"D"`
- < 40 → `"F"`

Test the function with percentages: 95, 82, 67, 45, and 32.

### 17. Practical – Shopping Discount
Write a function declaration named `calculateFinalPrice` that takes two parameters: `price` and `discountPercent`.  
The function should return the final price after applying the discount.  
Formula: `finalPrice = price - (price × discountPercent / 100)`

Call the function with:
- price = 2500, discount = 15
- price = 1200, discount = 10

### 18. Practical – Temperature Converter
Write two function expressions:
1. `celsiusToFahrenheit(c)` → converts Celsius to Fahrenheit  
   Formula: `(c × 9/5) + 32`
2. `fahrenheitToCelsius(f)` → converts Fahrenheit to Celsius  
   Formula: `(f - 32) × 5/9`

Test both functions with at least two values each.

### 19. Mixed Advanced Question
a) Can a function expression be called before it is defined? Why or why not?  
b) Write a nested function example of your own (different from question 13) that demonstrates an outer function calling an inner function and returning a useful result.

### 20. Challenge Question (Combining Everything)
Write a complete program that does the following:

1. Create a function `processStudent(name, m1, m2, m3)` that:
   - Calculates total and average using an **inner function**
   - Determines Pass/Fail
   - Returns a complete report string

2. Call this function for three different students and print their reports.

3. Additionally, create a separate function `compareAverages(avg1, avg2)` that returns which average is higher (or if they are equal).

---

**Submission Guidelines**
- Write clean, properly indented code.
- Add comments wherever necessary.
- Test every function with the given or additional values.
- Clearly show the output of each function call.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/05.functions_and_scope/02. Assignment_on_scopes.md`


# JavaScript Assignment: Scope and Hoisting

---

## Section 1: What Is Scope? (5 Questions)

### Q1.
Consider the following code:

```js
var city = "Surat";
function display() {
    var country = "India";
    console.log(city);
    console.log(country);
}
display();
```

Answer the following:
- Which variable is declared in the global scope?
- Which variable is declared inside the function?
- Can both variables be accessed inside `"display()"`?

### Q2.
Predict the output:

```js
var price = 500;
function calculate() {
    var tax = 50;
    console.log(price + tax);
}
calculate();
console.log(price);
```

### Q3.
Identify the scope of each variable:

```js
var college = "ABC College";
function student() {
    var name = "Rahul";
    var age = 20;
}
function teacher() {
    var subject = "JavaScript";
}
```

Classify `"college"`, `"name"`, `"age"`, and `"subject"` as global or function-scoped variables.

### Q4.
What will happen when you execute this code? Explain why.

```js
function first() {
    var number = 100;
}
function second() {
    console.log(number);
}
first();
second();
```

### Q5.
Write a JavaScript program that:
- Declares one variable in the global scope.
- Declares another variable inside a function.
- Prints both variables inside the function.
- Prints the global variable outside the function.

---

## Section 2: Global Scope (5 Questions)

### Q6.
Predict the output:

```js
var game = "Cricket";
function play() {
    console.log("I like " + game);
}
play();
console.log(game);
```

### Q7.
What will be the output?

```js
var language = "English";
function showLanguage() {
    console.log(language);
}
function changeLanguage() {
    language = "Gujarati";
}
showLanguage();
changeLanguage();
showLanguage();
console.log(language);
```

Explain why the output changes.

### Q8.
Find the error, if any:

```js
function displayMarks() {
    console.log(marks);
}
var marks = 75;
displayMarks();
```

Will this code produce an error? Explain your answer.

### Q9.
Predict the output:

```js
var color = "Red";
function showColor() {
    var message = "Favorite color: ";
    console.log(message + color);
}
showColor();
console.log(color);
console.log(message);
```

Which statement causes an error, and why?

### Q10.
Write a program that declares a global variable named `"school"` with the value `"Sunrise School"`.

Create two functions:
- `"showSchool()"` should print the school name.
- `"updateSchool()"` should change the global variable to `"Green Valley School"`.

Call both functions in an appropriate order and print the final value of `"school"`.

---

## Section 3: Function Scope (5 Questions)

### Q11.
Predict the output:

```js
function calculateTotal() {
    var first = 100;
    var second = 200;
    console.log(first + second);
}
calculateTotal();
console.log(first);
```

Explain the behavior of the last statement.

### Q12.
Find and explain the error:

```js
function employee() {
    var salary = 30000;
}
employee();
console.log(salary);
```

### Q13.
What will be the output?

```js
var number = 15;
function test() {
    var number = 25;
    console.log(number);
}
test();
console.log(number);
```

Why doesn't the value printed inside the function change the global variable?

### Q14.
Consider this code:

```js
function calculate() {
    var result = 40;
    result = result + 10;
    console.log(result);
}
calculate();
calculate();
```

Answer the following:
- What is the output?
- Is a new local variable created each time the function is called?
- Does the local variable remain accessible after the function finishes executing?

### Q15.
Write a function named `"calculateArea()"` that:
- Declares a local variable `"length"` with the value `8`.
- Declares a local variable `"width"` with the value `4`.
- Calculates and prints the area of a rectangle.
- Does not make either variable accessible outside the function.

---

## Section 4: No Block Scope with `"var"` (5 Questions)

### Q16.
Predict the output:

```js
if (10 > 5) {
    var result = "Success";
}
console.log(result);
```

Explain why `"result"` is accessible outside the `"if"` block.

### Q17.
What will be printed?

```js
var number = 1;
if (true) {
    var number = 2;
}
console.log(number);
```

Why does the output differ from what you might expect if the block had its own scope?

### Q18.
Predict the output:

```js
var message = "Start";
{
    var message = "End";
}
console.log(message);
```

Does the standalone block create a separate scope for `"var"`?

### Q19.
Find the output and explain the variable's scope:

```js
if (false) {
    var result = 100;
}
console.log(result);
```

Does the condition being `"false"` prevent the `"var"` declaration from being hoisted?

### Q20.
Rewrite the following code so that the variable `"secret"` cannot be accessed outside the `"if"` block. Use a variable declaration that supports block scope.

```js
if (true) {
    var secret = "Hidden";
}
console.log(secret);
```

Explain why your solution works.

---

## Section 5: Block Scope with Loops (5 Questions)

### Q21.
Predict the complete output:

```js
for (var number = 2; number <= 6; number += 2) {
    console.log(number);
}
console.log("Final:", number);
```

Explain why `"number"` can be accessed after the loop.

### Q22.
What will be printed?

```js
var count = 10;
for (var count = 1; count <= 3; count++) {
    console.log(count);
}
console.log("Count:", count);
```

Explain what happens to the original value of `"count"`.

### Q23.
Predict the output:

```js
var i = 5;
while (i > 2) {
    console.log(i);
    i--;
}
console.log("After loop:", i);
```

Is `"i"` accessible after the loop? Why?

### Q24.
Find the error, if any:

```js
for (var item = 1; item <= 3; item++) {
    console.log("Item:", item);
}
console.log("Last item:", item);
```

Does the final statement cause an error? What value does `"item"` contain?

### Q25.
Rewrite the following loop so that the loop variable is not accessible outside the loop. Use a declaration that provides block scope.

```js
for (var step = 1; step <= 4; step++) {
    console.log(step);
}
console.log(step);
```

Explain the difference between your solution and the original code.

---

## Section 6: Function Scope Inside Loops (5 Questions)

### Q26.
Predict the output:

```js
function calculate() {
    for (var number = 1; number <= 3; number++) {
        console.log(number * 10);
    }
    console.log("Final:", number);
}
calculate();
```

Explain why `"number"` is accessible after the loop but not outside the function.

### Q27.
Identify which statements cause errors:

```js
function student() {
    for (var marks = 60; marks <= 80; marks += 10) {
        console.log(marks);
    }
    console.log(marks);
}
student();
console.log(marks);
```

Explain your answer for each occurrence of `"marks"`.

### Q28.
Predict the output:

```js
function test() {
    var value = 5;
    while (value < 8) {
        console.log(value);
        value++;
    }
    console.log("Final value:", value);
}
test();
```

How many times does the loop execute?

### Q29.
Find and explain the error:

```js
function calculate() {
    for (var i = 1; i <= 2; i++) {
        console.log(i);
    }
}
console.log(i);
calculate();
```

Why does the order of these statements matter?

### Q30.
Write a function named `"printNumbers()"` that:
- Uses a `"for"` loop to print numbers from 1 to 5.
- Declares the loop variable using `"var"`.
- Prints the loop variable again after the loop, inside the function.
- Demonstrates that the loop variable cannot be accessed outside the function.

Write the function call and the statement that attempts to access the variable outside the function. Explain the expected error.

---

## Section 7: Hoisting with `"var"` (5 Questions)

### Q31.
Predict the output:

```js
console.log(score);
var score = 90;
console.log(score);
```

Explain why the first statement does not produce a `"ReferenceError"`.

### Q32.
What will be the output?

```js
var a = 10;
function test() {
    console.log(a);
    var a = 20;
    console.log(a);
}
test();
```

Why doesn't the first `"console.log()"` print the global value of `"a"`?

### Q33.
Identify which statements produce `"undefined"` and explain why:

```js
console.log(first);
console.log(second);
var first = 100;
var second = 200;
console.log(first);
console.log(second);
```

### Q34.
Predict the output:

```js
function calculate() {
    console.log(total);
    var total = 50;
    console.log(total);
}
calculate();
```

Rewrite the code in a way that represents how the variable declaration is handled during hoisting.

### Q35.
Find and explain the issue:

```js
var price = 100;
function showPrice() {
    console.log(price);
    var price = 500;
}
showPrice();
console.log(price);
```

Answer the following:
- What does the first `"console.log()"` inside the function print?
- What does the final `"console.log()"` print?
- How does hoisting affect the local variable `"price"`?

---


## Section 8: Function Declaration Hoisting (5 Questions)

### Q36.
Predict the output:
```js
sayHello();
function sayHello() {
    console.log("Hello from CodingGita");
}
```
Explain why this works even though the function is called before it is written.

### Q37.
What will be the output? Explain the difference from a normal `var` variable.
```js
display();
function display() {
    console.log("Function is hoisted completely");
}
```

### Q38.
Find and explain the issue (if any):
```js
greet();
var greet = function() {
    console.log("Hi");
};
```
Why does this behave differently from a function declaration?

### Q39.
Predict the output:
```js
console.log(typeof myFunc);
function myFunc() {
    return "I am hoisted";
}
console.log(myFunc());
```

### Q40.
Write a small program that:
- Calls a function **before** its declaration.
- The function prints a message using a global variable.
- Demonstrates that the entire function (name + body) is available due to hoisting.

---

## Section 9: Scope Chain (5 Questions)

### Q41.
Predict the output and explain the lookup process:
```js
var institute = "CodingGita";
function department() {
    var dept = "CSE";
    function batch() {
        var year = 2025;
        console.log(year);
        console.log(dept);
        console.log(institute);
    }
    batch();
}
department();
```

### Q42.
What will happen when this code runs? Explain using the scope chain.
```js
var globalVar = "I am global";
function outer() {
    var outerVar = "I am outer";
    function inner() {
        console.log(globalVar);
        console.log(outerVar);
        console.log(innerVar); // this line
    }
    inner();
}
outer();
```

### Q43.
Identify which variables are accessible inside `deep()` and which are not:
```js
var a = 1;
function level1() {
    var b = 2;
    function level2() {
        var c = 3;
        function deep() {
            console.log(a, b, c);
        }
        deep();
    }
    level2();
}
level1();
```

### Q44.
Predict the output:
```js
var x = "global";
function first() {
    var x = "first";
    function second() {
        console.log(x);
    }
    second();
}
first();
console.log(x);
```
Explain why the value of `x` changes depending on the location of `console.log`.

### Q45.
Write a nested function structure (at least 3 levels) that prints:
- A variable from the innermost function
- A variable from the middle function
- A variable from the outermost function / global scope  
Demonstrate the scope chain clearly.

---

## Section 10: Variable Shadowing (5 Questions)

### Q46.
Predict the output:
```js
var score = 50;
function test() {
    var score = 90;
    console.log(score);
}
test();
console.log(score);
```
Explain what “shadowing” means in this example.

### Q47.
What will be printed?
```js
var name = "Global Name";
function show() {
    var name = "Local Name";
    console.log(name);
}
show();
console.log(name);
```
Does the local variable permanently change the global one? Why or why not?

### Q48.
Find the output and explain:
```js
var value = 10;
function update() {
    value = 20;          // no var
    console.log(value);
}
update();
console.log(value);
```
Compare this with the previous questions (where `var` was used inside the function).

### Q49.
Predict the complete output:
```js
var color = "Blue";
function changeColor() {
    var color = "Red";
    console.log("Inside:", color);
}
changeColor();
console.log("Outside:", color);
```

### Q50.
Write a program that demonstrates variable shadowing:
- Declare a global variable `marks = 70`.
- Inside a function, declare another variable `marks = 95`.
- Print both values (inside and outside the function) so the difference is clear.

---

## Section 11: Nested Functions (5 Questions)

### Q51.
Predict the output:
```js
function outer() {
    var teacher = "Kartik Sir";
    function inner() {
        var student = "Jenil";
        console.log(student);
        console.log(teacher);
    }
    inner();
}
outer();
```
Can you access `teacher` or `student` outside `outer()`? Explain.

### Q52.
What will this code print? Explain the accessibility of each variable.
```js
function parent() {
    var a = "Parent";
    function child() {
        var b = "Child";
        function grandchild() {
            var c = "Grandchild";
            console.log(a);
            console.log(b);
            console.log(c);
        }
        grandchild();
    }
    child();
}
parent();
```

### Q53.
Find the error(s):
```js
function outer() {
    var secret = "Hidden";
    function inner() {
        console.log(secret);
    }
}
inner();
outer();
```
Why does the order and placement of the function call matter?

### Q54.
Predict the output:
```js
function createMessage() {
    var greeting = "Hello";
    function show() {
        console.log(greeting + " students");
    }
    return show;
}
var messageFunc = createMessage();
messageFunc();
```
Explain how the inner function still has access to `greeting`.

### Q55.
Write a function named `studentInfo()` that:
- Declares a local variable `name`
- Declares a local variable `course`
- Contains an inner function `display()` that prints both variables
- Calls the inner function from the outer function  
(This is the mini-assignment style question from the notes.)

---

## Section 12: Common Errors with `var` (5 Questions)

### Q56.
What is the problem in this code?
```js
function test() {
    x = 100; // missing var
}
test();
console.log(x);
```
Explain the unintended side effect.

### Q57.
Predict the output and explain the misconception:
```js
if (true) {
    var x = 20;
}
console.log(x);
```
Why do beginners often expect an error here?

### Q58.
What happens here?
```js
console.log(a);
var a = 10;
```
Explain why there is no `ReferenceError` and what value is printed.

### Q59.
Find the issue:
```js
var x = 10;
var x = 20;
console.log(x);
```
Is this allowed with `var`? Why can it become confusing?

### Q60.
Rewrite the following code to avoid the common error of accidentally creating a global variable, and also make the variable properly scoped:
```js
function calculate() {
    total = 0;
    for (var i = 1; i <= 5; i++) {
        total = total + i;
    }
    console.log(total);
}
calculate();
console.log(total); // currently works, but should not
```

---

## Submission Instructions

1. Write your answers in a notebook or a JavaScript file.
2. For output-based questions, write the **complete output**.
3. For error-based questions, clearly identify the error and explain its cause.
4. For coding questions, write the **complete working program**.
5. For explanation questions, write a short answer in your own words.
6. Try predicting the output **before** running the code.

---

**Important:** This assignment covers `"var"` and function declaration hoisting. Questions involving `"let"` and `"const"` are included only where needed to compare block scope with `"var"`.

**Tip1:** Try predicting the output before running your code. This will help you understand JavaScript scope and hoisting more effectively.

**Tip2:** Focus on understanding *why* the scope chain works the way it does and how shadowing + hoisting interact. These concepts are the foundation for closures later.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/06.array_and_objects/01. Assignment_on_arrays.md`

# Assignment : Arrays in JavaScript
---
## # 1. What Is an Array?
1. What is the definition of an array in JavaScript?
2. What is the technical term for the position of a value inside an array?
3. At which number does the index of an array always start?
4. Given the array `var numbers = [10, 20, 30, 40];`, what value is stored at index `2`?
5. For the same array `var numbers = [10, 20, 30, 40];`, what is the index of the number `40`?

---

## # 2. Creating Arrays
1. What are the two ways mentioned in the notes to create an array in JavaScript?
2. Which method of creating an array is recommended by the notes?
3. Write the syntax to create an array named `students` containing the names `"Jenil"`, `"Mahir"`, `"Priyesha"`, and `"Yashvi"` using the recommended method.
4. Write the syntax to create an array named `marks` containing `85`, `90`, and `78` using the `Array` constructor.
5. What keyword is used when instantiating an array using the constructor approach?

---

## # 3. Accessing Values in an Array
1. What do you use to access a specific value stored in an array?
2. Given `var students = ["Jenil", "Mahir", "Priyesha"];`, what does `console.log(students[0]);` output?
3. For the same array, what does `console.log(students[2]);` output?
4. What value does JavaScript return if you attempt to access an index that does not exist (such as `students[10]`)?
5. Write a line of code to log the first element of an array named `colors`.

---

## # 4. Updating Values
1. How do you update a specific value inside an existing JavaScript array?
2. Given `var marks = [80, 75, 90];`, what code would you write to change the second element (`75`) to `95`?
3. After executing the update from the previous question, what will `console.log(marks);` output?
4. True or False: You need to use a special built-in method like `update()` to change an array element's value.
5. Can you update a value at an index that is currently outside the bounds of the array? What happens if you assign a value to a much higher index?

---

## # 5. Array Length
1. What is the name of the built-in property available on every JavaScript array that tells you how many items it contains?
2. Given `var arr = [1, 2, 3, 4];`, what does `console.log(arr.length);` output?
3. If an array is empty (contains no elements), what is its `length` property equal to?
4. Why is the `length` property particularly useful when working with arrays?
5. Is `length` a function call (requiring parentheses `()`) or a property?

---

## # 6. Looping Through Arrays
1. What are the two types of loops demonstrated in the notes for iterating through an array?
2. In a standard `for` loop, what condition is typically used to ensure the loop stops before going out of bounds? (`i < ...`)
3. In the `while` loop example, where is the increment step (`i++`) placed relative to the array access statement?
4. Write a `for` loop structure that prints every element of an array named `students`.
5. What happens if your loop condition incorrectly uses `<=` instead of `<` alongside `students.length` when accessing elements?
6. Write a `for...of` loop that prints every element of an array named `subject`.
7. What is the main advantage of using a `for...of` loop over a traditional `for` loop when you only need the values (and not the indices)?
8. Given `const colors = ["Red", "Blue", "Green"];`, what will the following code output?
   ```javascript
   for (const color of colors) {
       console.log(color, indexOf(color);
   }

---
## # 7. Adding Elements to Arrays
1. Which method is used to add an element at the **end** of an array?
2. Which method is used to add an element at the **beginning** of an array?
3. Given `let nums = [1, 2, 3];`, write the code to add `4` at the end using the appropriate method. What will `console.log(nums);` show after that?
4. Continuing from the previous question, write the code to add `0` at the beginning. What will the final array look like?
5. True or False: `push()` and `unshift()` both modify the original array (they are mutating methods).
---
## # 8. Removing Elements
1. Which method removes the **last** element of an array?
2. Which method removes the **first** element of an array?
3. Given `let nums = [100, 200, 300, 400, 500];`, what does `nums.pop();` do, and what will the array contain after calling it?
4. After the previous operation, what does `nums.shift();` do, and what will the remaining array contain?
5. Do `pop()` and `shift()` return the removed element, or do they only modify the array?
---
## # 9. Searching in Arrays
1. What does the `indexOf()` method return when the searched value is found in the array?
2. What does `indexOf()` return when the value is **not** present in the array?
3. Given `const names = ["Jenil", "Mahir", "Arjun"];`, what does `console.log(names.indexOf("Mahir"));` output?
4. For the same array, what does `console.log(names.indexOf("Krishna"));` output?
5. Write a line of code that finds the index of `"Priyesha"` in an array named `students`.
---
## # 10. Array with Different Data Types
1. Can a JavaScript array store values of different data types (e.g., number, string, boolean, null) in the same array?
2. Write the syntax to create an array named `data` that contains a number, a string, a boolean, and `null`.
3. How can you check the data type of each element in such an array?
4. Given `const data = [100, "Hello", true, null];`, what does `typeof data[0]` return?
5. What does `typeof data[2]` return for the same array?
---
---

## # 11. Array of Arrays (Matrix) – 2D Arrays  

1. Create a 4×2 matrix and print **all elements of the second column**.  
2. Given this matrix of student marks, print only the marks of the **third student**:  
   ```javascript
   const marks = [
       [85, 90, 78],
       [70, 75, 80],
       [88, 82, 95],
       [60, 65, 70]
   ];
   ```  
3. Write code to find and print the **total number of elements** present in a 3×4 matrix.  
4. Create a 3×3 matrix filled with numbers 1 to 9. Then update the **center element** (index `[1][1]`) to `0` and print the matrix.  
5. Access and print the element that is present at the **first row and last column** of any 3×3 matrix you create.

---

### ## # 12. Real-World Example
```
const marks = [
    [85, 90, 92], // Jenil
    [70, 75, 80], // Arjun
    [88, 82, 89]  // Krishna
];

for (let i = 0; i < marks.length; i++) {
    const studentMarks = marks[i];
    const total = studentMarks[0] + studentMarks[1] + studentMarks[2];
    const avg = total / 3;
    console.log("Student " + (i + 1) + " average: " + avg);
}
```

1. In the given marks example, what does `marks[i]` represent inside the loop?   
2. Why do we use `marks.length` in the outer loop instead of hard-coding the number 3?  
3. What will happen if one student has only 2 subject marks instead of 3? (Think about the calculation)

---

### ## # 13. Common Mistakes

1. What does the following code output?  
   ```javascript
   const arr = [10, 20, 30];
   console.log(arr[3]);
   ```  
3. Why is this code considered wrong?  
   ```javascript
   arr[arr.length] = 10;
   ```  
4. Correct the above code so that 40 is properly added at the end of the array on the place of 30:  
   ```javascript
   let arr = [10, 20, 30];
   arr[arr.length] = 40;
   ```  
5. What is a “sparse array”? Give one example of how it can be created accidentally.  
6. True or False: Accessing an invalid index throws an error in JavaScript.  
7. What is the difference between an array and an object in JavaScript? (One key difference)

---


### # 14. Practice Exercises

1. Given the array:  
   `const numbers = [12, 7, 18, 25, 4, 9, 30];`  
   Print only the **even numbers** using a loop.

2. Given the array:  
   `const cities = ["Ahmedabad", "Surat", "Rajkot", "Vadodara", "Bhavnagar"];`  
   Print all city names in **reverse order** (last to first) using a loop.

3. Given the array:  
   `const scores = [12, 45, 7, 89, 23];`  
   Find and print the **second largest** number.

4. Given the array:  
   `const colors = ["Red", "Blue", "Green", "Yellow"];`  
   Use `push()` to add `"Purple"` at the end and `unshift()` to add `"Black"` at the beginning. Then print the final array.

5. Given the matrix:  
   ```javascript
   const matrix = [
       [10, 20, 30],
       [40, 50, 60]
   ];
   ```  
   Calculate and print the **sum of all elements**.

6. Given the array:  
   `const marks = [45, 67, 89, 32, 76, 91, 54];`  
   Count how many numbers are **greater than 50** and print the count.

7. Given the matrix:  
   ```javascript
   const matrix = [
       [1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]
   ];
   ```  
   Print only the **main diagonal elements** (1, 5, 9).

---

### # 15. Multiple Choice Questions

**Q1.** What will be the output of the following code?  
```javascript
const arr = [5, 10, 15, 20];
console.log(arr[arr.length - 1]);
```  
a) 5  
b) 10  
c) 15  
d) 20  

**Q2.** Which of the following correctly adds an element at the **beginning** of an array?  
```javascript
const arr = [10, 20, 30];
```  
a) `arr.push(5)`  
b) `arr.pop(5)`  
c) `arr.unshift(5)`  
d) `arr.shift(5)`  

**Q3.** What does the following code print?  
```javascript
const fruits = ["Apple", "Banana", "Mango"];
console.log(fruits.indexOf("Orange"));
```  
a) 0  
b) 2  
c) -1  
d) undefined  

**Q4.** Which statement about JavaScript arrays is **true**?  
a) Arrays can only store numbers  
b) Arrays are always sorted  
c) Arrays can store mixed data types  
d) Array indexes start from 1  

**Q5.** What is the output of this code?  
```javascript
let nums = [1, 2, 3];
nums.pop();
nums.push(4);
console.log(nums);
```  
a) [1, 2, 3, 4]  
b) [1, 2, 4]  
c) [2, 3, 4]  
d) [1, 2, 3]  

**Q6.** In the following 2D array, what does `matrix[2][1]` return?  
```javascript
const matrix = [
    [10, 20],
    [30, 40],
    [50, 60]
];
```  
a) 30  
b) 40  
c) 50  
d) 60  

**Q7.** What will be printed?  
```javascript
const data = [10, "Hello", false];
console.log(typeof data[1]);
```  
a) number  
b) string  
c) boolean  
d) object  

---


### #16-A Mini Assignment 1: Shopping Cart Calculator

**Given Input:**
```javascript
const cart = [
    ["Laptop", 45000, 1],
    ["Mouse", 800, 2],
    ["Keyboard", 1500, 1],
    ["Headphones", 2500, 1]
];
```
*(Format: [Product Name, Price, Quantity])*

**Tasks:**
1. Loop through the cart.
2. For each item, calculate the total price (`Price × Quantity`).
3. Print in this format:
   ```
   Product: Laptop
   Price: 45000
   Quantity: 1
   Item Total: 45000
   ```
4. At the end, print the **Grand Total** of the entire cart.
5. **Bonus:** Apply 10% discount if Grand Total > 50000 and show the final payable amount.

---

### #16-B Mini Assignment 2: Classroom Attendance Tracker

**Given Input:**
```javascript
const attendance = [
    ["Jenil", ["P", "P", "A", "P", "P"]],
    ["Mahir", ["P", "A", "P", "P", "A"]],
    ["Yashvi", ["P", "P", "P", "P", "P"]],
    ["Arjun", ["A", "A", "P", "P", "A"]]
];
```
*(P = Present, A = Absent)*

**Tasks:**
1. Loop through each student.
2. Count total Presents and Absents.
3. Calculate attendance percentage.
4. Print in this format:
   ```
   Name: Jenil
   Present: 4
   Absent: 1
   Attendance: 80%
   Status: Good
   ```
5. Status rule:
   - ≥ 75% → `Good`
   - < 75% → `Low Attendance`
6. **Bonus:** Print the name of the student with highest attendance.

---

### #16-C Mini Assignment 3: Movie Rating Analyzer

**Given Input:**
```javascript
const movies = [
    ["Inception", [9, 8, 9, 10, 8]],
    ["Avatar", [7, 8, 7, 6, 8]],
    ["Interstellar", [10, 9, 9, 10, 9]],
    ["Joker", [8, 7, 8, 9, 8]]
];
```

**Tasks:**
1. For each movie, calculate the average rating.
2. Print in this format:
   ```
   Movie: Inception
   Ratings: 9 8 9 10 8
   Average Rating: 8.8
   Verdict: Excellent
   ```
3. Verdict rules:
   - Average ≥ 9 → `Excellent`
   - Average ≥ 7 and < 9 → `Good`
   - Average < 7 → `Average`
4. **Bonus:** Find and print the movie with the highest average rating.

---

### #16-D Mini Assignment 4: Temperature of the Week

**Given Input:**
```javascript
const temperatures = [
    ["Monday", 32],
    ["Tuesday", 35],
    ["Wednesday", 30],
    ["Thursday", 28],
    ["Friday", 33],
    ["Saturday", 36],
    ["Sunday", 31]
];
```

**Tasks:**
1. Print the temperature of each day.
2. Find and print:
   - Highest temperature + day
   - Lowest temperature + day
   - Average temperature of the week
3. Print a warning if any day has temperature ≥ 35:  
   `Heat Alert on <Day>`

---

### #17 JavaScript Matrix (2D Array) Additional Practice Questions**

**Instructions:** Write a JavaScript program to perform the following operations on the given 2D arrays. Print the required elements in a single line, separated by spaces.

### **Q1. Print the First Row**

Given a 3 × 4 matrix, write a JavaScript program to print all elements of the **1st row** in a single line with spaces.

```
var matrix = [
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 11, 22, 33]
];
```

**Expected Output:**

```
10 20 30 40
```

### **Q2. Print the Second Column**

Given a 4 × 3 matrix, write a JavaScript program to print all elements of the **2nd column** in a single line with spaces.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90],
    [11, 22, 33]
];
```

**Expected Output:**

```
20 50 80 22
```

### **Q3. Print the Primary Diagonal**

Given a 4 × 4 matrix, write a JavaScript program to print all elements of the **primary diagonal** (top-left to bottom-right).

```
var matrix = [
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 11, 22, 33],
    [44, 55, 66, 77]
];
```

**Expected Output:**

```
10 60 22 77
```

### **Q4. Print the Secondary Diagonal**

Given a 4 × 4 matrix, write a JavaScript program to print all elements of the **secondary diagonal** (top-right to bottom-left).

```
var matrix = [
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 11, 22, 33],
    [44, 55, 66, 77]
];
```

**Expected Output:**

```
40 70 11 44
```

### **Q5. Print the Last Row**

Given a 3 × 4 matrix, write a JavaScript program to print all elements of the **last row** in a single line with spaces.

```
var matrix = [
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 11, 22, 33]
];
```

**Expected Output:**

```
90 11 22 33
```

### **Q6. Print the First Column**

Given a 4 × 3 matrix, write a JavaScript program to print all elements of the **first column** in a single line with spaces.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90],
    [11, 22, 33]
];
```

**Expected Output:**

```
10 40 70 11
```

### **Q7. Print the Boundary Elements**

Given a 3 × 3 matrix, write a JavaScript program to print all the **boundary elements** in clockwise order, starting from the top-left corner.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
];
```

**Expected Output:**

```
10 20 30 60 90 80 70 40
```

### **Q8. Print Elements Row by Row in Reverse Order**

Given a 3 × 3 matrix, write a JavaScript program to print all elements of each row from **right to left**, starting from the first row.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
];
```

**Expected Output:**

```
30 20 10 60 50 40 90 80 70
```

### **Q9. Print Elements Column by Column**

Given a 3 × 3 matrix, write a JavaScript program to print all elements **column by column**, starting from the first column and moving towards the last column.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
];
```

**Expected Output:**

```
10 40 70 20 50 80 30 60 90
```

### **Q10. Print the Matrix in Spiral Order**

Given a 3 × 3 matrix, write a JavaScript program to print all elements in **clockwise spiral order**, starting from the top-left corner.

```
var matrix = [
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
];
```

**Expected Output:**

```
10 20 30 60 90 80 70 40 50
```


---
# Session Solutions =>

```

// const codingGitaStudents = [
//     ["Jenil", [85, 90, 92]],
//     ["Mahir", [78, 80, 75]],
//     ["Yashvi", [88, 92, 89]]
// ];

// for(let i=0; i<= codingGitaStudents.length-1; i++){
//     let studentName = codingGitaStudents[i][0];
//     let studentMarks = codingGitaStudents[i][1];
//     let total=0
//     for(let j=0; j<=studentMarks.length-1 ; j++){
//         // console.log(studentMarks[j])
//         total += studentMarks[j];
//     }
//     // console.log(studentName, total)
//     let avg = total/studentMarks.length;
//     console.log("Name:", studentName );
//     console.log("Marks: ", studentMarks[0], studentMarks[1], studentMarks[2]);
//     console.log("Total: ", total );
//     console.log("Avearge :", avg );
//     // console.log(studentName, studentMarks)
// }


// // Loop through each student
// // Calculate total and average
// // Print:
// //     Name: ______
// //     Marks: __ __ __
// //     Total: __
// //     Average: __


const attendance = [
    ["Jenil", ["P", "P", "A", "P", "P"]],
    ["Mahir", ["P", "A", "P", "P", "A"]],
    ["Yashvi", ["P", "P", "P", "P", "P"]],
    ["Arjun", ["A", "A", "P", "P", "A"]]
];
let highestAttendence = 0;
let topAttendence = ""
for(let i=0; i<=attendance.length-1; i++){
    let stName = attendance[i][0];
    let stAttendence = attendance[i][1];
    let c1=0
    let c2=0;
    for(let j=0; j<=stAttendence.length-1; j++){
        stAttendence[j]=="P" ? c1++ : c2++;
    }
    let attPercentage = (c1/(c1+c2)) * 100;
    if(attPercentage>highestAttendence){
        highestAttendence = attPercentage
        topAttendence = stName;
    }
    let status = attPercentage>=75 ? "Good" : "Low attendence";
    console.log("Name", stName);
    console.log("Present", c1);
    console.log("Absent", c2);
    console.log("Attendance", attPercentage);
    console.log("Status", status);
    console.log("----------------")
}

console.log("Highest Attendence =>", topAttendence)
// Tasks:

// Loop through each student.
// Count total Presents and Absents.
// Calculate attendance percentage.



// Print in this format:
// Name: Jenil
// Present: 4
// Absent: 1
// Attendance: 80%
// Status: Good
// Status rule:
// ≥ 75% → Good
// < 75% → Low Attendance
// Bonus: Print the name of the student with highest attendance.

```





---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/06.array_and_objects/02. Assignment_on_array_methods.md`

# Assignment: Array Methods in JavaScript
---
**1. push()**  
1. Create an array of 3 colors. Use `push()` to add two more colors and print the final array.  
2. Start with an empty array. Use `push()` three times to add the numbers 5, 10 and 15. Print the array.  
3. Create an array `["Pen", "Book"]`. Add `"Eraser"` and `"Scale"` using a single `push()` call and print the result.  
4. Where does `push()` add the new element(s) in the array?  
5. Does `push()` change the original array? Explain in one sentence.

**2. pop()**  
1. Create an array of 5 numbers. Use `pop()` twice and print the modified array and the two removed values.  
2. Create an array `["Red", "Blue", "Green"]`. Remove the last element using `pop()` and print both the array and the removed element.  
3. Start with `[100, 200, 300, 400]`. Call `pop()` once and store the returned value in a variable. Print the variable and the array.  
4. What does `pop()` return?  
5. What happens if you call `pop()` on an empty array?

**3. unshift()**  
1. Start with `["CSS", "JavaScript"]`. Use `unshift()` to add `"HTML"` at the beginning and print the array.  
2. Create an array `[20, 30]`. Add 5 and 10 at the beginning using `unshift()` and print the result.  
3. Create an empty array. Use `unshift()` to add three city names one by one and print the final array.  
4. Where does `unshift()` add the new element(s)?  
5. Can `unshift()` add more than one element at the same time? Give a short explanation.

**4. shift()**  
1. Create an array of 4 city names. Remove the first city using `shift()` and print the remaining array and the removed city.  
2. Create `[10, 20, 30, 40]`. Call `shift()` twice and print the final array and both removed values.  
3. Start with `["Apple", "Banana", "Mango"]`. Remove the first element and store it in a variable. Print the variable and the array.  
4. How is `shift()` different from `pop()`?  
5. What does `shift()` return?

**5. indexOf()**  
1. Create an array of 6 fruits. Find the index of a fruit that exists and one that does not exist using `indexOf()`.  
2. Create an array `["A", "B", "C", "B", "D"]`. Print the index of `"B"` using `indexOf()`.  
3. Create an array of 4 student names. Check the index of your name (or any name) and print the result.  
4. What does `indexOf()` return if the element is not found?  
5. What will `indexOf()` return if the element appears more than once in the array?

**6. lastIndexOf()**  
1. Create an array where one element is repeated 3 times. Use `lastIndexOf()` to find the last occurrence of that element.  
2. Create `["X", "Y", "Z", "Y", "X"]`. Print the last index of `"Y"` and `"X"`.  
3. Create an array of 5 numbers with one number repeated. Find its last index using `lastIndexOf()`.  
4. How is `lastIndexOf()` different from `indexOf()`?  
5. When would you prefer `lastIndexOf()` over `indexOf()`?

**7. includes()**  
1. Create an array of your friends’ names. Check whether a particular name is present using `includes()` and print a suitable message.  
2. Create an array of numbers `[11, 22, 33, 44]`. Check if 33 and 55 are present using `includes()`.  
3. Create an array of 4 subjects. Use `includes()` to check for one subject that exists and one that does not.  
4. What does `includes()` return?  
5. Does `includes()` work the same way for both numbers and strings?

**8. reverse()**  
1. Create an array of 5 numbers and reverse it. Print the array before and after reversing.  
2. Create `["A", "B", "C", "D"]`. Reverse the array and print the result.  
3. Create an array of 4 city names, reverse it, and print the final array.  
4. Does `reverse()` create a new array or modify the original one?  
5. What is the meaning of “in-place” when we say `reverse()` works in-place?

**9. sort() – Basic Version**  
1. Sort an array of 5 student names alphabetically and print the result.  
2. Create an array `["Dog", "Cat", "Elephant", "Ant"]` and sort it. Print the sorted array.  
3. Create the array `[40, 100, 5, 25]` and sort it. Print the result.  
4. Why does `sort()` give an incorrect order for the numbers `[40, 100, 5, 25]`?  
5. Does `sort()` change the original array?

**10. join()**  
1. Convert an array of 4 programming languages into a string separated by `" | "`.  
2. Create `["HTML", "CSS", "JavaScript"]`. Join them with `" - "` and print the string.  
3. Create an array of 3 of your favorite subjects and join them using `" / "`.  
4. What happens if you do not pass any separator to `join()`?  
5. What does `join()` return – an array or a string?

**11. concat()**  
1. Create two arrays of numbers and combine them using `concat()`. Print the new array and both original arrays.  
2. Create `arr1 = [1, 2]` and `arr2 = [3, 4]`. Use `concat()` and print the result.  
3. Create three small arrays and combine all of them using a single `concat()` call.  
4. Does `concat()` change the original arrays?  
5. Can you combine more than two arrays using one `concat()` call?

**12. slice()**  
1. From the array `[5, 10, 15, 20, 25, 30]`, extract elements from index 2 to 5 using `slice()`.  
2. Create `[10, 20, 30, 40, 50]`. Use `slice(1, 4)` and print both the new array and the original array.  
3. Create an array of 6 numbers. Extract the first 3 elements using `slice()` and print them.  
4. Does `slice()` modify the original array?  
5. What happens if you omit the second argument in `slice()`?

**13. splice()**  
1. Start with `["Jenil", "Mahir", "Arjun"]`. Use `splice()` to insert `"Krishna"` between Jenil and Mahir.  
2. Create `[10, 20, 30, 40, 50]`. Remove two elements starting from index 1 and insert a new number at that position. Print the final array.  
3. Create `[100, 200, 300]`. Use `splice()` to replace 200 with 250 and print the array.  
4. What is the main difference between `slice()` and `splice()`?  
5. Does `splice()` change the original array?

**14. toString()**  
1. Convert an array of your 4 favorite movies into a string using `toString()` and print it.  
2. Create `[1, 2, 3, 4]` and convert it to a string using `toString()`. Print the result.  
3. Create an array of 3 subject names and convert it using `toString()`.  
4. How is `toString()` different from `join()`?  
5. What separator does `toString()` use by default?

**15. fill()**  
1. Create an array of 6 numbers and fill the entire array with the value `10`.  
2. Create `[1, 2, 3, 4, 5]` and fill it with `0`. Print the result.  
3. Create an array of 4 elements and fill it with the string `"Hello"`.  
4. Does `fill()` change the original array?  
5. Can `fill()` change only a part of the array?



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/06.array_and_objects/03. Assignement_on_objects.md`

# Assignment – Objects in JavaScript
---
### Section 1: What Is an Object?
1. Create an object named `book` with three properties: `title`, `author`, and `pages`.
2. Create an object that stores a string, a number, and a boolean value.
3. Create an object named `person` that contains a string, a number, a boolean, an array, and a nested object.
4. Create an object that includes all six types of values: string, number, boolean, array, nested object, and a method.
5. Write an object named `student` that has a method returning a greeting message using the student’s name.

---

### Section 2: Why Do We Need Objects?
1. Convert these three variables into one object: `name = "Rahul"`, `age = 20`, `city = "Delhi"`.
2. Create one object to store details of a product (name, price, and availability).
3. Explain in one or two lines why using an object is better than using many separate variables.
4. Create objects for a student and a book. Show how related data is grouped together.
5. Given five separate variables about a car, convert them into a single well-structured object.

---

### Section 3: Creating Objects
1. Create a student object using object literal syntax.
2. Create an empty object using `new Object()` and add three properties to it.
3. Create a constructor function named `Car` that accepts `brand` and `model`, then create two car objects using it.
4. Create the same employee data once using object literal and once using a constructor function.
5. Create three student objects using a constructor function and store them in an array.

---

### Section 4: Accessing Object Properties
1. Access and print the `name` and `age` of a student object using dot notation.
2. Access a property that has a space in its key using bracket notation.
3. Store a property name in a variable and access its value using that variable.
4. Create an object with five properties and print all values using both dot and bracket notation.
5. Write code that correctly accesses a property when the key is stored in a variable (show both correct and incorrect ways).

---

### Section 5: Adding New Properties
1. Create an object with two properties and then add a third property to it.
2. Add a property whose key contains a space to an existing object.
3. Start with an empty object and add four properties one by one.
4. Create a student object and add both a normal property and a property with a space in the key.
5. Add multiple properties to an object using both dot notation and bracket notation in the same program.

---

### Section 6: Updating Property Values
1. Update the `age` of a student object and print the object.
2. Update one property using dot notation and another using bracket notation.
3. Create an object, print it, update two properties, and print it again to show the changes.
4. Change the value of a property that was originally a number into a string and observe the result.
5. Write a small program that updates properties of an object based on user-defined new values.

---

### Section 7: Deleting Properties
1. Delete one property from a student object and print the object.
2. Try deleting a property that does not exist and observe the result.
3. Create an object with four properties, delete two of them, and print the final object.
4. Write code that deletes a property only if it exists in the object.
5. Create an object, delete a property, and then try to access the deleted property. Explain what happens.

---

### Section 8: Objects Can Store Anything
1. Create an object that contains an array as one of its properties.
2. Create an object that contains another object inside it.
3. Create a product object that has an array of colors and a nested manufacturer object.
4. Add a method to an object that returns information using other properties of the same object.
5. Create one object that contains a string, number, array, nested object, and a method. Call the method and print selected values.

---

### Section 9: Methods & the `this` Keyword
1. Create an object with a method that prints a simple message.
2. Create an object with a method that uses `this` to access the object’s name.
3. Create a student object with a method `getDetails` that returns name and marks using `this`.
4. Write a method that checks whether a student has passed (marks >= 40) using `this`.
5. Create an object with two methods: one returns the full name and the other checks adult status using `this`.

---

### Section 10: Looping Through an Object
1. Use a `for...in` loop to print all keys of an object.
2. Use a `for...in` loop to print all values of an object.
3. Write a `for...in` loop that prints both key and value in the format `key: value`.
4. Count the total number of properties in an object using a `for...in` loop.
5. Write a loop that prints only those properties whose values are numbers.

---

### Section 11: Nested Objects
1. Create a student object that contains an `address` object with `city` and `pincode`.
2. Access and print the city from a nested address object.
3. Create a company object with a nested address and an array of employees.
4. Use a `for...in` loop to print all properties of a nested object.
5. Create a deeply nested object (object inside object inside object) and access the innermost value.

---

### Section 12: Array of Objects
1. Create an array of three student objects and print the name of the first student.
2. Loop through an array of student objects and print name and marks of each.
3. Create an array of product objects and print the names of all products.
4. From an array of student objects, find and print the student with the highest marks.
5. Create an array of five student objects and calculate the average marks of all students.

---

### Section 13: Objects vs Arrays
1. Write one example where an object is the correct choice.
2. Write one example where an array is the correct choice.
3. Create one object representing a single book and one array containing three books.
4. Explain the main difference between an object and an array in one or two lines with examples.
5. Given a real-world situation (list of employees vs details of one employee), decide whether to use an object or an array and justify.

---

### Section 14: Checking Properties & Getting Keys / Values
1. Check whether a property named `"age"` exists in an object using the `in` operator.
2. Use `Object.keys()` to print all keys of an object.
3. Use `Object.values()` and `Object.entries()` on the same object and print both results.
4. Write code that prints the value of a property only if it exists, otherwise prints “Not found”.
5. Create an object and write a program that prints the number of properties it has using `Object.keys()`.

---

### Section 15: Complete Example
1. Create a student object with a `scores` array and a method that returns the total of all scores.
2. Modify the `getAverage` method so that it works for any number of scores.
3. Create an object with a method that returns both total and average of marks.
4. Write a method that returns the highest score from the scores array using `this`.
5. Create a student object with name, scores array, and two methods: one for average and one for grade (A/B/C based on average).

---

### Section 16: Common Mistakes
1. Show the wrong and correct way of accessing a property when the key is stored in a variable.
2. Create an object that has a property with a space in its key and access it correctly.
3. Explain why we should not depend on the order of properties in an object. Give a short example.
4. Write code that incorrectly uses `this` and then correct it.
5. Identify and fix three common mistakes in a given incorrect object-related code snippet (you can create the incorrect code yourself).



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/06.array_and_objects/04. Assignment_on_object_reference_type.md`

# Assignment – Objects as Reference Types in JavaScript

---

### Section 1: Primitive Types vs Reference Types

1. Create a number variable and assign it to a second variable. Change the value of the second variable and print both. Write one sentence explaining why the first variable did not change.

2. Take a string variable, assign it to another variable, then completely replace the value of the second variable with a different string. Print both variables and state whether they still share the same value or not.

3. Create a boolean variable set to `true`. Assign it to a second variable and then set the second variable to `false`. Print both variables and explain in one line what this tells you about how primitive values are stored.

4. Write a short program that shows a primitive value being copied and then modified independently. After the code, write two lines describing the difference between storing a value and storing a reference.

---

### Section 2: Objects Are Stored by Reference

1. Create an object that stores a student’s name and age. Assign the object to a second variable. Print both variables. Then write one sentence explaining what each variable actually holds in memory.

2. Create an object with three properties. Assign it to two more variables so that three variables point to the same object. Change one property using the third variable and print the object using the first variable. Explain why the change is visible.

3. Draw (or clearly describe in text) the memory situation after this code runs:  
```javascript
var student = { name: "Vikram", age: 19 };
var temp = student;
```  
Show what lives in the variable and what lives in the actual memory location.

4. Create an object and three different variables that all refer to it. Change different properties through different variables and print the final state of the object from any one of the variables.

---

### Section 3: Copying Objects Does NOT Create a New Object

1. Create an object with name and marks. Assign it to a second variable using `=`. Change the marks through the second variable and print both objects. Write one clear sentence stating whether a new object was created or not.

2. Write code that starts with one object and creates a second variable by simple assignment. Modify a property through the new variable. Then answer: How many objects exist in memory after the assignment?

3. Create two variables that point to the same object through assignment. Re-assign a completely new object to the second variable. Print both variables and explain what happened to the original object.

4. Write a short comparison: show the result of assigning a number versus assigning an object. After both cases, state in one line what the assignment operator actually copies in each case.

---

### Section 4: Changes Through Any Reference Affect the Same Object

1. Create an object and two references to it. Change the name property through the first reference and the marks property through the second reference. Print the object once and confirm both changes are present.

2. Start with this code and complete it so that both variables end up showing the updated values:  
```javascript
var s1 = { name: "Arvind", marks: 78 };
var s2 = s1;
```  
Then change two different properties using the two different variables and print the final object.

3. Create three variables that all refer to the same student object. Update the name using the first variable, the course using the second variable, and the marks using the third variable. Print the object from any variable to show the combined result.

4. Create an object, make a second reference, and then change a property through the second reference. Immediately after that, re-assign a brand new object to the second reference. Print both variables and explain which changes affected the original object.

---

### Section 5: Real Life Example (CodingGita)

1. Create a student profile object with name, course, and marks. Create a second variable that holds a reference to the same profile (as if it is used for display). Update the marks through the display variable and print both the original profile and the display variable.

2. Simulate a CodingGita system where the same student profile is accessed from two places. Change the course name from one place and the marks from the other place. Print the final profile to show that both places see the latest data.

3. Create a profile object. Make two additional references to it. Change the name through the first reference and the marks through the second reference. Print the original profile and confirm both updates are visible.

4. Write a short scenario: a student’s marks are updated from a “result display” screen that holds only a reference to the main profile. Show with code that the main profile also reflects the new marks, and explain why this happens in one sentence.

---

### Section 6: Arrays Behave the Same Way

1. Create an array of three numbers. Assign it to a second variable. Add a new number using the second variable and print both arrays. Write one sentence stating what this proves about arrays.

2. Create an array and a second reference to it. Change the value at index 0 through the second reference. Print the original array and explain why the change appears there.

3. Start with an array. Create a second variable by assignment. Use `push` on one variable and `pop` on the other. Print the final array from both variables and state how many arrays actually exist in memory.

4. Create two variables that point to the same array. Modify the array using both variables in different ways (index change and adding an element). Print the array once at the end and confirm all changes are present.

---

### Section 7: How to Truly Copy an Object

1. Create a student object with name and marks. Manually create a second independent object by copying each property one by one. Change the marks in the second object and print both objects to prove they are separate.

2. Write code that creates an object and then builds a true independent copy without using the assignment operator. After creating the copy, change two properties in the copy and show that the original object stays the same.

3. Create an object. First make a reference copy using `=` and show that changing it affects the original. Then create a manual independent copy of the same original object and show that changing the manual copy leaves the original untouched.

4. Write a small function that receives an object and returns a new object with the same property values (manual copy). Call the function, change a property in the returned object, and prove the original object was not modified.

---

### Section 9: Common Mistakes

1. Write code that makes the common mistake of assuming `var a = b` creates a new independent object. Then correct the same code by creating a true independent copy and show the difference in behavior.

2. Create an array and assign it to a second variable. Modify the array through the second variable (this is the common mistake). Then create a correct independent copy of the original array by manually pushing each element into a new array and prove the two arrays are now separate.

3. Create two different objects that happen to have the same property values. Compare them using `===` and print the result. Explain in one sentence why the comparison returns `false`.

4. Write a function that receives an object and changes one of its properties. Call the function with a student object and then print the original object outside the function. Explain why the original object shows the change even though it was not returned from the function.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/06.array_and_objects/05. Assignment_On_Object,_References_&_Data_Handling_in_JS.md`

# Assignment: Objects, References & Data Handling in JavaScript
---

### Section 1: Reference Datatype & Value Datatype

**Practical Questions**

1. Create a number variable `score` with value 85. Assign it to another variable `newScore`. Change `newScore` to 95. Print both variables and observe the result.

2. Create an object `student` with properties `name: "Chetan"` and `age: 21`. Assign it to another variable `temp`. Change the name using `temp`. Print both variables.

3. Create an array `marks = [70, 80, 90]`. Assign it to another variable `copyMarks`. Add 95 to `copyMarks` using `push()`. Print both arrays.

4. Create a string variable `city = "Pune"`. Assign it to another variable `newCity`. Change `newCity` to `"Mumbai"`. Print both variables.

**Code-Based Questions**

5. Predict the output of the following code and explain the reason:
```javascript
var a = 40;
var b = a;
b = 60;
console.log(a);
console.log(b);
```

6. Predict the output of the following code:
```javascript
var obj1 = { name: "Priya" };
var obj2 = obj1;
obj2.name = "Sneha";
console.log(obj1.name);
```

**Theory Question**

7. What is the main difference between Value Datatype and Reference Datatype in JavaScript? Explain with one example of each.

---

### Section 2: Call by Value & Call by Reference (Call by Sharing)

**Practical Questions**

1. Write a function `updateNumber` that takes a number and sets it to 100 inside the function. Call the function with a variable and print the variable after calling.

2. Write a function `updateStudent` that takes a student object and changes its `marks` to 95. Call the function and print the original object.

3. Create a function that receives an array and adds a new element `"JavaScript"` to it. Call the function and print the original array.

4. Write a function that receives an object and tries to reassign a completely new object to the parameter. Check whether the original variable changes or not.

**Code-Based Questions**

5. Predict the output:
```javascript
function change(x) {
    x = 200;
}
var num = 50;
change(num);
console.log(num);
```

6. Predict the output:
```javascript
function update(obj) {
    obj.city = "Delhi";
}
var person = { city: "Jaipur" };
update(person);
console.log(person.city);
```

**Theory Question**

7. Why do we say that JavaScript has only “Call by Value” even when working with objects? What is meant by Call by Sharing?

---

### Section 3: Immutability & Mutability

**Practical Questions**

1. Create an object `user` with `name: "Meera"`. Change the name to `"Ananya"` and print the object to show it is mutable.

2. Create an array `colors = ["Red", "Blue"]`. Add `"Green"` using `push()` and print the array.

3. Create an object `student` with `name` and `marks`. Use `Object.freeze()` on it. Try to change the marks and add a new property `city`. Print the object.

4. Create an array `numbers = [10, 20, 30]`. Freeze it using `Object.freeze()`. Try to push 40 and change the first element. Print the array.

**Code-Based Questions**

5. Predict the output:
```javascript
var str = "Hello";
str[0] = "h";
console.log(str);
```

6. Predict the output:
```javascript
var book = { title: "JS" };
Object.freeze(book);
book.title = "JavaScript";
book.pages = 300;
console.log(book);
```

**Theory Question**

7. What is the difference between mutable and immutable data? How can we make an object immutable in JavaScript?

---

### Section 4: Useful Object Built-in Methods

**Practical Questions**

1. Create an object `student` with three properties. Use `Object.keys()` and print all property names.

2. Create an object and use `Object.values()` to print all values.

3. Create an object and use `Object.entries()` to print all key-value pairs using a loop.

4. Create two objects. Use `Object.assign()` to copy properties from both into a new empty object and print the result.

**Code-Based Questions**

5. Predict the output:
```javascript
var car = {
    brand: "Tata",
    model: "Nexon",
    info: function() {
        console.log(this.brand + " " + this.model);
    }
};
car.info();
```

6. Predict the output:
```javascript
var user = { name: "Rohan", age: 22 };
console.log("name" in user);
console.log("city" in user);
```

**Theory Question**

7. What is the use of `this` keyword inside an object method? Explain with a small example.

---

### Section 5: Copying Objects & Arrays

**Practical Questions**

1. Create an object `s1` with `name` and `marks`. Create a copy using `Object.assign()`. Change the marks in the copy and print both objects.

2. Create an object and make a copy using the spread operator. Change the name in the copy and print both.

3. Create an array `arr1 = [10, 20, 30]`. Create a copy using `slice()`. Add 40 to the copy and print both arrays.

4. Create an array and make a copy using the spread operator. Change the first element of the copy and print both arrays.

**Code-Based Questions**

5. Predict the output:
```javascript
var obj1 = { x: 10 };
var obj2 = Object.assign({}, obj1);
obj2.x = 20;
console.log(obj1.x);
console.log(obj2.x);
```

6. Predict the output:
```javascript
var a = [1, 2, 3];
var b = [...a];
b.push(4);
console.log(a);
console.log(b);
```

**Theory Question**

7. What is the difference between copying an object using assignment (`=`) and using `Object.assign()` or spread operator?

---

### Section 6: JSON

**Practical Questions**

1. Create a JavaScript object with `name`, `age`, and `city`. Convert it into a JSON string using `JSON.stringify()` and print it.

2. Take the JSON string from the previous question and convert it back to an object using `JSON.parse()`. Print the name.

3. Create an object, convert it to JSON, and then parse it back. Change one property in the parsed object and print both.

4. Write a JSON string manually (with name and marks) and convert it into a JavaScript object. Print the marks.

**Code-Based Questions**

5. Predict the output:
```javascript
var student = { name: "Sneha", marks: 91 };
var str = JSON.stringify(student);
console.log(str);
```

6. Predict the output:
```javascript
var jsonStr = '{"name":"Ravi","age":23}';
var obj = JSON.parse(jsonStr);
console.log(obj.name);
```

**Theory Question**

7. What is the main difference between a JavaScript object and JSON? Why can’t we store functions in JSON?

---

### Section 7: Shallow Copy vs Deep Copy

**Practical Questions**

1. Create an object with a nested `address` object. Make a shallow copy using `Object.assign()`. Change the city in the copy and print the original object.

2. Create the same nested object. Make a deep copy using `JSON.parse(JSON.stringify())`. Change the city in the deep copy and print the original.

3. Create an object containing an array. Make a shallow copy and push a new element into the array through the copy. Check the original.

4. Create a nested object and make both shallow and deep copies. Modify both copies and compare the effect on the original.

**Code-Based Questions**

5. Predict the output:
```javascript
var original = { name: "Priya", address: { city: "Surat" } };
var shallow = Object.assign({}, original);
shallow.address.city = "Ahmedabad";
console.log(original.address.city);
```

6. Predict the output:
```javascript
var original = { name: "Priya", address: { city: "Surat" } };
var deep = JSON.parse(JSON.stringify(original));
deep.address.city = "Rajkot";
console.log(original.address.city);
```

**Theory Question**

7. What is the difference between Shallow Copy and Deep Copy? When should we prefer a deep copy?

---

### Section 8: Nested Objects, Arrays of Objects & Complex Structures

**Practical Questions**

1. Create a nested object for a student containing `name` and an `address` object (with `city` and `pincode`). Print the city.

2. Create an array of 3 student objects (each with `name` and `marks`). Print the name of the second student.

3. Add a new student object to the array using `push()`. Then update the marks of the first student.

4. Create a batch object that contains `batchName` and an array of student objects. Print the name of the first student.

**Code-Based Questions**

5. Predict the output:
```javascript
var student = {
    name: "Rohan",
    address: { city: "Pune", pincode: 411001 }
};
console.log(student.address.city);
student.address.city = "Mumbai";
console.log(student.address.city);
```

6. Predict the output:
```javascript
var students = [
    { name: "Meera", marks: 88 },
    { name: "Kabir", marks: 76 }
];
students.push({ name: "Ananya", marks: 92 });
console.log(students[2].name);
```

**Theory Question**

7. What is a nested object? How is an array of objects useful in real-life applications? Give one example.


### Section 8(Additional Assignment Questions): Nested Objects, Arrays of Objects & Complex Structures

---

### a. Nested Objects

**Practical Questions**

1. Create a nested object for a `book` that contains `title` and a `publisher` object (with `name` and `year`). Print the publisher name.

2. Given the following nested object, update the city to `"Hyderabad"` and add a new property `landmark` inside the address.  
```javascript
var order = {
    orderId: 101,
    customer: {
        name: "Kabir",
        address: {
            city: "Pune",
            pincode: 411001
        }
    }
};
```

3. Given this object, delete the `pincode` and print the complete object after deletion.  
```javascript
var hotel = {
    name: "Sea View",
    location: {
        city: "Goa",
        pincode: 403001,
        state: "Goa"
    }
};
```

**Code-Based Questions**

4. Predict the output:
```javascript
var movie = {
    title: "Inception",
    details: {
        director: "Nolan",
        year: 2010
    }
};
movie.details.year = 2010;
movie.details.rating = 8.8;
console.log(movie.details);
```

5. Predict the output:
```javascript
var product = {
    id: 501,
    info: {
        brand: "Sony",
        price: 45000
    }
};
delete product.info.price;
console.log(product.info.brand);
console.log(product.info.price);
```

---

### b. Arrays of Objects

**Practical Questions**

1. Create an array of 4 `book` objects. Each book should have `title` and `price`. Print the title of the third book.

2. Given the following array, add a new product and then update the price of the first product to 55000.  
```javascript
var products = [
    { name: "Laptop", price: 50000 },
    { name: "Mobile", price: 20000 },
    { name: "Tablet", price: 15000 }
];
```

3. Given this array of movies, create a new array of movies whose rating is 8 or above and sort an array in descending order.  
```javascript
var movies = [
    { title: "Interstellar", rating: 8.6 },
    { title: "Inception", rating: 8.8 },
    { title: "Tenet", rating: 7.5 },
    { title: "Dunkirk", rating: 7.8 },
    { title: "Gravity", rating: 8.7 }
];
```

4. Sort the following array of cars in ascending order of price and print the sorted array.  
```javascript
var cars = [
    { brand: "Hyundai", price: 900000 },
    { brand: "Tata", price: 750000 },
    { brand: "Honda", price: 1100000 },
    { brand: "Maruti", price: 650000 }
];
```

5. From the given array of courses, calculate the total fees of all courses and also find the average fee.  
```javascript
var courses = [
    { name: "HTML", fees: 3000 },
    { name: "CSS", fees: 2500 },
    { name: "JavaScript", fees: 5000 },
    { name: "React", fees: 7000 }
];
```

**Code-Based Questions**

6. Predict the output:
```javascript
var books = [
    { title: "Atomic Habits", price: 400 },
    { title: "Deep Work", price: 350 }
];
books.push({ title: "Ikigai", price: 300 });
books[0].price = 450;
console.log(books[2].title);
console.log(books[0].price);
```

7. Predict the output:
```javascript
var orders = [
    { id: 1, amount: 1500 },
    { id: 2, amount: 2200 },
    { id: 3, amount: 1800 }
];
var result = [];
for (var i = 0; i < orders.length; i++) {
    if (orders[i].amount > 1600) {
        result.push(orders[i]);
    }
}
console.log(result.length);
```

---

### c. Objects Inside Objects and Arrays

**Practical Questions**

1. Create a `library` object that contains `name` and an array of `books`. Each book should have `title` and `author`. Print the author of the second book.

2. Given the following data, print the city of the second customer.  
```javascript
var store = {
    name: "Tech World",
    customers: [
        { name: "Ravi", city: "Delhi" },
        { name: "Sneha", city: "Jaipur" },
        { name: "Harsh", city: "Mumbai" }
    ]
};
```

3. Given this complex structure, update the price of the second item and then print the complete items array.  
```javascript
var shop = {
    shopName: "Gadget Hub",
    items: [
        { name: "Mouse", price: 800 },
        { name: "Keyboard", price: 1500 },
        { name: "Monitor", price: 12000 }
    ]
};
```

**Code-Based Questions**

4. Predict the output:
```javascript
var college = {
    name: "Code Institute",
    batches: [
        { id: "A1", strength: 30 },
        { id: "B1", strength: 25 }
    ]
};
college.batches[1].strength = 28;
console.log(college.batches[1].id);
console.log(college.batches[1].strength);
```

5. Predict the output:
```javascript
var platform = {
    name: "LearnHub",
    courses: [
        { title: "Python", duration: 40 },
        { title: "Java", duration: 50 },
        { title: "C++", duration: 45 }
    ]
};
var total = 0;
for (var i = 0; i < platform.courses.length; i++) {
    total += platform.courses[i].duration;
}
console.log(total);
```

---

**Extra Mixed Questions (Focus on Filtering & Sorting)**

6. From the given array of products, filter the products whose price is less than 20000 and then sort the filtered products in ascending order of price.  
```javascript
var products = [
    { name: "Headphones", price: 2500 },
    { name: "Smartwatch", price: 8000 },
    { name: "Speaker", price: 3500 },
    { name: "Camera", price: 22000 },
    { name: "Powerbank", price: 1500 }
];
```

7. Given an array of movies, sort them in descending order of rating. Then create a new array that contains only the titles of movies with rating greater than or equal to 8.  
```javascript
var movies = [
    { title: "Avatar", rating: 7.8 },
    { title: "Endgame", rating: 8.4 },
    { title: "Joker", rating: 8.4 },
    { title: "Tenet", rating: 7.4 },
    { title: "Dune", rating: 8.0 }
];
```



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/07.error_handling_and_debugging/01. Assignment - Error_Handling_&_Debugging_in_JS.md`

# Assignments – Error Handling and Debugging in JavaScript
---

### Section 1: What is an Error?

1. What will be the output of the following code?  
```js
console.log("Start");
console.log(studentName);
console.log("End");
```

2. What is an error in JavaScript? Why is it important for every programmer to learn how to find and fix errors?

3. Write a program that prints “Application started”, then uses an undeclared variable `score`, and then prints “Application ended”. Run the program and write the complete output.

4. Create a program that stores your name in a variable and then tries to print it with a wrong spelling. After seeing the error, correct it and show both versions.

5. Write a program that intentionally calls a function named `displayResult()` which does not exist. Write the full error message you get and then fix the program so it runs without error.

---

### Section 2: Types of Errors

1. What will be the output of this code?  
```js
let a = 10;
let b = 20;
let average = a + b / 2;
console.log(average);
```

2. Explain the difference between Syntax Error, Runtime Error, and Logical Error with one example of each.

3. Write one program that produces a Syntax Error and one program that produces a ReferenceError. Run both and write the error messages.

4. Write a program that causes a TypeError using `null` and another program that causes a RangeError using `.toFixed()`. Show both error messages.

5. Write a loop that should print all elements of the array `[10, 20, 30, 40]` but has a logical mistake so the first element is skipped. Then correct the loop and show both the wrong and correct outputs.

---

### Section 3: Reading Error Messages

1. Read the following error message and write: error type, problem, and line number.  
```
Uncaught ReferenceError: discount is not defined
    at script.js:9
```

2. Why should we always read the full error message carefully? What three important pieces of information does it give us?

3. Write a program that causes a ReferenceError. Copy the complete error message and label the error type, description, and location.

4. Cause a TypeError by trying to read a property from `null`. Write the full error message and explain each part of it.

5. Write any program that produces an error. Copy the full error message, then rewrite the program correctly so the error no longer appears. Show both versions.

---

### Section 4: try…catch (Basic)

1. What will be the output of the following code?  
```js
try {
  console.log(studentName);
  console.log("This line will not run");
} catch (error) {
  console.log("Something went wrong");
}
console.log("Program continues");
```

2. What is the purpose of `try...catch`? What happens to the remaining code inside the `try` block when an error occurs?

3. Write a `try...catch` block that tries to print an undeclared variable `username`. In the catch block, print “Username is not defined”.

4. Write a program that sets a variable to `null` and then tries to call a method on it. Handle the error with `try...catch` and print the error message using `error.message`.

5. Write a program that uses `parseInt("Hello")`. If the result is `NaN`, handle it with `try...catch` and print “Please enter a valid number”. Also make sure the program continues after the error.

---

### Section 5: try…catch…finally

1. What will be the output of this code?  
```js
function test() {
  try {
    return "From try";
  } finally {
    console.log("Finally runs");
  }
}
console.log(test());
```

2. Why do we use the `finally` block? Explain what happens when a `return` statement is used inside `try` or when an error is re-thrown in `catch`.

3. Write a function that returns a value from the `try` block and has a `finally` block that prints “Cleanup done”. Call the function and write the complete output order.

4. Write a `try...catch...finally` where the catch block re-throws the error. Show that the `finally` block still executes and write the output order.

5. Write a program that prints “Task started”, intentionally causes an error, catches it, and always prints “Task finished” using `finally`. Make sure the finally message appears in all cases.

---

### Section 6: throw – Creating Your Own Errors

1. What will be the output of the following code?  
```js
try {
  throw "Invalid input";
} catch (error) {
  console.log("Caught:", error);
}
```

2. What is the purpose of the `throw` keyword? When should a programmer create and throw their own errors?

3. Write a program that converts the string `"ABC"` using `parseInt`. If the result is `NaN`, throw “Invalid marks” and catch it to print the message.

4. Create a function `divide(a, b)` that throws “Cannot divide by zero” when `b` is 0. Call it with values 10 and 0 inside `try...catch` and print the error.

5. Write a function `checkAge(age)` that throws a suitable message if age is less than 0 or greater than 120. Test it with the values `-5` and `150` using `try...catch` and show both error messages.

---

### Section 7: The Error Object

1. What will be the output of this code?  
```js
try {
  console.log(x);
} catch (e) {
  console.log(e.name);
  console.log(e.message);
}
```

2. What information does the Error object give us? Name its main properties and explain what each property tells us.

3. Write a `try...catch` block that causes any error. Print both `error.name` and `error.message` clearly.

4. Cause a RangeError using `.toFixed(200)`. Catch it and print the error name and the error message.

5. Write two separate `try...catch` blocks — one that causes a ReferenceError and one that causes a TypeError. Print the error name and message for both so the difference is clear.

---

### Section 8: Debugging Techniques

1. What will be shown in the console when this code runs?  
```js
console.log("Total calculated");
console.warn("Value is missing");
console.error("Calculation failed");
```

2. What is the difference between `console.log()`, `console.warn()`, and `console.error()`? When should each one be used? Also explain the use of the `debugger` statement.

3. Write a program that calculates the sum of 45, 55 and 65. Insert at least three `console.log()` statements at different points to track how the total changes.

4. Write a small program that uses `console.warn()` when a value is missing and `console.error()` when a serious problem occurs. Show meaningful messages for both.

5. Write a function and place the `debugger` statement inside it. Also write the exact steps a student should follow in Chrome DevTools to pause the code and inspect the variable values.

---

### Section 9: Common Beginner Mistakes

1. What will be the output or error of this code?  
```js
let userName = "Aarav";
console.log(username);
```

2. List the most common mistakes beginners make in JavaScript and explain why each one causes a problem.

3. Correct the following code and write the working version:  
```js
let firstName = "Aarav";
console.log(firstname);
```

4. Fix the loop so it prints every element correctly. Show both the wrong and the corrected versions:  
```js
let scores = [70, 80, 90];
for (let i = 1; i <= scores.length; i++) {
  console.log(scores[i]);
}
```

5. Write a short program that contains two common mistakes (one spelling mistake and one missing bracket). First show the broken version, then write the fully corrected version that runs without errors.

---

### Section 10: Debugging Strategy & Best Practices

1. What should be the first thing a programmer does when an error appears in the console?

2. Write the five steps of a good debugging strategy in the correct order and explain why each step is important.

3. Take the following broken code and fix it by following a clear debugging approach. Write the corrected version:  
```js
console.log(totalMarks);
```

4. Write a marks validation program. If marks are less than 0 or greater than 100, throw a clear error. Use `try...catch` and make sure the catch block shows a useful message.

5. Write a complete program that checks age. If age is invalid (less than 16 or greater than 60), throw an error, display it using `console.error()`, and always print “Process finished” using `finally`.

---



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/09.arrow_functions/01. Assignment-Arrow_Functions_in_JS.md`

# Assignment- Arrow Functions in JS  


---

### **Section 1 => What Are Arrow Functions?**

1. Guess the output of the following code:  
```js
const greet = () => {
    console.log("Hello Students!");
};
greet();
```

2. Debug the following code and correct it so that it works properly:  
```js
function welcome = () => {
    console.log("Welcome to JavaScript");
}
welcome();
```

3. What is an arrow function? How is it different in appearance from a normal function?

4. Write an arrow function named `sayHello` that prints `"Hello Students!"` when called.

5. Convert the following normal function into an arrow function:  
```js
function introduce() {
    console.log("I am learning arrow functions");
}
```

---

### **Section 2 => Arrow Function Syntax**

1. Guess the output of the following code:  
```js
const add = (a, b) => {
    console.log(a + b);
};
add(15, 25);
```

2. Debug the following code:  
```js
const multiply = a, b => {
    console.log(a * b);
};
multiply(4, 5);
```

3. Explain the basic syntax of an arrow function and mention the purpose of each part (`const`, parameters, `=>`, and `{}`).

4. Write an arrow function named `subtract` that accepts two numbers and prints their difference.

5. Create an arrow function that accepts three numbers and prints their sum. Call the function with values of your choice.

---

### **Section 3 => Arrow Functions with Different Parameters**

1. Guess the output of the following code:  
```js
const square = num => {
    console.log(num * num);
};
square(6);
```

2. Debug the following code:  
```js
const greet = name {
    console.log("Hello " + name);
};
greet("Rahul");
```

3. When are parentheses around parameters optional in an arrow function? When are they compulsory?

4. Write an arrow function without any parameters that prints `"Learning JavaScript is fun!"`.

5. Write three arrow functions:  
- One with no parameters  
- One with a single parameter (to find the cube of a number)  
- One with two parameters (to find the product of two numbers)

---

### Section 4 => Arrow Function with Return

1. Guess the output of the following code:  
```js
const multiply = (a, b) => {
    return a * b;
};
console.log(multiply(7, 8));
```

2. Debug the following code:  
```js
const divide = (a, b) => {
    a / b;
};
console.log(divide(20, 5));
```

3. What is the purpose of the `return` keyword in an arrow function? What happens if we forget to write `return` inside curly braces?

4. Write an arrow function that accepts a number and returns its square.

5. Write an arrow function that accepts marks as a parameter and returns `"Pass"` if marks are greater than or equal to 40, otherwise returns `"Fail"`.

---

### Section 5 => Implicit Return (Short Arrow Function)

1. Guess the output of the following code:  
```js
const double = num => num * 2;
console.log(double(12));
```

2. Debug the following code:  
```js
const add = (a, b) => return a + b;
console.log(add(10, 15));
```

3. What is implicit return in arrow functions? How is it different from using curly braces and the `return` keyword?

4. Convert the following arrow function into an implicit return (short) form:  
```js
const square = (num) => {
    return num * num;
};
```

5. Write an arrow function using implicit return that accepts two numbers and returns their average.

---

### Section 6 => Returning an Object in Arrow Functions

1. Guess the output of the following code:  
```js
const getStudent = () => ({
    name: "Rahul",
    age: 20
});

console.log(getStudent());
```

2. Debug the following code:  
```js
const getStudent = () => {
    name: "Rahul",
    age: 20
};

console.log(getStudent());
```

3. Why do we need to wrap an object in parentheses `()` when using implicit return in an arrow function?

4. Write an arrow function named `createBook` that returns an object containing `title` and `author` properties.

5. Convert the following function into an arrow function that returns an object using implicit return:  
```js
function getUser() {
    return {
        id: 101,
        name: "Krishna"
    };
}
```

---

### Section 7 => Arrow Functions with Default Parameters

1. Guess the output of the following code:  
```js
const greet = (name = "Guest") => {
    console.log("Hello " + name);
};

greet();
greet("Arjun");
```

2. Debug the following code:  
```js
const greet = (name = "Guest") {
    console.log("Hello " + name);
};

greet();
```

3. What are default parameters in an arrow function? When does the default value get used?

4. Write an arrow function named `welcome` that accepts a parameter `name` with a default value of `"Student"` and prints `"Welcome, [name]!"`.

5. Create an arrow function that accepts two parameters: `a` and `b`, where `b` has a default value of `10`. The function should return the sum of `a` and `b`.

---
### section 8 => Arrow Functions with Array Methods

#### A. forEach()

1. Guess the output of the following code:  
```js
const numbers = [10, 20, 30, 40];

numbers.forEach(num => {
    console.log(num);
});
```

2. Debug the following code:  
```js
const numbers = [5, 10, 15];

numbers.forEach(num {
    console.log(num * 2);
});
```

3. What is the purpose of the `forEach()` method? Does it return a new array?

4. Write a program using `forEach()` to print each element of the following array:  
```js
const fruits = ["Apple", "Banana", "Mango"];
```

5. Use `forEach()` to print the square of every number in the array `[2, 4, 6, 8]`.

6. Given the following array of students:

```js
const students = [
    { name: "Jenil", marks: 85 },
    { name: "Krishna", marks: 92 },
    { name: "Arjun", marks: 78 },
    { name: "Rahul", marks: 95 }
];
```

Use `forEach()` to print each student’s name along with their marks in this format:  
`Jenil scored 85 marks`

7. Given the following cart data:

```js
const cart = {
    id: 101,
    items: [
        { product: "Laptop", price: 45000, quantity: 1 },
        { product: "Mouse", price: 800, quantity: 2 },
        { product: "Keyboard", price: 1500, quantity: 1 }
    ]
};
```

Use `forEach()` to print the total price of each product (price × quantity).

---

#### B. map()

1. Guess the output of the following code:  
```js
const numbers = [1, 2, 3, 4];

const squares = numbers.map(num => num * num);

console.log(squares);
```

2. Debug the following code:  
```js
const numbers = [10, 20, 30];

const result = numbers.map(num => {
    num + 5;
});

console.log(result);
```

3. What is the difference between `map()` and `forEach()`?

4. Write a program using `map()` to create a new array where each number in `[5, 10, 15, 20]` is increased by 10.

5. Use `map()` to convert the array of names `["rahul", "krishna", "arjun"]` into an array of uppercase names.

6. Given the following array of movies:

```js
const movies = [
    { title: "Inception", rating: 8.8 },
    { title: "Interstellar", rating: 8.6 },
    { title: "The Dark Knight", rating: 9.0 },
    { title: "Tenet", rating: 7.5 }
];
```

Use `map()` to create a new array that contains only the movie titles in uppercase.

7. Given the following array of students:

```js
const students = [
    { name: "Jenil", marks: 85 },
    { name: "Krishna", marks: 92 },
    { name: "Arjun", marks: 78 },
    { name: "Rahul", marks: 95 }
];
```

Use `map()` to create a new array of objects where each student gets **5 bonus marks**. The new objects should contain `name` and `updatedMarks`.

---

#### C. filter()

1. Guess the output of the following code:  
```js
const numbers = [10, 15, 20, 25, 30];

const result = numbers.filter(num => num >= 20);

console.log(result);
```

2. Debug the following code:  
```js
const numbers = [5, 12, 18, 7, 25];

const result = numbers.filter(num => {
    num > 10;
});

console.log(result);
```

3. What is the purpose of the `filter()` method? What does it return?

4. Write a program using `filter()` to get all even numbers from the array `[11, 14, 17, 20, 23, 26]`.

5. Use `filter()` to select only those students who scored more than 80 from the following array:  
```js
const marks = [75, 88, 92, 60, 85, 70];
```

6. Given the following array of movies:

```js
const movies = [
    { title: "Inception", rating: 8.8 },
    { title: "Interstellar", rating: 8.6 },
    { title: "The Dark Knight", rating: 9.0 },
    { title: "Tenet", rating: 7.5 }
];
```

Use `filter()` to get all movies whose rating is **8.5 or higher**.

7. Given the following cart data:

```js
const cart = {
    id: 101,
    items: [
        { product: "Laptop", price: 45000, quantity: 1 },
        { product: "Mouse", price: 800, quantity: 2 },
        { product: "Keyboard", price: 1500, quantity: 1 },
        { product: "Headphones", price: 2500, quantity: 1 }
    ]
};
```

Use `filter()` to get only those products whose **total price (price × quantity)** is greater than 2000.

---

#### D. reduce()

##### 1. Guess the Output

Guess the output of the following code:

```
const fruits = ["Apple", "Banana", "Mango", "Apple", "Orange"];

const result = fruits.reduce((acc, fruit) => {
    return acc + fruit + " ";
}, "");

console.log(result);
```

##### 2. Debug the Following Code

Find and correct the error in the following code:

```
const numbers = [5, 10, 15, 20];

const total = numbers.reduce((sum, num) => {
    sum + num;
}, 0);

console.log(total);
```

##### 3. Conceptual Question

What is the purpose of the `reduce()` method? What does it return?

##### 4. Count the Frequency of Each Character

Given the following string:

```
const str = "CodingGita";
```

Use the `reduce()` method to count the frequency of each character in the string.

Print the output in the following format:

```
C : 1
o : 1
d : 1
i : 2
n : 1
g : 1
G : 1
t : 1
a : 1
```

##### 5. Calculate the Product

Use `reduce()` to find the product of all numbers in the array `[2, 3, 4, 5]`.


##### 6. Calculate Total Cart Amount

Given the following cart data:

```
const cart = {
    id: 101,
    items: [
        { product: "Laptop", price: 45000, quantity: 1 },
        { product: "Mouse", price: 800, quantity: 2 },
        { product: "Keyboard", price: 1500, quantity: 1 },
        { product: "Headphones", price: 2500, quantity: 1 }
    ]
};
```

Use `reduce()` to calculate the total cost of the cart (price × quantity for each item).

##### 7. Group Movies by Release Year

Given the following movie data:

```
const data = {
    movies: [
        { name: "Dangal", rating: 8.3, yearOfRelease: 2016 },
        { name: "Inception", rating: 8.8, yearOfRelease: 2010 },
        { name: "3 Idiots", rating: 8.4, yearOfRelease: 2009 },
        { name: "Interstellar", rating: 8.7, yearOfRelease: 2014 },
        { name: "Avatar", rating: 7.9, yearOfRelease: 2009 }
    ]
};
```

**Task:** Use the `reduce()` method to group movies according to their year of release.

Print the output in the following format:

```
2009 : 3 Idiots, Avatar
2010 : Inception
2014 : Interstellar
2016 : Dangal
```

**Instructions:**

1. Use the `reduce()` method.
2. Group movies in the object based on `yearOfRelease`.
3. Store movie names belonging to the same year in an array.
4. Print the final result in the given format.




---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/10.major_es6_features/Assignment - Destructuring.md`

# **Destructuring in JavaScript (ES6) – Assignment**

**Instructions:** Solve all the following questions using JavaScript. Read each question carefully and write the required code wherever necessary.

## **1. Array Destructuring**

1. What is array destructuring in JavaScript? Why do we use it?
2. Predict the output of the following code:
   ```
   let employee = ["Riya", 25, "Developer"];

   let [name, age, role] = employee;

   console.log(name);
   console.log(age);
   console.log(role);
   ```
3. Find and correct the error in the following code:
   ```
   let colors = ["Red", "Green", "Blue"];

   let {first, second, third} = colors;

   console.log(first, second, third);
   ```
4. Create an array containing a product's name, price, and quantity. Use array destructuring to store these values in separate variables and print them.
5. Given an array of five programming languages, use array destructuring to extract the first three languages into separate variables. Display them.
6. Consider the following array:
   ```
   let employee = ["Karan", "IT", 25000, "Ahmedabad"];
   ```
   Use array destructuring to extract the employee's name, salary, and city into separate variables without directly accessing array indexes.
7. Create an array containing the details of a book: title, author, price, and publication year. Use array destructuring to extract all four values and display them in a meaningful sentence.

## **2. Skip Values in Array Destructuring**

1. How can we skip elements while using array destructuring? Explain with an example.
2. Predict the output:
   ```
   let numbers = [10, 20, 30, 40, 50];

   let [first, , third, , fifth] = numbers;

   console.log(first);
   console.log(third);
   console.log(fifth);
   ```
3. Find and correct the mistake in the following code to extract the first and third elements:
   ```
   let fruits = ["Apple", "Mango", "Orange"];

   let [first, third] = fruits;

   console.log(first);
   console.log(third);
   ```
4. Given the following array, extract only the first and fourth elements using destructuring:
   ```
   let subjects = ["Maths", "Science", "English", "Computer", "Physics"];
   ```
5. Given an array containing a person's name, age, gender, city, and profession, use destructuring to extract only the name, city, and profession.
6. Consider the following array:
   ```
   let details = ["Laptop", 45000, "Dell", 2, "Electronics"];
   ```
   Use destructuring to extract the product name, brand, and category. Skip the remaining values.
7. Create an array containing seven days of the week. Use destructuring to extract the first, third, fifth, and seventh days. Skip the remaining elements and display the extracted values.

## **3. Default Values in Array Destructuring**

1. What are default values in array destructuring? When are they used?
2. Predict the output:
   ```
   let employee = ["Amit"];

   let [name, department = "IT"] = employee;

   console.log(name);
   console.log(department);
   ```
3. Find and correct the mistake in the following code:
   ```
   let product = ["Mobile"];

   let [name, price = 15000] = product;

   console.log(name);
   console.log(price);
   ```
   The expected output for `price` is `15000`. Rewrite the code correctly.
4. Create an array containing only a person's name and use destructuring to extract their name, age, and city. Set default values of `20` for age and `"Surat"` for city.
5. Given the following array, use destructuring with default values for missing elements:
   ```
   let laptop = ["HP", 55000];

   // Extract brand, price, RAM and storage.
   // Default RAM = "8GB"
   // Default storage = "512GB"
   ```
6. Predict the output and explain why the default value is used only for the missing element:
   ```
   let data = ["JavaScript", undefined, null];

   let [language, version = "ES6", category = "Programming"] = data;

   console.log(language);
   console.log(version);
   console.log(category);
   ```
7. Create an array containing a student's name and marks. Use destructuring to extract the name, marks, and grade. If the grade is missing, assign `"Not Assigned"` as the default value. Display all three values.

## **4. Swap Variables Using Destructuring**

1. What is variable swapping? How can we swap two variables using array destructuring without using a third variable?
2. Predict the output:
   ```
   let x = 50;
   let y = 100;

   [x, y] = [y, x];

   console.log(x);
   console.log(y);
   ```
3. Find and correct the error in the following code to swap the values of `a` and `b`:
   ```
   let a = 15;
   let b = 25;

   [a, b] = [a, b];

   console.log(a, b);
   ```
4. Create two variables `firstName` and `lastName`. Swap their values using destructuring and display the updated values.
5. Given three variables `a`, `b`, and `c`, rotate their values using destructuring.

   Initial values:
   ```
   let a = 10;
   let b = 20;
   let c = 30;
   ```
   Expected values:
   ```
   a = 30
   b = 10
   c = 20
   ```
6. Consider the following code:
   ```
   let x = 5;
   let y = 10;
   let z = 15;
   ```
   Swap the values of `x` and `z` without changing the value of `y`. Do not use a third variable.
7. Create a JavaScript program with three variables storing the scores of three players. Rotate their scores so that:
   - Player 1 gets Player 3's score.
   - Player 2 gets Player 1's score.
   - Player 3 gets Player 2's score.

   Use destructuring and display the updated scores.

## **5. Rest Operator (**`...`**) in Array Destructuring**

1. What is the rest operator in array destructuring? Why do we use `...`?
2. Predict the output:
   ```
   let numbers = [5, 10, 15, 20, 25];

   let [first, second, ...remaining] = numbers;

   console.log(first);
   console.log(second);
   console.log(remaining);
   ```
3. Find and correct the error in the following code:
   ```
   let subjects = ["Maths", "English", "Science", "Computer"];

   let [...remaining, first] = subjects;

   console.log(first);
   console.log(remaining);
   ```
4. Given an array of six city names, use destructuring to extract the first two cities separately and store all remaining cities in another array.
5. Given the following array:
   ```
   let marks = [85, 90, 78, 92, 88, 95];
   ```
   Use destructuring to extract the first mark and the remaining marks into a separate array.
6. Create an array containing eight student names. Use destructuring to extract the first, second, and third students separately. Store all the remaining students in an array and display it.
7. Consider the following array:
   ```
   let products = ["Laptop", "Mobile", "Tablet", "Keyboard", "Mouse", "Monitor"];
   ```
   Use destructuring to:
   - Extract the first product as `mainProduct`.
   - Extract the second product as `secondaryProduct`.
   - Store all remaining products in `otherProducts`.

   Display all three variables.

## **6. Object Destructuring**

1. What is object destructuring in JavaScript? How is it different from array destructuring?
2. Predict the output:
   ```
   let car = {
       brand: "Toyota",
       model: "Fortuner",
       year: 2024
   };

   let { brand, model, year } = car;

   console.log(brand);
   console.log(model);
   console.log(year);
   ```
3. Find and correct the error in the following code:
   ```
   let employee = {
       name: "Rohan",
       salary: 35000,
       department: "Sales"
   };

   let { employeeName, salary, department } = employee;

   console.log(employeeName, salary, department);
   ```
4. Create an object `mobile` containing `brand`, `model`, `price`, and `color`. Use object destructuring to extract all the properties into separate variables and display them.
5. Given the following object, extract only `name` and `city` using object destructuring:
   ```
   let person = {
       name: "Neha",
       age: 22,
       city: "Vadodara",
       profession: "Designer",
       country: "India"
   };
   ```
6. Consider the following object:
   ```
   let course = {
       courseName: "Full Stack Development",
       duration: "6 Months",
       fees: 30000,
       mode: "Online"
   };
   ```
   Use object destructuring to extract `courseName`, `fees`, and `mode`. Do not follow the order in which the properties are written in the object.
7. Create an object `movie` containing `name`, `director`, `rating`, and `releaseYear`. Use object destructuring to extract the details and display them in a meaningful sentence.

## **7. Rename Variables in Object Destructuring**

1. What is variable renaming in object destructuring? Why do we use it?
2. Predict the output:
   ```
   let user = {
       name: "Dhruv",
       age: 24
   };

   let { name: userName, age: userAge } = user;

   console.log(userName);
   console.log(userAge);
   ```
3. Find and correct the error in the following code:
   ```
   let product = {
       name: "Keyboard",
       price: 1200
   };

   let { name: productName, price } = product;

   console.log(name);
   console.log(price);
   ```
4. Given the following object, extract `name` as `customerName` and `city` as `customerCity`:
   ```
   let customer = {
       name: "Priya",
       city: "Rajkot",
       age: 25
   };
   ```
5. Create an object `teacher` with properties `name`, `subject`, and `experience`. Use destructuring to rename them as `teacherName`, `subjectName`, and `yearsOfExperience`. Display the renamed variables.
6. Consider the following object:
   ```
   let laptop = {
       brand: "Lenovo",
       price: 65000,
       processor: "Intel i7",
       ram: "16GB"
   };
   ```
   Extract the properties using destructuring and rename them as `laptopBrand`, `laptopPrice`, `cpu`, and `memory`. Display the values.
7. Create two objects `student` and `teacher`. Both objects should contain a property named `name`. Use destructuring to extract their names into different variables (`studentName` and `teacherName`) and display both names.

## **8. Default Values in Object Destructuring**

1. What are default values in object destructuring? When does JavaScript use a default value?
2. Predict the output:
   ```
   let employee = {
       name: "Kunal"
   };

   let { name, salary = 25000 } = employee;

   console.log(name);
   console.log(salary);
   ```
3. Find and correct the mistake in the following code:
   ```
   let user = {
       username: "admin"
   };

   let { username, role = "User" } = user;

   console.log(username);
   console.log(role);
   ```
   The expected output for `role` is `"Admin"`.
4. Create an object `student` containing only `name` and `branch`. Use destructuring to extract `name`, `branch`, and `semester`. Set the default value of `semester` to `3`.
5. Given the following object, use destructuring with default values:
   ```
   let order = {
       product: "Headphones",
       quantity: 2
   };

   // Extract product, quantity and deliveryStatus.
   // Default deliveryStatus = "Pending"
   ```
6. Predict the output and explain the difference between a missing property and a property containing `null`.
   ```
   let user = {
       name: "Aarav",
       city: null
   };

   let { name, city = "Ahmedabad", country = "India" } = user;

   console.log(name);
   console.log(city);
   console.log(country);
   ```
7. Create an object `event` containing `eventName` and `location`. Use destructuring to extract `eventName`, `location`, `date`, and `organizer`. Set default values of `"Not Announced"` for `date` and `"College Committee"` for `organizer`. Display all four details.

## **9. Nested Object Destructuring**

1. What is nested object destructuring? Why do we use it when working with nested objects?
2. Predict the output:
   ```
   let employee = {
       name: "Mehul",
       address: {
           city: "Surat",
           state: "Gujarat"
       }
   };

   let { address: { city, state } } = employee;

   console.log(city);
   console.log(state);
   ```
3. Find and correct the error in the following code:
   ```
   let company = {
       name: "Tech Solutions",
       location: {
           city: "Pune",
           country: "India"
       }
   };

   let { location: city } = company;

   console.log(city);
   ```
   The expected output should be `Pune`.
4. Given the following object, use nested destructuring to extract the employee's street and city:
   ```
   let employee = {
       name: "Ravi",
       address: {
           street: "MG Road",
           city: "Ahmedabad"
       }
   };
   ```
5. Create an object `school` containing:
   - `schoolName`
   - `principal` object with `name` and `experience`
   - `location` object with `city` and `state`

   Use nested destructuring to extract and display the principal's name and school's city.
6. Consider the following object:
   ```
   let product = {
       name: "Smart TV",
       specifications: {
           screen: "55 inches",
           resolution: "4K",
           connectivity: {
               wifi: true,
               bluetooth: true
           }
       }
   };
   ```
   Use nested destructuring to extract `name`, `screen`, `resolution`, `wifi`, and `bluetooth` into separate variables. Display them.
7. Create an object `college` containing `collegeName`, `department`, and `contact`. The `department` object should contain `departmentName` and `hod`. The `contact` object should contain `email` and `phone`.

   Use nested destructuring to extract all the details into separate variables and display them.

## **10. Destructuring in Function Parameters**

1. What is destructuring in function parameters? Why is it useful when passing objects to functions?
2. Predict the output:
   ```
   function display({ name, city }) {
       console.log(`${name} lives in ${city}`);
   }

   display({
       name: "Ishita",
       city: "Mumbai"
   });
   ```
3. Find and correct the error in the following code:
   ```
   function showProduct({ name, price }) {
       console.log(name);
       console.log(price);
   }

   showProduct("Laptop", 50000);
   ```
   The function should display `Laptop` and `50000`.
4. Create a function `showEmployee()` that accepts an object containing `name`, `department`, and `salary` as parameters. Use destructuring directly in the function parameters and display all the details.
5. Create a function `displayBook()` that accepts an object containing `title`, `author`, and `price`. Use parameter destructuring to display the book details.
6. Consider the following function:
   ```
   function calculateBill({ price, quantity, discount }) {
       // Write your code here
   }
   ```
   Complete the function using parameter destructuring. Calculate the final bill amount after subtracting the discount.

   Call the function with an object containing all three properties.
7. Create a function `displayStudent()` that accepts a student object containing `name`, `branch`, and a nested `address` object with `city` and `state`.

   Use nested destructuring directly in the function parameters to display the student's name, branch, city, and state.

**Note:** Students should write complete JavaScript code for programming questions and mention the output wherever required.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/10.major_es6_features/Assignment - Spread_&_Rest_Operators.md`

# Assignment - Spread(...) & Rest(...) operator in JS(ES6)
---
### Spread with Arrays

1. Create a new array that is an exact copy of `[10, 20, 30]` using the spread operator. Then add the number `40` at the end of the new array without changing the original.

2. You have two arrays:  
   `let frontend = ["HTML", "CSS"]`  
   `let backend = ["Node", "MongoDB"]`  
   Merge them into a single array called `fullStack` using spread.

3. Given the array `let scores = [45, 67, 89, 32, 90]`, create a new array that contains `0` at the beginning, all the scores in the middle, and `100` at the end. Also convert the string `"JavaScript"` into an array of individual characters using spread.

---

### Spread with Objects

1. Make a shallow copy of this object using spread:  
   `let student = { name: "Arjun", age: 19 }`

2. Merge these two objects into one:  
   `let personal = { name: "Krishna", city: "Ahmedabad" }`  
   `let academic = { branch: "CSE", year: 2 }`

3. Start with this object:  
   `let user = { name: "Jenil", age: 20, city: "Surat" }`  
   Create a new object that keeps all existing properties, changes the age to `21`, and adds a new property `college: "CodingGita"`. Make sure the original object remains unchanged.

---

### Spread in Function Calls

1. Write a function `multiply(a, b, c)` that returns the product of three numbers. Then call it by spreading the array `[2, 4, 5]`.

2. Use the spread operator with `Math.max()` to find the highest number from the array `[78, 92, 65, 88, 95]`.

3. Create a function `introduce(name, age, city)` that prints a sentence using the three parameters. Call this function by spreading an array that contains a name, age, and city. Also demonstrate what happens if the array has more or fewer than 3 elements.

---

### Rest in Function Parameters

1. Write a function `sumAll(...numbers)` that accepts any number of arguments and returns their total sum.

2. Create a function `showDetails(firstName, ...otherInfo)` that prints the first name separately and the remaining values as an array.

3. Write a function `calculateAverage(...marks)` that takes any number of marks, calculates their average, and returns it. If no marks are passed, return `0`. Also handle the case where only one mark is given.

---

### Rest in Array Destructuring

1. From the array `["HTML", "CSS", "JavaScript", "React"]`, extract the first element into a variable called `first` and put the remaining elements into an array called `rest`.

2. Given `let colors = ["Red", "Green", "Blue", "Yellow", "Purple"]`, extract the first two colors into separate variables and collect the rest into a new array.

3. You have an array of student names: `["Arjun", "Mahir", "Krishna", "Jenil", "Aryan", "Dev"]`. Extract the first name as `monitor`, the second name as `viceMonitor`, and put all remaining names into an array called `students`. Then write a small function that accepts any number of extra names using rest and adds them to the `students` array.

---

### Rest in Object Destructuring

1. From this object:  
   `let student = { name: "Arjun", age: 19, branch: "CSE" }`  
   Extract the `name` into a variable and put the remaining properties into a new object called `details`.

2. Given:  
   `let product = { id: 101, title: "Laptop", price: 45000, brand: "Dell", rating: 4.5 }`  
   Extract `title` and `price` into separate variables and collect the rest of the properties into an object called `info`.

3. Start with this object:  
   `let user = { name: "Krishna", age: 20, city: "Ahmedabad", skills: ["HTML", "CSS", "JS"], college: "CodingGita" }`  
   Extract `name` and `skills`. Put everything else into a new object called `profile`. Then create a function that accepts any number of additional skills using rest and returns a new skills array that combines the original skills with the new ones.



---

# Source: `Semester_1/javascript_for_backend(sem_01)/sem_01/10.major_es6_features/Assignment - Templete_Literals_in_JS.md`

# **Template Literals – Assignment**

**Instructions:** Solve all the following questions using JavaScript. Read each question carefully and write the required code wherever necessary.

## **1. Insert Variables (Interpolation)**

1. What is the purpose of `${}` in template literals? Explain with a simple example.
2. Predict the output of the following code:
   ```
   let firstName = "Rahul";
   let city = "Ahmedabad";

   console.log(`My name is ${firstName} and I live in ${city}.`);
   ```
3. Find and correct the error in the following code:
   ```
   let product = "Laptop";
   let price = 45000;

   let message = "The ${product} costs Rs. ${price}";
   console.log(message);
   ```
4. Create variables `studentName`, `collegeName`, and `semester`. Use template literals to print the following message:

   `My name is Priya. I study at ABC College in semester 2.`
5. Create variables `movieName`, `actor`, and `releaseYear`. Print a sentence using all three variables inside a template literal.
6. What is the difference between the following two statements? Explain why their outputs are different.
   ```
   let name = "Amit";

   console.log(`Hello ${name}`);
   console.log(`Hello name`);
   ```
7. Create variables `itemName`, `quantity`, and `price`. Calculate the total amount and print the following message using a template literal:

   `You purchased 3 notebooks at Rs. 50 each. Total amount: Rs. 150.`

## **2. Insert Expressions**

1. What is an expression in JavaScript? How can we use an expression inside `${}`?
2. Predict the output:
   ```
   let x = 15;
   let y = 5;

   console.log(`Addition: ${x + y}`);
   console.log(`Division: ${x / y}`);
   console.log(`Remainder: ${x % y}`);
   ```
3. Predict the output of the following code:
   ```
   let a = 12;
   let b = 8;

   console.log(`Result: ${a + b * 2}`);
   console.log(`Result: ${(a + b) * 2}`);
   ```
4. Create two variables `length` and `width`. Print the area and perimeter of a rectangle using template literals. Perform the calculations directly inside `${}`.
5. Create variables `principal`, `rate`, and `time`. Calculate simple interest using the formula:

   `SI = (Principal × Rate × Time) / 100`

   Print the result using a template literal.
6. Find and correct the error in the following code:
   ```
   let num1 = 20;
   let num2 = 10;

   console.log(`Average: ${num1 + num2 / 2}`);
   ```
   The expected output is `Average: 15`.
7. Create variables `totalMarks` and `totalSubjects`. Calculate the average marks and print the following message using a template literal:

   `You scored an average of 85 marks.`

## **3. Multiline Strings**

1. What is a multiline string? How do template literals make it easier to create multiline strings?
2. Predict the output of the following code:
   ```
   let message = `
   JavaScript
   Python
   Java
   `;

   console.log(message);
   ```
3. Find and correct the error in the following code to print the message on three separate lines:
   ```
   let details = "Name: Riya
   Age: 20
   Course: B.Tech";

   console.log(details);
   ```
4. Create a multiline string using template literals to display the following details:
   ```
   Employee Details
   Name: Karan
   Department: Development
   Salary: 30000
   ```
5. Create a multiline string to display a restaurant menu containing at least four food items with their prices.
6. Write a JavaScript program that stores a university notice in a multiline string and displays it in the following format:
   ```
   IMPORTANT NOTICE
   ----------------
   Examination starts from 15 January.
   Students must carry their ID cards.
   Report 30 minutes before the exam.
   ```
7. Create a multiline string for an invoice containing customer details, product details, quantity, price, and total amount. Store the values in separate variables and display them using template literals.

## **4. HTML Templates**

1. What are HTML templates in JavaScript? Why are template literals useful when creating HTML content dynamically?
2. Predict the output of the following code:
   ```
   let product = "Smartphone";
   let price = 25000;

   let html = `
   <div>
       <h2>${product}</h2>
       <p>Price: Rs. ${price}</p>
   </div>
   `;

   console.log(html);
   ```
3. Find and correct the mistake in the following code:
   ```
   let course = "Full Stack Development";
   let duration = "6 Months";

   let card = "
   <div>
       <h2>${course}</h2>
       <p>${duration}</p>
   </div>
   ";

   console.log(card);
   ```
4. Create an HTML template for a book card using JavaScript variables `bookName`, `author`, and `price`. Display all three details using appropriate HTML tags.
5. Create an HTML template for a restaurant menu item using the variables `dishName`, `category`, and `price`. Display the information inside a `div` element.
6. Create an HTML template for an employee profile using the variables `employeeName`, `designation`, `department`, and `experience`. Use appropriate HTML elements such as `h2`, `p`, and `span`.
7. Create an HTML template for a shopping product card using the variables `productName`, `price`, `discount`, and `stockStatus`. Display the product details and calculate the discounted price directly inside the template literal.

## **5. Ternary Operator Inside Template Literals**

1. What is the purpose of using a ternary operator inside `${}`? Explain with a simple example.
2. Predict the output:
   ```
   let age = 17;

   console.log(`Entry: ${age >= 18 ? "Allowed" : "Not Allowed"}`);
   ```
3. Predict the output of the following code:
   ```
   let temperature = 38;

   let message = `Weather: ${
       temperature > 40 ? "Very Hot" :
       temperature >= 30 ? "Hot" : "Pleasant"
   }`;

   console.log(message);
   ```
4. Create a variable `balance`. Use a ternary operator inside a template literal to display `"Sufficient Balance"` if the balance is greater than or equal to 500, otherwise display `"Low Balance"`.
5. Create a variable `attendance`. Display `"Eligible for Exam"` if attendance is at least 75%, otherwise display `"Not Eligible"` using a template literal and ternary operator.
6. Create a variable `number`. Use a nested ternary operator inside a template literal to display whether the number is positive, negative, or zero.
7. Create variables `marks` and `studentName`. Use a nested ternary operator inside a template literal to display the student's result according to the following conditions:
   - Marks greater than or equal to 90: Excellent
   - Marks greater than or equal to 75: Very Good
   - Marks greater than or equal to 50: Pass
   - Otherwise: Fail

## **6. Objects & Arrays Inside Template Literals**

1. How can we access object properties and array elements inside a template literal? Explain with examples.
2. Predict the output:
   ```
   let employee = {
       name: "Meera",
       department: "HR"
   };

   console.log(`Employee: ${employee.name}`);
   console.log(`Department: ${employee.department}`);
   ```
3. Predict the output of the following code:
   ```
   let colors = ["Red", "Blue", "Green"];

   console.log(`First Color: ${colors[0]}`);
   console.log(`Last Color: ${colors[colors.length - 1]}`);
   ```
4. Create an object `car` with properties `brand`, `model`, and `year`. Display all its details in a single sentence using a template literal.
5. Create an array containing five city names. Use a template literal and the `join()` method to display them in the following format:

   `My favourite cities are Delhi, Mumbai, Pune, Surat and Jaipur.`
6. Create an object `order` containing `customerName`, `product`, and `quantity`. Print an order summary using a template literal. Calculate the total price using the product price and quantity.
7. Create an array of three student objects. Each object should contain `name`, `branch`, and `marks`. Use a template literal to display the details of the second student in the following format:
   ```
   Student Name: Ananya
   Branch: IT
   Marks: 88
   ```

## **7. Common Mistakes in Template Literals**

1. Which symbol is used to create template literals in JavaScript? Why can't we use single or double quotes for interpolation?
2. Predict the output:
   ```
   let name = "Rohit";

   console.log(`Hello name`);
   console.log(`Hello ${name}`);
   ```
3. Find and correct the errors in the following code:
   ```
   let price = 500;

   console.log("The price is ${price}");
   ```
4. Write the correct syntax to insert a variable named `courseName` into a template literal.
5. Find and correct all the mistakes in the following code:
   ```
   let name = "Sneha";
   let age = 21;

   let message = "My name is ${name}
   I am ${age} years old.";

   console.log(message);
   ```
6. A student writes the following code but expects the output to be `Total: 100`.
   ```
   let a = 40;
   let b = 60;

   console.log(`Total: a + b`);
   ```
   Identify the mistake and rewrite the correct statement.
7. Write a JavaScript program using template literals to display the following output. Make sure that you use backticks, variable interpolation, and expressions correctly.
   ```
   Product: Headphones
   Quantity: 2
   Price per item: Rs. 1500
   Total Amount: Rs. 3000
   ```

