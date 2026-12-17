# HTML, CSS & Browser JavaScript — Complete Practical Question Bank

This question bank follows the Semester 1 frontend syllabus and the repository's HTML/CSS assignment folders. It supplements \`COMPLETE_EXAM_NOTES.md\`; it does not replace the original task sheets or faculty instructions.

## A. HTML viva questions

1. What is HTML? Expand HTML.
2. Is HTML a programming language? Why?
3. What is the purpose of <!DOCTYPE html>?
4. Differentiate tag, element and attribute.
5. What is the role of head and body?
6. What is the difference between title and h1?
7. Differentiate block and inline elements.
8. What is the use of div and span?
9. Differentiate id and class.
10. What is an anchor tag? What does href do?
11. Why is alt important in an image?
12. Differentiate ordered and unordered lists.
13. Name the main tags used to create a table.
14. What are rowspan and colspan?
15. What is a form? Explain action and method.
16. Differentiate GET and POST.
17. What is the purpose of label and name attributes?
18. Differentiate radio buttons and checkboxes.
19. What are semantic elements? Give examples.
20. What is an iframe?
21. How do you add audio and video in HTML?
22. What are HTML entities?
23. What is the viewport meta tag?
24. What is the difference between HTML and CSS?

## B. CSS viva questions

1. What is CSS? Expand CSS.
2. Explain inline, internal and external CSS.
3. What is a selector?
4. Differentiate element, class and ID selectors.
5. What is a universal selector?
6. What is the CSS box model?
7. Explain content, padding, border and margin.
8. Differentiate margin and padding.
9. What does box-sizing: border-box do?
10. What is specificity?
11. What is inheritance in CSS?
12. What is the difference between display: block, inline and inline-block?
13. Explain static, relative, absolute and fixed positioning.
14. What is Flexbox? Explain main axis and cross axis.
15. What do justify-content and align-items do?
16. What is CSS Grid?
17. Differentiate Flexbox and Grid.
18. What is a media query?
19. What is responsive web design?
20. What are pseudo-classes? Give examples.
21. What is the difference between px, %, em and rem?
22. What is z-index?
23. How do you center a div horizontally and vertically?
24. What is the purpose of :hover?

## C. Browser JavaScript / DOM viva questions

1. What is JavaScript?
2. What is the difference between let, const and var?
3. What are primitive data types?
4. Differentiate == and ===.
5. What is a function?
6. Differentiate parameter and argument.
7. What is an array? What is an object?
8. What is the DOM?
9. What does document.getElementById() return?
10. Differentiate innerHTML, innerText and textContent.
11. What is an event?
12. What is addEventListener()?
13. What is the submit event?
14. Why is preventDefault() used in a form?
15. What is localStorage? How is it different from sessionStorage?
16. What does JSON.stringify() do?
17. What does JSON.parse() do?
18. What is Fetch API?
19. What is a Promise?
20. What do async and await mean?
21. Why should fetch code handle errors?
22. What is the difference between querySelector and querySelectorAll?

## D. HTML practical programs

### Task 1 — Basic page
Create a valid HTML5 page with title, h1, two paragraphs, horizontal line and line break.

### Task 2 — Formatting
Create a page demonstrating bold, strong, italic, emphasis, underline, mark, small, deleted, inserted, subscript and superscript text.

### Task 3 — Links
Create internal navigation links to About, Courses and Contact sections. Add one external link.

### Task 4 — Images
Display three images with meaningful alt text and set width/height.

### Task 5 — Lists
Create an ordered list of daily tasks, an unordered list of skills and a description list of HTML/CSS/JS definitions.

### Task 6 — Table
Create a student marks table with caption, header row, at least four students, and a merged header using colspan.

### Task 7 — Form
Create a registration form with name, email, password, date, number, radio buttons, checkboxes, select, textarea, submit and reset buttons. Add labels and required validation.

### Task 8 — Semantic layout
Build a page using header, nav, main, section, article, aside and footer.

### Task 9 — Iframe
Embed a permitted external page or a local page using iframe; provide a title attribute.

### Task 10 — Media
Add audio and video controls using local media files. Provide fallback text.

## E. CSS practical programs

### Task 11 — Selectors
Create one page and style it using element, class, ID, universal, grouping and descendant selectors.

### Task 12 — Colors and typography
Apply background colors, text colors, font family, font size, font weight, line height and text alignment.

### Task 13 — Box model
Create three cards with different margin, padding and border values. Add a visible border and explain the final dimensions.

### Task 14 — Positioning
Demonstrate static, relative, absolute and fixed positioning in separate labelled examples.

### Task 15 — Flexbox navigation
Create a responsive navigation bar using display:flex, justify-content, align-items and gap.

