<!-- Complete subject notes copied from the repository's existing end-semester preparation guide. Preserve source coverage; use faculty's latest scope as final authority. -->

# JavaScript for Backend — End-Semester Exam Preparation

> **Purpose:** Exam-focused notes with clear definitions, syntax, examples, output questions, programming practice, and a model paper.
>
> **Coverage:** Prepared from the repository's `00.syllabus.md`. The syllabus includes JavaScript fundamentals, ES6+, asynchronous JavaScript, Node.js, and REST APIs. Confirm the faculty's final exam scope before skipping any unit.

---

## 1. Introduction to JavaScript

- **JavaScript (JS):** A high-level, dynamically typed programming language used to make web pages interactive and to build server-side applications.
- **Uses:** Form validation, DOM interaction, web applications, APIs, servers, and automation.
- **JavaScript vs Java:** They are different languages. Java is class-based and statically typed; JavaScript is dynamically typed and supports prototype-based object behaviour.
- **Where JS runs:** Browsers and runtimes such as Node.js.
- **ECMAScript:** The standard specification on which JavaScript is based.

### Environment
- Browser: open Developer Tools → Console.
- Node.js: install Node.js, check with `node -v`, run a file using `node filename.js`.
- npm: Node Package Manager, used to install and manage packages.

Example:
```js
console.log("Hello, JavaScript!");
```
Output: `Hello, JavaScript!`

## 2. Basic Syntax, Variables and Constants

JavaScript is case-sensitive. Statements commonly end with semicolons. Code blocks use curly braces.

### Variables
- `var`: function-scoped; can be redeclared and reassigned. Avoid in modern code.
- `let`: block-scoped; can be reassigned but not redeclared in the same scope.
- `const`: block-scoped; cannot be reassigned and must be initialized.

```js
let age = 17;
age = 18;
const college = "CG";
console.log(age, college);
```

**Block scope:** A variable declared with `let` or `const` inside `{}` is available only inside that block.

### Data types

**Primitive:** string, number, bigint, boolean, undefined, null, symbol.

**Non-primitive:** objects, arrays, functions.

```js
let name = "Aman";       // string
let marks = 92;          // number
let passed = true;       // boolean
let result;              // undefined
let selected = null;     // intentional absence of value
let skills = ["JS", "HTML"]; // array
let student = { name: "Aman", age: 18 }; // object
console.log(typeof name); // string
console.log(typeof marks); // number
console.log(typeof null); // object (historical JS behaviour)
```

**Type conversion:** Explicit conversion, e.g. `Number("25")`, `String(10)`, `Boolean(1)`.

**Type coercion:** Automatic conversion by JavaScript, e.g. `"5" + 2` gives `"52"`, while `"5" - 2` gives `3`.

## 3. Operators and Expressions

| Category | Operators | Example |
|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--` | `7 % 2 // 1` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` | `x += 2` |
| Comparison | `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=` | `5 === "5"` is false |
| Logical | `&&`, `||`, `!` | `age >= 18 && citizen` |
| Ternary | `condition ? a : b` | `age >= 18 ? "Adult" : "Minor"` |
| Type | `typeof`, `instanceof` | `typeof 42` |

**Important:** `==` compares after type conversion when needed; `===` compares value and type. Prefer strict equality (`===`).

Operator precedence decides which operation is evaluated first. Parentheses make expressions clearer.

## 4. Conditional Statements

### if / else if / else
```js
let marks = 76;
if (marks >= 90) {
  console.log("A");
} else if (marks >= 60) {
  console.log("B");
} else {
  console.log("C");
}
```
Output: `B`

### switch
Used when one expression is compared against multiple cases.
```js
let day = 2;
switch (day) {
  case 1: console.log("Monday"); break;
  case 2: console.log("Tuesday"); break;
  default: console.log("Invalid day");
}
```
`break` prevents fall-through to the next case. `default` runs when no case matches.

## 5. Loops and Control Statements

- `for`: useful when the number of iterations is known.
- `while`: checks condition before each iteration.
- `do...while`: executes body at least once.
- `for...of`: iterates over values of an iterable (array, string, etc.).
- `for...in`: iterates over enumerable property keys (often object keys).

