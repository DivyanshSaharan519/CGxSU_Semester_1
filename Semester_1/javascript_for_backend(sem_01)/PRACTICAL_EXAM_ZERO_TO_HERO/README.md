# START HERE — Complete Preparation Pack

**Read this first:** [COMPLETE_EXAM_NOTES.md](./COMPLETE_EXAM_NOTES.md). This contains the detailed subject preparation notes, including definitions, explanations, examples, question banks, output-tracing questions, programming/command practice and a model paper where provided.

**Preparation order:** 1) Study the complete notes unit by unit. 2) Write every listed program/command yourself. 3) Solve the question bank and model paper without looking at answers. 4) Complete the original assignments listed below. 5) Revise viva questions and the checklist.

---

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


---

## Existing repository assignments — do not ignore

This repository already contains **20 assignment/task Markdown files** for this subject. Complete the relevant ones after learning the matching topic. The links below point to the original class material; this guide does not replace it.

- [Assignment.md](../sem_01/00.Introduction_to_JavaScript/Assignment.md)
- [Assignment.md](../sem_01/01.Variables_And_Data_Types/Assignment.md)
- [Assignment.md](../sem_01/02.Operators/Assignment.md)
- [Assignment.md](../sem_01/03.Control_Structures_Conditionals/Assignment.md)
- [Assignement.md](../sem_01/04.Control_Structures_Loop/Assignement.md)
- [01. Assignment_on_functions.md](../sem_01/05.functions_and_scope/01.%20Assignment_on_functions.md)
- [02. Assignment_on_scopes.md](../sem_01/05.functions_and_scope/02.%20Assignment_on_scopes.md)
- [01. Assignment_on_arrays.md](../sem_01/06.array_and_objects/01.%20Assignment_on_arrays.md)
- [02. Assignment_on_array_methods.md](../sem_01/06.array_and_objects/02.%20Assignment_on_array_methods.md)
- [03. Assignement_on_objects.md](../sem_01/06.array_and_objects/03.%20Assignement_on_objects.md)
- [04. Assignment_on_object_reference_type.md](../sem_01/06.array_and_objects/04.%20Assignment_on_object_reference_type.md)
- [05. Assignment_On_Object,_References_&_Data_Handling_in_JS.md](../sem_01/06.array_and_objects/05.%20Assignment_On_Object%2C_References_%26_Data_Handling_in_JS.md)
- [01. Assignment - Error_Handling_&_Debugging_in_JS.md](../sem_01/07.error_handling_and_debugging/01.%20Assignment%20-%20Error_Handling_%26_Debugging_in_JS.md)
- [02.destructuring_assignment.md](../sem_01/10.major_es6_features/02.destructuring_assignment.md)
- [01.md](../sem_02/00.assignment/01.md)
- [02.md](../sem_02/00.assignment/02.md)
- [03.ArrayMethods.md](../sem_02/00.assignment/03.ArrayMethods.md)
- [04.StringMethods.md](../sem_02/00.assignment/04.StringMethods.md)
- [05.objectMethods.md](../sem_02/00.assignment/05.objectMethods.md)
- [06.async_concepts.md](../sem_02/00.assignment/06.async_concepts.md)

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