### Task 16 — Flexbox cards
Create a row of three cards that wraps on smaller screens.

### Task 17 — CSS Grid
Create a 3-column product gallery using grid-template-columns and gap.

### Task 18 — Responsive page
Use a media query to change layout for a narrow screen.

### Task 19 — Hover effects
Create buttons and cards with :hover and :focus styles.

### Task 20 — Mini website
Build a responsive portfolio with navbar, hero, about, skills, projects and contact sections.

## F. Browser JavaScript practical programs

### Task 21 — Button click
Create a button. On click, show an alert and change a paragraph's text.

### Task 22 — DOM selection
Select an element by id, class and CSS selector. Change text, style and class.

### Task 23 — Counter
Create increment, decrement and reset buttons. Display the updated count.

### Task 24 — Form validation
Read name and email fields, prevent empty submission and display a message beside the form.

### Task 25 — Live character count
Count characters while the user types in a textarea.

### Task 26 — Dynamic list
Take text from an input, create a new li element and append it to a ul when a button is clicked.

### Task 27 — Student cards
Store student objects in an array and generate a card for each student using createElement or template strings.

### Task 28 — Theme toggle
Toggle a dark/light class on the body when a button is clicked.

### Task 29 — localStorage
Save a form value in localStorage and restore it after page refresh.

### Task 30 — sessionStorage
Save a temporary value in sessionStorage and display it after reload in the same tab.

### Task 31 — JSON
Convert an object to JSON text with JSON.stringify(), then convert it back using JSON.parse().

### Task 32 — Fetch API
Fetch a list of posts/users from a practice API, parse JSON and display selected fields. Include loading and error messages.

### Task 33 — Search/filter
Filter an array of student objects by name and render matching cards.

### Task 34 — To-do list
Add tasks, mark them completed, delete them and save the list in localStorage.

## G. Output / code-reading questions

### Q1
\`\`\`html
<p id="demo">Before</p>
<script>
document.getElementById("demo").textContent = "After";
</script>
\`\`\`
Question: What text appears on the page?

### Q2
\`\`\`css
.card { padding: 20px; border: 2px solid black; margin: 10px; }
\`\`\`
Question: Identify the padding, border and margin.

### Q3
\`\`\`css
.container { display: flex; justify-content: center; align-items: center; }
\`\`\`
Question: What layout behaviour is being applied?

### Q4
\`\`\`js
let count = 0;
count++;
count += 2;
console.log(count);
\`\`\`
Question: Predict the output.

### Q5
\`\`\`js
const student = { name: "Aman", marks: 80 };
console.log(student.name);
student.marks = 90;
console.log(student.marks);
\`\`\`
Question: Predict both outputs and explain why a const object property can be changed.

### Q6
\`\`\`js
const nums = [1, 2, 3];
console.log(nums.map(n => n * 2));
console.log(nums.filter(n => n > 1));
\`\`\`
Question: Predict both arrays.

### Q7
\`\`\`js
document.querySelector("button").addEventListener("click", function () {
  document.querySelector("p").textContent = "Clicked";
});
\`\`\`
Question: When does the paragraph change?

### Q8
\`\`\`js
const data = { name: "Riya", age: 19 };
const text = JSON.stringify(data);
console.log(typeof text);
\`\`\`
Question: What type is printed?

## H. Integrated practical exam tasks

1. Build a student registration page using semantic HTML, CSS and client-side validation.
2. Build a responsive college timetable using a table.
3. Build a product card grid using CSS Grid and a responsive media query.
4. Build a student profile page with image, list of skills and contact links.
5. Build a marks calculator that reads inputs and displays total, average and grade.
6. Build a simple to-do app using DOM events and localStorage.
7. Build a student directory from an array of objects with a search input.
8. Build an API data viewer with loading, success and error states.

## I. Original assignment coverage checklist

- [ ] Complete all numbered HTML assignment sheets in \`HTML/00.assignments/\`.
- [ ] Complete image, formatting, style attribute, linking, table and list assignments.
- [ ] Complete CSS selector, color, box-model, typography, links and icons tasks.
- [ ] Review the Kidz World and other UI recreation tasks if assigned.
- [ ] Complete the two general frontend assignment sheets.
- [ ] Practise all HTML viva questions in \`HTML/VIVA_PREPARATION.md\`.
- [ ] Practise all tasks in this question bank in a browser.

**Exam scope:** The current frontend syllabus includes HTML, CSS, browser JavaScript, DOM, events, Fetch API, basic error handling and Git/final project overview. Treat Node.js, Express and backend REST API implementation as outside this frontend practical unless faculty specifically includes them.