```js
for (let i = 1; i <= 5; i++) console.log(i);

let n = 1;
while (n <= 3) {
  console.log(n);
  n++;
}

let count = 1;
do {
  console.log(count);
  count++;
} while (count <= 2);

for (const value of [10, 20, 30]) console.log(value);
```

- `break`: exits the loop.
- `continue`: skips the current iteration.
- Infinite loop: a loop whose terminating condition never becomes false.

## 6. Functions and Scope

A function is a reusable block of code that performs a task.

### Function declaration
```js
function add(a, b) {
  return a + b;
}
console.log(add(4, 6)); // 10
```

### Function expression
```js
const multiply = function (a, b) {
  return a * b;
};
```

### Parameters and arguments
- **Parameter:** variable listed in function definition.
- **Argument:** actual value passed during function call.
- **return:** sends a value back and ends the function.
- Without an explicit return, a function returns `undefined`.

### Scope
- Global scope: accessible throughout the relevant script/module scope.
- Function scope: available inside the function.
- Block scope: available inside a block; `let` and `const` use block scope.
- Lexical scope: inner functions can access variables from their outer scope.

### Closure
A closure is a function bundled with access to variables from its outer lexical scope, even after the outer function has finished.
```js
function counter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}
const next = counter();
console.log(next()); // 1
console.log(next()); // 2
```

## 7. Arrays and Objects

### Arrays
An array stores an ordered collection of values. Indexing starts at 0.
```js
const fruits = ["apple", "mango", "banana"];
console.log(fruits[0]); // apple
console.log(fruits.length); // 3
fruits.push("orange"); // add at end
fruits.pop();          // remove from end
fruits.unshift("kiwi"); // add at start
fruits.shift();         // remove from start
```

Common methods:
- `push()` / `pop()`: add/remove at end.
- `unshift()` / `shift()`: add/remove at beginning.
- `includes()`: checks whether a value exists.
- `indexOf()`: returns first matching index or -1.
- `slice(start, end)`: returns a shallow copy; original array is unchanged.
- `splice(start, deleteCount, ...items)`: changes the original array.
- `forEach()`: runs a callback for each element.
- `map()`: creates a new array from callback results.
- `filter()`: creates a new array containing elements that pass a condition.
- `reduce()`: combines elements into one accumulated result.

```js
const nums = [1, 2, 3, 4];
console.log(nums.map(n => n * 2));       // [2, 4, 6, 8]
console.log(nums.filter(n => n % 2 === 0)); // [2, 4]
console.log(nums.reduce((sum, n) => sum + n, 0)); // 10
```

### Objects
An object stores data as key-value pairs (properties).
```js
const student = {
  name: "Riya",
  age: 18,
  greet() {
    return "Hello " + this.name;
  }
};
console.log(student.name);       // Riya
console.log(student["age"]);     // 18
student.course = "CSE";           // add property
student.age = 19;                 // update property
delete student.course;            // delete property
console.log(student.greet());     // Hello Riya
```

- Dot notation: `object.key`
- Bracket notation: `object["key"]`; useful for dynamic keys or keys with spaces.
- `this`: in a method call, commonly refers to the object before the dot; exact behaviour depends on how a function is called.

## 8. Error Handling and Debugging

### Types of errors
- Syntax error: code violates language grammar.
- Reference error: accessing an undeclared variable.
- Type error: operation is invalid for a value's type.
- Runtime error: error occurring while program executes.

### try / catch / finally / throw
```js
try {
  let age = -2;
  if (age < 0) throw new Error("Age cannot be negative");
  console.log(age);
} catch (error) {
  console.log(error.message);
} finally {
  console.log("Execution completed");
}
```
- `try`: code that may fail.
- `catch`: handles a thrown error.
- `finally`: runs whether an error occurs or not.
- `throw`: creates/throws an error.

### Debugging
Use `console.log()`, browser/VS Code debugger, breakpoints, step over/into, and inspect variable values.

## 9. Arrow Functions

Arrow functions provide shorter function syntax.
```js
const add = (a, b) => a + b;
const square = n => n * n;
const greet = () => "Hello";
console.log(add(2, 3)); // 5
```

