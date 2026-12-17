# JavaScript Practical Exam — Zero to Hero

**Exam focus:** JavaScript & Asynchronous Programming  
**How to study:** Read one topic, type every example yourself, run it, then explain the output aloud. Do not just copy-paste.

## Study order

### 1. JavaScript introduction and setup
- What JavaScript is; browser JavaScript vs Node.js.
- Ways to run JS: browser console and a `.js` file with Node.js.
- `console.log()`, comments, statements, case sensitivity.
```js
console.log("Hello, JavaScript!");
// This is a single-line comment
```

### 2. Variables and data types
- `let`, `const`; understand why `var` is older.
- string, number, boolean, undefined, null, object, bigint, symbol.
- `typeof`, reassignment, naming rules.
```js
let studentName = "Aman";
const age = 18;
let isPresent = true;
console.log(studentName, age, isPresent);
console.log(typeof studentName);
```

### 3. Operators and conditions
- Arithmetic, assignment, comparison, logical, increment/decrement.
- `if`, `if...else`, else-if ladder, nested if, `switch`.
- Practice: even/odd, positive/negative, largest of three, grade calculator.

### 4. Loops and output prediction
- `for`, `while`, `do...while`; `break`, `continue`.
- Trace initialization → condition → body → update.
- Nested loops and simple patterns; predict output before running.

### 5. Functions and scope
- Function declaration, function expression, arrow function.
- Parameters vs arguments, return value, local/global scope.
```js
function add(a, b) {
  return a + b;
}
console.log(add(5, 3));

const multiply = (a, b) => a * b;
console.log(multiply(4, 2));
```

### 6. Arrays and objects
- Create/read/update array elements; `length`, loops, common methods.
- Objects: key-value pairs, dot/bracket access, update properties.
- Destructuring, spread/rest, template literals.
- Practice: student records, total marks, search a student.

### 7. Modern JavaScript (ES6+)
- `let/const`, arrow functions, template literals, destructuring.
- Spread and rest operators, enhanced object literals, classes.
- Learn import/export only if included in class practical work.

### 8. DOM and browser events
- DOM meaning; `getElementById`, `querySelector`, `querySelectorAll`.
- `textContent`, `innerHTML`, `style`, `classList`.
- `createElement`, `append`, `addEventListener`, form input values.
- Practical: button click counter, change heading, add student card.

### 9. Asynchronous JavaScript
- Synchronous vs asynchronous execution.
- Callback idea; Promise states: pending, fulfilled, rejected.
- `.then()`, `.catch()`, `.finally()`; `async`/`await`.
- `try...catch` with async code; understand output order.
```js
const getData = () => new Promise((resolve) => {
  setTimeout(() => resolve("Data received"), 1000);
});

async function showData() {
  try {
    const result = await getData();
    console.log(result);
  } catch (error) {
    console.log(error);
  }
}
showData();
```

### 10. Fetch and JSON
- JSON meaning; `JSON.stringify()` and `JSON.parse()`.
- Fetch request, response, `response.json()`, error handling.
- Understand GET vs POST at a beginner level.
```js
async function loadUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!response.ok) throw new Error("Request failed");
    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.log("Error:", error.message);
  }
}
```

### 11. Node.js basics (revise after the exam-core topics)
- What Node.js is; run a file using `node filename.js`.
- Modules, npm, package.json; CommonJS `require` and `module.exports`.
- Basic HTTP server only if taught in your practical sessions.

## Must-practice practical programs
1. Print details of a student and use all basic data types.
2. Calculator using conditions or switch.
3. Check even/odd and largest of three numbers.
4. Print multiplication table and factorial using loops.
5. Predict nested-loop output and print a pattern.
6. Create a function for sum, average and prime check.
7. Find max/min and total of an array.
8. Store student details in an object and destructure it.
9. Change webpage text/style on button click.
10. Add items/cards to a webpage using DOM.
11. Create a Promise and handle resolve/reject.
12. Fetch JSON data using async/await and try/catch.

## Viva quick questions
- What is JavaScript? A programming language used to make web pages interactive; it also runs outside browsers with Node.js.
- Difference between `let` and `const`? `let` can be reassigned; `const` cannot be reassigned.
- What does `typeof` do? It returns a string describing a value's type.
- What is a function? A reusable block of code.
- What is an array? An ordered collection of values.
- What is an object? A collection of key-value properties.
- What is DOM? The browser's object representation of an HTML document.
- What is an event? An action such as click, input or submit.
- What is a Promise? An object representing the eventual result of an asynchronous operation.
- Why use async/await? To write Promise-based asynchronous code in a clearer style.
- What does fetch return? A Promise that resolves to a Response object.

## Self-test checklist
- [ ] I can write a program without looking at notes.
- [ ] I can predict loop output on paper.
- [ ] I can explain every line of my code.
- [ ] I can select an HTML element and handle a click.
- [ ] I can explain Promise, async/await and fetch.

**Rule:** If you cannot explain a line, revise that concept before moving on.