- Single expression can use implicit return.
- For multiple statements, use braces and explicit `return`.
- Arrow functions do not have their own `this`; they use lexical `this`.
- They are not suitable as constructors and cannot be called with `new`.

**Normal function vs arrow function:** Normal functions have their own `this` based on invocation; arrow functions inherit `this` from surrounding scope.

## 10. Modern JavaScript (ES6+)

### Template literals
Use backticks and `${expression}`.
```js
const name = "Aman";
console.log(`Welcome, ${name}!`);
```

### Destructuring
Extract values from arrays or properties from objects.
```js
const [a, b] = [10, 20];
const { name, age } = { name: "Aman", age: 18 };
```

### Spread operator (...)
Expands elements/properties.
```js
const first = [1, 2];
const second = [...first, 3, 4];
const copy = { ...{ x: 1, y: 2 } };
```

### Rest parameter (...)
Collects remaining arguments into an array.
```js
function total(...numbers) {
  return numbers.reduce((sum, n) => sum + n, 0);
}
console.log(total(1, 2, 3)); // 6
```

**Spread vs Rest:** Same `...` syntax; spread expands, rest collects.

### Enhanced object literals
```js
const name = "Aman";
const user = {
  name,                 // property shorthand
  greet() { return "Hi"; } // method shorthand
};
```

### Classes and inheritance
A class is syntax for creating objects using JavaScript's prototype-based system.
```js
class Person {
  constructor(name) {
    this.name = name;
  }
  greet() {
    return `Hi, I am ${this.name}`;
  }
}
class Student extends Person {
  constructor(name, course) {
    super(name);
    this.course = course;
  }
}
const s = new Student("Aman", "CSE");
console.log(s.greet()); // Hi, I am Aman
```
- `constructor()`: initializes a new object.
- `extends`: creates a subclass.
- `super()`: calls parent constructor; must be called before using `this` in a derived constructor.
- `new`: creates an instance.

### Modules
Modules split code into reusable files.
```js
// math.js
export const add = (a, b) => a + b;
export default function square(n) { return n * n; }

// app.js
import square, { add } from "./math.js";
console.log(add(2, 3), square(4));
```
- Named export: import using matching name inside braces.
- Default export: one default export per module; can be imported with a chosen name.
- Node.js may use CommonJS (`require`, `module.exports`) or ES modules (`import`, `export`), depending on project configuration.

### Iterators and generators
- Iterable: an object that can be iterated, such as an array or string.
- Iterator: object with a `next()` method returning `{ value, done }`.
- Generator: function declared with `function*`; `yield` pauses and produces a value.
```js
function* numbers() {
  yield 1;
  yield 2;
}
const it = numbers();
console.log(it.next()); // { value: 1, done: false }
console.log(it.next()); // { value: 2, done: false }
console.log(it.next()); // { value: undefined, done: true }
```

## 11. Synchronous and Asynchronous JavaScript

- **Synchronous:** tasks run in sequence; each statement waits for the previous one to finish.
- **Asynchronous:** long-running work can complete later without blocking the rest of the program.
- JavaScript commonly uses the event loop, call stack, and task queues to coordinate asynchronous work.

```js
console.log("First");
setTimeout(() => console.log("Timer"), 0);
console.log("Last");
// First
// Last
// Timer
```
A zero-millisecond timer does not mean it runs immediately; its callback runs later when the event loop can process it.

## 12. Callbacks

A callback is a function passed to another function to be called later or when an operation completes.
```js
function processUser(name, callback) {
  callback(name);
}
processUser("Aman", name => console.log("Hello " + name));
```

**Callback hell:** deeply nested callbacks that make code difficult to read and maintain. Promises and async/await help manage this.

## 13. Promises

A Promise represents the eventual success or failure of an asynchronous operation.

States:
1. Pending
2. Fulfilled
3. Rejected

```js
const task = new Promise((resolve, reject) => {
  const success = true;
  if (success) resolve("Completed");
  else reject(new Error("Failed"));
});

task
  .then(result => console.log(result))
  .catch(error => console.log(error.message))
  .finally(() => console.log("Finished"));
```

- `resolve()`: fulfills the promise.
- `reject()`: rejects the promise.
- `.then()`: handles fulfillment.
- `.catch()`: handles rejection.
- `.finally()`: runs after settlement.
- `Promise.all()`: fulfills when all promises fulfill; rejects if one rejects.
- `Promise.allSettled()`: waits for all promises to settle.
- `Promise.race()`: settles with the first settled promise.
- `Promise.any()`: fulfills with the first fulfilled promise; rejects if all reject.

## 14. Async / Await and Asynchronous Errors

- `async` makes a function return a Promise.
- `await` pauses that async function until a Promise settles; it does not block the entire JavaScript runtime.
- Use `try/catch` to handle rejected promises.

```js
function getData() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Data received"), 500);
  });
}

async function showData() {
  try {
    const result = await getData();
    console.log(result);
  } catch (error) {
    console.log("Error:", error.message);
  }
}
showData();
```

**Promise vs async/await:** Both handle asynchronous operations. Async/await is syntax built on Promises and often makes sequential asynchronous code easier to read.

## 15. Fetch API, AJAX and External APIs

- **AJAX:** technique for exchanging data with a server asynchronously without reloading the whole page.
- **API:** a defined way for software systems to communicate.
- **Fetch API:** browser API that makes HTTP requests and returns a Promise.

```js
async function loadUsers() {
  try {
    const response = await fetch("https://example.com/api/users");
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error(error.message);
  }
}
```
This is a syntax example; `example.com/api/users` is a placeholder endpoint.

Important:
- `fetch()` rejects for network-level failures, but an HTTP error such as 404 does not automatically reject; check `response.ok`.
- `response.json()` reads and parses JSON asynchronously.
- JSON means JavaScript Object Notation, a text format for exchanging data.
- External APIs may require authentication, permissions, or specific request headers.

## 16. Introduction to Node.js

- **Node.js:** an open-source JavaScript runtime that runs JavaScript outside the browser.
- Built on the V8 JavaScript engine.
- Common uses: servers, command-line tools, APIs, real-time applications.
- Node.js is not a programming language or framework.

Basic commands:
```bash
node -v
npm -v
node app.js
npm init -y
```

### Node.js modules and npm
A module is reusable code. npm manages packages and project dependencies.

Common module types:
- Core/built-in modules: supplied by Node.js, e.g. `fs`, `http`, `path`.
- Local modules: files created in a project.
- Third-party modules: installed packages, e.g. Express.

### CommonJS
```js
// greet.js
function greet(name) { return "Hello " + name; }
module.exports = greet;

// app.js
const greet = require("./greet");
console.log(greet("Aman"));
```
- `require()`: imports a CommonJS module.
- `module.exports`: exports a value from a CommonJS module.

### ES Modules
Use `import` and `export`; configure the project appropriately, commonly with `"type": "module"` in package.json or an `.mjs` file.

### package.json
Stores project metadata, scripts, and dependencies.
- `dependencies`: packages needed by the application at runtime.
- `devDependencies`: packages mainly used during development.
- `npm install package-name`: installs a package.
- `npm uninstall package-name`: removes a package.
- `npm run script-name`: runs a defined script.

### Nodemon
Nodemon is a development utility that restarts a Node.js application when watched files change. It is not required in production.

## 17. Creating a Basic Server with the HTTP Module

Node's built-in `http` module can create an HTTP server.
```js
const http = require("http");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```
- `createServer()`: creates a server and accepts a request listener.
- `req`: incoming request information.
- `res`: response object.
- `writeHead()`: sets status code and headers.
- `end()`: completes the response.
- `listen()`: starts listening on a port.

## 18. Express.js and RESTful APIs

- **Express.js:** a lightweight web framework for Node.js used to build servers and APIs.
- **REST:** an architectural style for designing networked APIs around resources.
- **Endpoint:** a URL path at which an API resource or operation is available.
- **Routing:** deciding how an application responds to a method and URL.

### Basic Express server
```js
const express = require("express");
const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("API is running");
});

app.listen(3000, () => console.log("Server on port 3000"));
```
Install Express with `npm install express`.

### HTTP methods

| Method | Purpose | Typical use |
|---|---|---|
| GET | Read/retrieve | Get all students |
| POST | Create | Add a student |
| PUT | Replace a resource | Replace student details |
| PATCH | Partially update | Change student's email |
| DELETE | Delete | Remove a student |
| HEAD | Get headers only | Check resource metadata |
| OPTIONS | Discover communication options | Check supported methods |

### Express routes
```js
const express = require("express");
const app = express();
app.use(express.json());

let students = [{ id: 1, name: "Aman" }];

app.get("/students", (req, res) => res.json(students));

app.get("/students/:id", (req, res) => {
  const student = students.find(s => s.id === Number(req.params.id));
  if (!student) return res.status(404).json({ message: "Not found" });
  res.json(student);
});

app.post("/students", (req, res) => {
  const student = { id: Date.now(), name: req.body.name };
  students.push(student);
  res.status(201).json(student);
});

app.patch("/students/:id", (req, res) => {
  const student = students.find(s => s.id === Number(req.params.id));
  if (!student) return res.status(404).json({ message: "Not found" });
  if (req.body.name !== undefined) student.name = req.body.name;
  res.json(student);
});

app.delete("/students/:id", (req, res) => {
  const index = students.findIndex(s => s.id === Number(req.params.id));
  if (index === -1) return res.status(404).json({ message: "Not found" });
  students.splice(index, 1);
  res.status(204).end();
});

app.listen(3000);
```
This is an in-memory teaching example; data resets when the server restarts.

### Request data in Express
- `req.params`: route parameters, e.g. `/students/:id`.
- `req.query`: query-string values, e.g. `/students?course=CSE`.
- `req.body`: submitted request body; use middleware such as `express.json()` to parse JSON.
- `res.send()`: sends a response.
- `res.json()`: sends JSON.
- `res.status(code)`: sets HTTP status.

### Common HTTP status codes
- 200 OK: request succeeded.
- 201 Created: resource created.
- 204 No Content: succeeded, no response body.
- 400 Bad Request: invalid request.
- 401 Unauthorized: authentication is missing or invalid.
- 403 Forbidden: request understood, but access is not allowed.
- 404 Not Found: resource does not exist.
- 500 Internal Server Error: unexpected server error.

## 19. Testing APIs with Postman

Postman is a tool for sending HTTP requests and inspecting API responses.

Basic steps:
1. Start the Node/Express server.
2. Open Postman and create an HTTP request.
3. Enter the URL, e.g. `http://localhost:3000/students`.
4. Select method: GET, POST, PUT, PATCH, or DELETE.
5. For POST/PATCH, choose Body → raw → JSON and enter valid JSON.
6. Click Send.
7. Inspect status code, response body, headers, and response time.
8. Save useful requests in a collection and add descriptions/examples for documentation.

**API documentation** explains endpoints, methods, parameters, request bodies, authentication, response formats, and status codes.

---

# Important Differences — Quick Revision

| Concept A | Concept B | Main difference |
|---|---|---|
| `var` | `let` | var is function-scoped; let is block-scoped |
| `let` | `const` | let can be reassigned; const binding cannot |
| `==` | `===` | loose equality vs strict equality |
| `while` | `do...while` | condition first vs body executes at least once |
| `for...of` | `for...in` | iterable values vs enumerable keys |
| Function declaration | Function expression | named declaration vs function assigned as a value |
| Normal function | Arrow function | own/dynamic this vs lexical this |
| `slice()` | `splice()` | returns portion without changing original vs mutates original |
| `map()` | `forEach()` | returns a new array vs returns undefined |
| Spread | Rest | expands values vs collects values |
| Callback | Promise | passed function vs object representing future result |
| Promise | async/await | asynchronous abstraction vs syntax built on Promises |
| Synchronous | Asynchronous | sequential waiting vs later completion |
| Node.js | Express.js | runtime vs framework |
| CommonJS | ES Modules | require/exports vs import/export |
| PUT | PATCH | full replacement vs partial update |
| GET | POST | retrieve vs submit/create |

---

# Important Short-Answer Questions (2–3 Marks)

1. What is JavaScript? Mention any four uses.
2. What is ECMAScript?
3. Differentiate JavaScript and Java.
4. Explain `var`, `let`, and `const`.
5. List primitive data types in JavaScript.
6. What is the difference between `undefined` and `null`?
7. Explain type conversion and type coercion with examples.
8. Differentiate `==` and `===`.
9. What is the ternary operator?
10. Explain `break` and `continue`.
11. What is a function? Explain parameters and arguments.
12. What is scope? Name its common types.
13. Define closure with an example.
14. What is an array? Explain any four array methods.
15. What is an object? How can its properties be accessed?
16. Differentiate `map()`, `filter()`, and `reduce()`.
17. What is an arrow function? State two differences from a normal function.
18. What are template literals?
19. Explain destructuring.
20. Differentiate spread and rest operators.
21. What are classes, constructors, and inheritance?
22. Differentiate named and default exports.
23. What are iterators and generators?
24. Differentiate synchronous and asynchronous programming.
25. What is a callback? What is callback hell?
26. Explain the three states of a Promise.
27. What are `then()`, `catch()`, and `finally()`?
28. Explain async and await.
29. What is AJAX? What is Fetch API?
30. Why should `response.ok` be checked after fetch?
31. What is Node.js? Mention its uses.
32. What is npm? What is package.json?
33. Differentiate built-in, local, and third-party modules.
34. What are CommonJS and ES Modules?
35. What is Nodemon?
36. Explain the Node.js HTTP module.
37. What is Express.js? Why is it used?
38. Define REST API and endpoint.
39. Explain GET, POST, PUT, PATCH, and DELETE.
40. Differentiate `req.params`, `req.query`, and `req.body`.
41. What is middleware? Give an example such as `express.json()`.
42. What is Postman? How is it used to test an API?
43. Explain HTTP status codes 200, 201, 400, 401, 404, and 500.

# Long-Answer Questions (5 Marks)

1. Explain JavaScript data types and variable declarations with examples.
2. Explain operators in JavaScript with suitable examples.
3. Explain conditional statements and loops with programs.
4. Explain function declaration, function expression, arrow function, and scope.
5. Explain arrays and important array methods with examples.
6. Explain objects and methods with a suitable program.
7. Explain ES6 features: template literals, destructuring, spread, rest, and enhanced object literals.
8. Explain classes and inheritance with a program.
9. Explain callbacks, Promises, and async/await with examples.
10. Explain synchronous vs asynchronous execution and the event loop at a high level.
11. Explain error handling using try, catch, finally, and throw.
12. Explain Node.js, npm, modules, and package.json.
13. Create a basic server using Node's HTTP module and explain the code.
14. Explain Express routing and demonstrate CRUD operations.
15. Explain REST API methods and common HTTP status codes.
16. Explain how to test an API using Postman.

# Programming Practice — Must Prepare

1. Print Hello World using JavaScript.
2. Declare variables using let and const and print their values.
3. Check the data type of five different values using typeof.
4. Convert a string containing a number into a number.
5. Check whether a number is even or odd.
6. Find the largest of three numbers.
7. Check whether a year is a leap year.
8. Create a simple calculator using switch.
9. Print numbers from 1 to 10 using a for loop.
10. Find the sum of first n natural numbers.
11. Find the factorial of a number.
12. Print a multiplication table.
13. Check whether a number is prime.
14. Reverse a number.
15. Check whether a string is a palindrome.
16. Write a function to find the square of a number.
17. Write an arrow function to add two numbers.
18. Find the largest element in an array.
19. Find the sum and average of array elements.
20. Reverse an array.
21. Remove duplicate values from an array.
22. Use map() to square every array element.
23. Use filter() to get even numbers from an array.
24. Use reduce() to calculate the sum of an array.
25. Create a student object and display its properties.
26. Create a class Person and a Student subclass.
27. Demonstrate try/catch using a manually thrown error.
28. Create a Promise that resolves after a delay.
29. Use async/await to call an asynchronous function.
30. Fetch JSON data and handle errors.
31. Create and export a function from a module.
32. Create a basic HTTP server using Node.js.
33. Create a basic Express server.
34. Create GET and POST routes in Express.
35. Create CRUD routes for a student resource.

# Output-Based Questions — Solve First, Then Check

### Q1
```js
let x = 5;
console.log(x + "2");
console.log(x - "2");
```
Answer: `52`, then `3`.

### Q2
```js
console.log(5 == "5");
console.log(5 === "5");
```
Answer: `true`, then `false`.

### Q3
```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) continue;
  console.log(i);
}
```
Answer: 1, 2, 4, 5 (each on a new line).

### Q4
```js
const nums = [2, 4, 6];
console.log(nums.map(n => n + 1));
```
Answer: `[3, 5, 7]`.

### Q5
```js
const nums = [1, 2, 3, 4];
console.log(nums.filter(n => n > 2));
```
Answer: `[3, 4]`.

### Q6
```js
console.log([1, 2, 3].reduce((a, b) => a + b, 0));
```
Answer: `6`.

### Q7
```js
function test() {
  let a = 10;
  return a * 2;
}
console.log(test());
```
Answer: `20`.

### Q8
```js
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
```
Answer: A, C, B.

### Q9
```js
const { name } = { name: "Riya", age: 18 };
console.log(name);
```
Answer: `Riya`.

### Q10
```js
function* gen() {
  yield "JS";
  yield "Node";
}
const g = gen();
console.log(g.next().value);
console.log(g.next().done);
```
Answer: `JS`, then `false`.

---

# Model Practice Paper — 50 Marks

> This is a self-practice paper based on the repository syllabus, not an official university paper or a prediction of exact exam questions.

## Section A — Very Short Answers (10 × 1 = 10)
1. Which keyword declares a block-scoped variable that can be reassigned?
2. What is the output of `typeof "Hello"`?
3. Which operator checks strict equality?
4. Which array method creates a new array by transforming elements?
5. Which keyword is used to pause inside an async function?
6. Name the Node.js package manager.
7. Which Express middleware parses incoming JSON request bodies?
8. Which HTTP method is commonly used to retrieve data?
9. What does HTTP status code 404 mean?
10. Which keyword is used to create a generator function?

## Section B — Short Answers (5 × 3 = 15)
1. Differentiate let and const with examples.
2. Explain map(), filter(), and reduce().
3. Explain Promise states and methods.
4. Differentiate CommonJS and ES Modules.
5. Explain req.params, req.query, and req.body.

## Section C — Long Answers / Programs (5 × 5 = 25)
1. Write a program to find the largest of three numbers and explain the conditional statements used.
2. Explain functions and arrow functions with suitable examples. Also explain scope.
3. Explain spread, rest, destructuring, and template literals with examples.
4. Create a Promise and demonstrate handling it using async/await and try/catch.
5. Create a basic Express API with GET and POST routes for a student resource. Explain the request and response objects.

### Section A Answer Key
1. let
2. string
3. ===
4. map()
5. await
6. npm
7. express.json()
8. GET
9. Not Found
10. function*

---

# Final Revision Checklist

- [ ] Revise all definitions and differences.
- [ ] Practise if/else, switch, loops, and functions without looking at notes.
- [ ] Practise arrays, objects, map, filter, and reduce.
- [ ] Revise ES6 features and class inheritance.
- [ ] Understand callbacks, Promises, async/await, and fetch error handling.
- [ ] Revise Node.js, npm, modules, and HTTP server structure.
- [ ] Practise Express routes, CRUD methods, and status codes.
- [ ] Test at least one GET and one POST request in Postman.
- [ ] Solve the model paper in exam conditions.
- [ ] Recheck topics included/excluded by your faculty.

**Exam tip:** For a 5-mark programming question, write the aim/logic briefly, give correctly indented code, and show sample output. Never memorise code without understanding what each line does.


---

## How to use this guide

1. Read each concept and definition.
2. Type every code/command example yourself and check its output.
3. Attempt every question before checking notes.
4. Practise the relevant assignment files in the parent subject folder; do not skip teacher-assigned work.
5. Ask for a viva round after finishing each unit.

**Scope reminder:** This guide reflects the repository's current preparation document. Where it differs from the latest faculty instructions, follow the faculty's confirmed exam scope. Topics explicitly excluded by your teacher should be treated as out of scope for that exam.
