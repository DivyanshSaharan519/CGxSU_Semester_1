<!-- Complete subject notes copied from the repository's existing end-semester preparation guide. Preserve source coverage; use faculty's latest scope as final authority. -->

# HTML & CSS — End-Semester Exam Preparation

> Based on \`00.syllabus.md\` in this folder. Covers Units 1–5: HTML, CSS, browser JavaScript/DOM, Fetch API, Git/GitHub collaboration, and final project workflow. Practice material only; not an official exam paper.

# PART A — HTML

## 1. Web Development

Web development is the process of creating websites and web applications.

| Front-end | Back-end |
|---|---|
| Part users see and interact with | Works behind the scenes |
| Runs mainly in browser | Runs on server |
| HTML, CSS, JavaScript | Server languages, databases, APIs |
| Handles layout and interaction | Handles logic and data |

HTML provides structure, CSS provides presentation, and JavaScript adds behaviour.

## 2. HTML and Basic Document Structure

**HTML (HyperText Markup Language)** is the standard markup language for structuring web content. It is a markup language, not a programming language.

\`\`\`html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Page</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>Welcome to my website.</p>
</body>
</html>
\`\`\`

- \`<!DOCTYPE html>\`: declares HTML5.
- \`<html>\`: root element.
- \`<head>\`: metadata and linked resources.
- \`<meta charset="UTF-8">\`: character encoding.
- viewport meta: helps adapt to device width.
- \`<title>\`: browser tab title.
- \`<body>\`: visible content.

## 3. Tags, Elements and Attributes

- **Tag:** markup enclosed in angle brackets, e.g. \`<p>\`.
- **Element:** opening tag + content + closing tag, e.g. \`<p>Hello</p>\`.
- **Attribute:** extra information in an opening tag, e.g. \`href\`.

\`\`\`html
<a href="https://example.com" target="_blank">Visit</a>
<img src="photo.jpg" alt="Mountain view">
\`\`\`

Common attributes: \`id\`, \`class\`, \`style\`, \`href\`, \`src\`, \`alt\`, \`target\`, \`name\`, \`value\`, \`placeholder\`, \`required\`.

Paired elements have opening and closing tags, e.g. \`<p>Text</p>\`. Void elements do not have closing tags, e.g. \`<img>\`, \`<br>\`, \`<hr>\`, \`<input>\`, \`<meta>\`, \`<link>\`.

## 4. Headings, Paragraphs and Formatting

\`\`\`html
<h1>Main Heading</h1>
<h2>Subheading</h2>
<p>This is a paragraph.</p>
<br>
<hr>
<p><strong>Important</strong> and <em>emphasized</em> text.</p>
<p>H<sub>2</sub>O and x<sup>2</sup></p>
\`\`\`

- Headings: \`<h1>\` to \`<h6>\`.
- \`<p>\`: paragraph; \`<br>\`: line break; \`<hr>\`: thematic break.
- \`<strong>\`: strong importance; \`<b>\`: stylistic bold.
- \`<em>\`: emphasis; \`<i>\`: stylistic alternate voice.
- \`<mark>\`: highlight; \`<small>\`: side comments.
- \`<del>\` and \`<ins>\`: deleted and inserted text.
- \`<sub>\` and \`<sup>\`: subscript and superscript.
- \`<code>\`: inline code.

## 5. Links and Images

\`\`\`html
<a href="https://example.com">Open website</a>
<a href="about.html">About page</a>
<a href="#contact">Go to contact</a>
<a href="mailto:hello@example.com">Send email</a>

<img src="campus.jpg" alt="University campus" width="400">
\`\`\`

- Absolute URL: complete address including protocol/domain.
- Relative URL: path relative to current page.
- \`target="_blank"\`: opens a new browsing context; consider \`rel="noopener noreferrer"\` for external links.
- Image \`src\`: image location; \`alt\`: text alternative; width/height: dimensions.
- Use empty alt (\`alt=""\`) for decorative images.

## 6. Lists

\`\`\`html
<ul><li>HTML</li><li>CSS</li></ul>

<ol><li>Plan</li><li>Design</li></ol>

<dl><dt>HTML</dt><dd>Structures web content.</dd></dl>
\`\`\`

- \`ul\`: unordered/bulleted list.
- \`ol\`: ordered/numbered list.
- \`li\`: list item.
- \`dl\`: description list; \`dt\`: term; \`dd\`: description.

## 7. Tables

\`\`\`html
<table>
  <caption>Student Marks</caption>
  <thead><tr><th>Name</th><th>Marks</th></tr></thead>
  <tbody>
    <tr><td>Aman</td><td>85</td></tr>
    <tr><td>Riya</td><td>92</td></tr>
  </tbody>
</table>
\`\`\`

- \`table\`: table; \`tr\`: row; \`th\`: header cell; \`td\`: data cell.
- \`caption\`: table title; \`thead\`, \`tbody\`, \`tfoot\`: table sections.
- \`colspan\`: spans columns; \`rowspan\`: spans rows.

## 8. Block and Inline Elements

Block elements generally start on a new line and take available width by default: \`div\`, \`p\`, \`h1\`, \`section\`.

Inline elements generally flow within a line and take needed space: \`span\`, \`a\`, \`strong\`, \`em\`.

| Block | Inline |
|---|---|
| Starts on new line by default | Flows within text |
| Usually fills available width | Usually takes content width |
| div, p, section | span, a, em |

CSS can change display behaviour.

## 9. Iframes, Semantic Elements and Entities

An iframe embeds another webpage/document:

\`\`\`html
<iframe src="https://example.com" title="Example website" width="600" height="400"></iframe>
\`\`\`

Semantic elements:
- \`header\`: introductory/header content.
- \`nav\`: navigation links.
- \`main\`: dominant page content.
- \`section\`: thematic section.
- \`article\`: self-contained composition.
- \`aside\`: related/sidebar content.
- \`footer\`: footer information.

Benefits: clearer structure, accessibility, assistive-technology navigation, and easier maintenance.

Entities:

| Entity | Display |
|---|---|
| \`&lt;\` | < |
| \`&gt;\` | > |
| \`&amp;\` | & |
| \`&quot;\` | " |
| \`&nbsp;\` | non-breaking space |
| \`&copy;\` | © |
| \`&reg;\` | ® |

## 10. Forms

\`\`\`html
<form action="/submit" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>
  <button type="submit">Submit</button>
</form>
\`\`\`

Input types: \`text\`, \`password\`, \`email\`, \`number\`, \`radio\`, \`checkbox\`, \`date\`, \`time\`, \`file\`, \`submit\`, \`reset\`, \`button\`.

Other elements: \`label\` (accessible label), \`textarea\` (multi-line input), \`select\` and \`option\` (drop-down), \`button\`, \`fieldset\` and \`legend\` (group controls).

### GET vs POST

| GET | POST |
|---|---|
| Data in URL query parameters | Data in request body |
| Suitable for retrieval/search | Suitable for submitting data/changes |
| URL can be bookmarked/shared | Data not in URL by default |
| Avoid for sensitive data | Still requires HTTPS and server-side protection |

Validation attributes: \`required\`, \`min\`, \`max\`, \`minlength\`, \`maxlength\`, \`pattern\`. Client-side validation does not replace server-side validation.

## 11. Audio and Video

\`\`\`html
<audio controls><source src="audio.mp3" type="audio/mpeg"></audio>

<video controls width="500">
  <source src="video.mp4" type="video/mp4">
</video>
\`\`\`

- \`controls\`: playback controls.
- \`autoplay\`: requests automatic playback; browsers may restrict it.
- \`muted\`: starts muted.
- \`loop\`: repeats playback.
- \`poster\`: video preview image.

---

# PART B — CSS

## 12. CSS and Syntax

**CSS (Cascading Style Sheets)** controls the appearance and layout of HTML documents: colours, fonts, spacing, borders, positioning, and responsive layouts.

\`\`\`css
selector {
  property: value;
}
p { color: blue; font-size: 18px; }
\`\`\`

## 13. Three Ways to Apply CSS

Inline: \`<p style="color:red">Hello</p>\`

Internal:
\`\`\`html
<style>p { color: blue; }</style>
\`\`\`

External:
\`\`\`html
<link rel="stylesheet" href="style.css">
\`\`\`

| Inline | Internal | External |
|---|---|---|
| In style attribute | In style element | Separate .css file |
| Often one element | Usually one page | Can style many pages |
| Harder to maintain at scale | Page-specific | Best for maintainable projects |

## 14. Selectors

| Selector | Example | Selects |
|---|---|---|
| Element | \`p\` | All p elements |
| Class | \`.card\` | Elements with class card |
| ID | \`#header\` | Element with id header |
| Universal | \`*\` | All elements |
| Group | \`h1, p\` | Both h1 and p |
| Descendant | \`.box p\` | p inside .box |
| Child | \`.box > p\` | Direct child p |
| Attribute | \`input[type="text"]\` | Matching input |
| Pseudo-class | \`a:hover\` | Link while hovered |
| Pseudo-element | \`p::first-letter\` | First letter of p |

Pseudo-classes: \`:hover\`, \`:focus\`, \`:active\`, \`:first-child\`, \`:nth-child()\`, \`:checked\`.

Pseudo-elements: \`::before\`, \`::after\`, \`::first-letter\`, \`::first-line\`, \`::selection\`.

## 15. Cascade, Specificity and Inheritance

CSS is cascading because multiple rules can apply to an element.

Simplified specificity order:
1. Inline style.
2. ID selector.
3. Class, attribute, and pseudo-class selectors.
4. Element and pseudo-element selectors.

When specificity is equal, later applicable rules generally win. Origin, importance, cascade layers, and inheritance also affect the result.

Inheritance: \`color\` and \`font-family\` are commonly inherited. \`margin\`, \`padding\`, and \`border\` are not inherited by default.

## 16. Colors, Backgrounds and Text

\`\`\`css
body {
  color: #222222;
  background-color: #f4f4f4;
  font-family: Arial, sans-serif;
  font-size: 16px;
  line-height: 1.5;
}
h1 {
  text-align: center;
  text-decoration: underline;
  text-transform: uppercase;
}
\`\`\`

Color formats: named (\`red\`), HEX (\`#ff0000\`), RGB (\`rgb(255,0,0)\`), RGBA (\`rgba(255,0,0,0.5)\`), HSL (\`hsl(0,100%,50%)\`).

Background properties: \`background-color\`, \`background-image\`, \`background-repeat\`, \`background-position\`, \`background-size\`.

Text properties: \`color\`, \`text-align\`, \`text-decoration\`, \`text-transform\`, \`text-shadow\`, \`line-height\`, \`letter-spacing\`.

## 17. CSS Box Model

Every element is a rectangular box:
1. Content — text/image area.
2. Padding — space around content, inside border.
3. Border — surrounds padding and content.
4. Margin — space outside border.

\`\`\`css
.card {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 10px;
  box-sizing: border-box;
}
\`\`\`

- \`content-box\` (default): declared width applies to content only.
- \`border-box\`: declared width includes content, padding, and border.
- Margin is outside border; padding is inside border.

## 18. Display and Positioning

Display values:
- \`block\`: new line and usually fills available width.
- \`inline\`: flows within text.
- \`inline-block\`: inline flow but accepts width/height.
- \`none\`: removes element from layout.
- \`flex\`: flex layout.
- \`grid\`: grid layout.

Position values:

| Value | Meaning |
|---|---|
| static | Normal document flow; default |
| relative | Offset relative to normal position |
| absolute | Removed from normal flow; positioned relative to nearest positioned ancestor |
| fixed | Positioned relative to viewport |
| sticky | Normal until scroll threshold, then sticks within scroll container |

\`\`\`css
.parent { position: relative; }
.child { position: absolute; top: 10px; right: 10px; }
\`\`\`

Related properties: \`top\`, \`right\`, \`bottom\`, \`left\`, \`z-index\`.

## 19. Flexbox

Flexbox is a one-dimensional layout system for arranging items in a row or column.

\`\`\`css
.container {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}
\`\`\`

Container properties:
- \`flex-direction\`: row, row-reverse, column, column-reverse.
- \`justify-content\`: alignment along main axis.
- \`align-items\`: alignment along cross axis.
- \`flex-wrap\`: wrap/no-wrap.
- \`gap\`: spacing between items.

Item properties: \`flex-grow\`, \`flex-shrink\`, \`flex-basis\`, \`align-self\`, \`order\`.

## 20. CSS Grid

Grid is a two-dimensional layout system working with rows and columns.

\`\`\`css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
\`\`\`

Properties: \`grid-template-columns\`, \`grid-template-rows\`, \`gap\`, \`grid-column\`, \`grid-row\`, \`fr\`, \`repeat()\`, \`minmax()\`.

| Flexbox | Grid |
|---|---|
| One-dimensional | Two-dimensional |
| Row or column at a time | Rows and columns together |
| Navigation and aligned components | Page layouts and card grids |

## 21. Responsive Design, Media Queries and Variables

Responsive design makes a page adapt to screen sizes.

\`\`\`html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
\`\`\`

\`\`\`css
.container { display: grid; grid-template-columns: repeat(3, 1fr); }

@media (max-width: 768px) {
  .container { grid-template-columns: 1fr; }
}
\`\`\`

- \`@media\`: applies styles when a condition matches.
- \`max-width\`: at or below a viewport width.
- \`min-width\`: at or above a viewport width.

CSS variables:
\`\`\`css
:root {
  --primary: #2563eb;
  --spacing: 16px;
}
button {
  background: var(--primary);
  padding: var(--spacing);
}
\`\`\`
Define with \`--name\` and use with \`var(--name)\`.

---

# PART C — JAVASCRIPT IN THE BROWSER

## 22. JavaScript Basics

JavaScript adds behaviour and interactivity to web pages. In a browser it responds to events, validates forms, updates HTML/CSS, and communicates with servers.

External JS:
\`\`\`html
<script src="script.js" defer></script>
\`\`\`
\`defer\` downloads while HTML is parsed and runs after parsing completes.

Variables:
\`\`\`javascript
let age = 17;
const name = "Aman";
var oldStyle = true;
\`\`\`

- \`let\`: block-scoped and reassignable.
- \`const\`: block-scoped binding that cannot be reassigned.
- \`var\`: function-scoped (or global-scoped) older declaration.

Primitive types: string, number, boolean, undefined, null, bigint, symbol. Objects include arrays and functions.

## 23. Operators, Conditions, Loops and Functions

Operators: arithmetic (\`+\`, \`-\`, \`*\`, \`/\`, \`%\`), comparison (\`===\`, \`!==\`, \`>\`, \`<\`), logical (\`&&\`, \`||\`, \`!\`), assignment (\`=\`, \`+=\`).

\`\`\`javascript
const marks = 75;
if (marks >= 90) {
  console.log("A");
} else if (marks >= 60) {
  console.log("B");
} else {
  console.log("Needs practice");
}

for (let i = 1; i <= 5; i++) console.log(i);

function add(a, b) { return a + b; }
console.log(add(4, 6));
\`\`\`

- \`for\`, \`while\`, \`do...while\`: repeat statements.
- Function: reusable block of code.
- Parameters: names in function definition.
- Arguments: values passed during a call.
- \`return\`: sends a value back and ends function execution.
- Prefer \`===\` over \`==\`; strict equality avoids type coercion.

## 24. Arrays, Objects and ES6+

\`\`\`javascript
const fruits = ["Apple", "Mango"];
fruits.push("Banana");
console.log(fruits[0]);

const student = { name: "Riya", marks: 90 };
console.log(student.name);
\`\`\`

- Array: ordered collection accessed by zero-based index.
- Object: collection of key-value properties.
- Array methods: \`push()\`, \`pop()\`, \`shift()\`, \`unshift()\`, \`includes()\`, \`indexOf()\`, \`slice()\`, \`splice()\`, \`map()\`, \`filter()\`, \`forEach()\`.

ES6+ features: \`let\`, \`const\`, arrow functions (\`const add = (a,b) => a+b\`), template literals, destructuring, spread syntax (\`[...fruits]\`), default parameters, and modules (\`import\`/\`export\`).

## 25. DOM (Document Object Model)

DOM represents an HTML document as a tree of objects/nodes. JavaScript can read and change content, structure, and styles.

Selecting elements:
\`\`\`javascript
document.getElementById("title");
document.getElementsByClassName("card");
document.getElementsByTagName("p");
document.querySelector(".card");
document.querySelectorAll("p");
\`\`\`

- \`getElementById()\`: element with matching ID.
- \`querySelector()\`: first element matching CSS selector.
- \`querySelectorAll()\`: static NodeList of all matches.
- \`getElementsByClassName()\`: live HTMLCollection matching a class.

Changing content:
\`\`\`javascript
const heading = document.getElementById("title");
heading.textContent = "Welcome";
heading.setAttribute("title", "Main heading");
heading.style.color = "blue";
\`\`\`

- \`textContent\`: reads/writes text.
- \`innerHTML\`: reads/writes HTML markup; do not insert untrusted content.
- \`setAttribute()\`, \`getAttribute()\`: work with attributes.
- \`classList.add()\`, \`remove()\`, \`toggle()\`, \`contains()\`: manage CSS classes.

Creating/removing:
\`\`\`javascript
const item = document.createElement("li");
item.textContent = "New item";
document.querySelector("ul").appendChild(item);
item.remove();
\`\`\`

## 26. Events and Form Handling

An event is an action recognized by browser: click, key press, input change, form submission, etc.

\`\`\`javascript
document.getElementById("btn").addEventListener("click", function () {
  document.getElementById("message").textContent = "Button clicked!";
});
\`\`\`

Common events: \`click\`, \`submit\`, \`input\`, \`change\`, \`keydown\`, \`keyup\`, \`mouseover\`, \`DOMContentLoaded\`.

- Event listener receives event object; \`event.target\` identifies target.
- \`event.preventDefault()\` stops default action, e.g. normal form submission.

\`\`\`javascript
const form = document.querySelector("#signup");
form.addEventListener("submit", function (event) {
  event.preventDefault();
  const email = document.querySelector("#email").value.trim();
  if (email === "") {
    alert("Email is required");
    return;
  }
  console.log("Form is valid");
});
\`\`\`

\`.value\` gets input value; \`.trim()\` removes whitespace from both ends. Client-side validation does not replace server-side validation.

## 27. Fetch API, Promises and Error Handling

Fetch makes HTTP requests and returns a Promise.

\`\`\`javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then(response => {
    if (!response.ok) throw new Error("HTTP error: " + response.status);
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error("Request failed:", error));
\`\`\`

- \`fetch(url)\`: starts request and returns Promise.
- \`response.ok\`: true for HTTP status 200–299.
- \`response.json()\`: parses JSON body and returns Promise.
- \`.then()\`: handles fulfilled Promise.
- \`.catch()\`: handles rejected Promise/errors.
- Fetch does not reject solely because server returns 404; check \`response.ok\`.

Async/await:
\`\`\`javascript
async function loadUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!response.ok) throw new Error("HTTP status " + response.status);
    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error(error);
  }
}
loadUsers();
\`\`\`

Error handling:
\`\`\`javascript
try {
  const result = riskyOperation();
  console.log(result);
} catch (error) {
  console.error(error.message);
} finally {
  console.log("This runs whether an error occurred or not");
}
\`\`\`

- \`try\`: code that may throw.
- \`catch\`: handles thrown error.
- \`finally\`: runs after try/catch regardless.
- \`throw\`: creates/throws an error.

---

# PART D — GIT, GITHUB AND FINAL PROJECT

## 28. Git and GitHub Basics

- **Git:** distributed version control system that tracks changes.
- **GitHub:** online platform for hosting Git repositories and collaboration.

Basic commands:
\`\`\`bash
git init
git clone URL
git status
git add .
git commit -m "message"
git push
git pull
\`\`\`

Workflow: edit files → stage with \`git add\` → commit with \`git commit\` → push with \`git push\`.

## 29. Collaboration and Project Best Practices

- Repository: project hosted on GitHub.
- Commit: saved snapshot of staged changes.
- Branch: separate line of development.
- Pull Request: proposal to review/integrate changes.
- Issue: tracks bugs, tasks, feature requests.
- README: explains project and usage.

Best practices: meaningful commit messages; updated README; branches for separate tasks; review changes; never commit passwords/API keys.

Project workflow:
1. Identify problem and target users.
2. List features and requirements.
3. Sketch page structure/wireframe.
4. Build semantic HTML.
5. Apply CSS and responsive layouts.
6. Add JavaScript interactions.
7. Test links, forms, layout, and browser behaviour.
8. Check accessibility and fix errors.
9. Document project in README.
10. Present the working project and explain features.

Front-end best practices: semantic HTML; separate CSS/JS files when practical; meaningful names; avoid duplicated code; responsive layouts; form labels and image alt text; keyboard accessibility and colour contrast; test multiple viewport sizes; avoid inserting untrusted strings using \`innerHTML\`.

---

# IMPORTANT DIFFERENCES — QUICK REVISION

| Topic A | Topic B | Difference |
|---|---|---|
| HTML | CSS | Structure/content vs presentation/layout |
| HTML | JavaScript | Markup structure vs programming/behaviour |
| Tag | Element | Markup token vs complete HTML unit |
| Class | ID | Reusable group vs unique identifier |
| \`ol\` | \`ul\` | Ordered vs unordered list |
| \`div\` | \`span\` | Generic block vs generic inline container |
| Block | Inline | New-line tendency vs inline flow |
| Semantic | Non-semantic | Meaningful role vs generic container |
| GET | POST | Query parameters vs request body |
| Inline CSS | External CSS | In-element style vs separate stylesheet |
| Class selector | ID selector | \`.name\` vs \`#name\` |
| Margin | Padding | Outside border vs inside border |
| Content-box | Border-box | Width excludes vs includes padding and border |
| Relative | Absolute | Offset from normal position vs positioned ancestor |
| Fixed | Sticky | Viewport-positioned vs sticks after scroll threshold |
| Flexbox | Grid | One-dimensional vs two-dimensional |
| \`display:none\` | \`visibility:hidden\` | Removed from layout vs hidden but space retained |
| \`querySelector\` | \`querySelectorAll\` | First match vs all matches |
| \`textContent\` | \`innerHTML\` | Text only vs HTML markup |
| \`==\` | \`===\` | Loose vs strict equality |
| \`let\` | \`const\` | Reassignable vs non-reassignable binding |
| \`forEach\` | \`map\` | Iterates for side effects vs returns transformed array |
| \`fetch\` | \`response.json()\` | Sends request vs parses response body |
| \`then/catch\` | \`async/await\` | Promise chaining vs async syntax |

# SHORT-ANSWER QUESTIONS (2–3 MARKS)

## HTML
1. Define HTML.
2. Explain basic HTML document structure.
3. Differentiate tags, elements, and attributes.
4. What is DOCTYPE?
5. What are void elements? Give examples.
6. Explain heading and paragraph tags.
7. Differentiate absolute and relative URLs.
8. Purpose of alt attribute?
9. Differentiate ordered and unordered lists.
10. Explain table, tr, th, and td.
11. Differentiate block and inline elements.
12. What are semantic elements? Give examples.
13. What is an iframe?
14. What are HTML entities?
15. Purpose of label tag?
16. Name five input types.
17. Differentiate GET and POST.
18. Explain audio and video elements.

## CSS
19. Define CSS and write syntax.
20. Explain three ways of applying CSS.
21. What are selectors? Name types.
22. Differentiate class and ID selectors.
23. What is specificity?
24. Explain inheritance.
25. Explain box model.
26. Differentiate margin and padding.
27. Explain display property.
28. Describe five position values.
29. What is z-index?
30. What is Flexbox?
31. What is CSS Grid?
32. Differentiate Flexbox and Grid.
33. What is responsive web design?
34. What is a media query?
35. What are CSS variables?

## Browser JavaScript and Project
36. What is JavaScript?
37. What is DOM?
38. What is an event listener?
39. Differentiate textContent and innerHTML.
40. What is preventDefault()?
41. What is Fetch API?
42. What is a Promise?
43. Why check response.ok after fetch?
44. Explain try, catch, and finally.
45. What are Git and GitHub?
46. What is a Pull Request?
47. State five front-end best practices.

# LONG-ANSWER QUESTIONS (5 MARKS)

1. Explain HTML document structure with example.
2. Explain HTML elements, attributes, headings, paragraphs, and formatting tags.
3. Explain links, images, and types of lists with examples.
4. Explain HTML tables with code.
5. Explain block/inline and semantic HTML elements.
6. Explain forms, input types, and form attributes.
7. Explain three methods of applying CSS with examples.
8. Explain CSS selectors and specificity.
9. Describe box model with diagram and example.
10. Explain CSS positioning with examples.
11. Explain Flexbox properties with example.
12. Explain CSS Grid and rows/columns.
13. Differentiate Flexbox and Grid with use cases.
14. Explain responsive design and media queries.
15. Explain DOM selection and manipulation with JavaScript.
16. Explain event handling and form submission using addEventListener().
17. Explain Fetch API, Promises, and error handling.
18. Explain planning, developing, testing, and presenting a responsive website.
19. Explain how Git/GitHub support front-end collaboration.
20. Explain accessible, responsive, maintainable front-end practices.

# PRACTICAL / CODING QUESTIONS

1. Create a basic HTML5 page with title, heading, and paragraph.
2. Create a page containing all six heading levels.
3. Create a page with internal and external links.
4. Display an image with alt text and dimensions.
5. Create ordered, unordered, and description lists.
6. Create a student marks table using thead and tbody.
7. Create a registration form with name, email, password, radio, checkbox, and submit.
8. Embed audio and video using controls.
9. Create a semantic page with header, nav, main, section, article, aside, footer.
10. Apply inline, internal, and external CSS.
11. Style elements using element, class, ID, and group selectors.
12. Create a card showing margin, padding, border, and box-sizing.
13. Position a badge absolutely inside a relatively positioned card.
14. Create a centered navbar using Flexbox.
15. Create a responsive three-column card layout using Grid.
16. Use media query to change layout to one column on small screen.
17. Create CSS custom properties for theme colours.
18. Change heading text after a button click.
19. Select all paragraphs and change text colour.
20. Add/remove CSS class using classList.
21. Create a list item using createElement() and appendChild().
22. Handle button click using addEventListener().
23. Prevent normal form submission and read input values.
24. Fetch JSON data and display it on webpage.
25. Add try/catch to an asynchronous Fetch request.

# OUTPUT-BASED QUESTIONS — TRY BEFORE CHECKING

### Q1
\`\`\`html
<h1>Welcome</h1>
<p>Web Development</p>
\`\`\`
**Answer:** Displays a heading "Welcome" and paragraph "Web Development".

### Q2
\`\`\`html
<ul><li>HTML</li><li>CSS</li></ul>
\`\`\`
**Answer:** Displays two bulleted list items.

### Q3
\`\`\`css
p { color: red; }
.note { color: blue; }
\`\`\`
HTML: \`<p class="note">Hello</p>\`

**Answer:** Paragraph is blue because class selector has higher specificity than element selector.

### Q4
\`\`\`css
.box { width: 200px; padding: 10px; border: 5px solid; }
\`\`\`
With default content-box sizing, total width excluding margin?

**Answer:** 200 + 20 + 10 = 230px.

### Q5
\`\`\`css
.box { display: none; }
\`\`\`
**Answer:** Element is not displayed and does not occupy layout space.

### Q6
\`\`\`css
.box { visibility: hidden; }
\`\`\`
**Answer:** Element is invisible but still occupies layout space.

### Q7
\`\`\`javascript
let x = 5;
x = x + 2;
console.log(x);
\`\`\`
**Answer:** \`7\`.

### Q8
\`\`\`javascript
const numbers = [2, 4, 6];
console.log(numbers[1]);
\`\`\`
**Answer:** \`4\`.

### Q9
\`\`\`javascript
const heading = document.querySelector("h1");
heading.textContent = "Updated";
\`\`\`
**Answer:** Text of first h1 changes to "Updated".

### Q10
\`\`\`javascript
console.log(5 == "5");
console.log(5 === "5");
\`\`\`
**Answer:** \`true\`, then \`false\`.

---

# MODEL PRACTICE PAPER — 50 MARKS

> Practice paper based on repository syllabus; not an official university paper or prediction of exact questions.

## Section A — Very Short Answers (10 × 1 = 10)
1. Expand HTML.
2. Which tag contains visible page content?
3. Which attribute specifies image path?
4. Which tag creates a hyperlink?
5. Which CSS property changes text colour?
6. Which CSS layout system is one-dimensional?
7. Which CSS rule is used for responsive breakpoints?
8. Which JS method selects first matching CSS selector?
9. What does DOM stand for?
10. Which JS API is commonly used to make HTTP requests?

## Section B — Short Answers (5 × 3 = 15)
1. Differentiate HTML and CSS.
2. Explain CSS box model.
3. Differentiate Flexbox and Grid.
4. Explain semantic HTML with examples.
5. Explain DOM manipulation and event handling.

## Section C — Long Answers (5 × 5 = 25)
1. Explain HTML document structure and common elements with examples.
2. Explain forms, input types, and GET vs POST.
3. Explain CSS selectors, specificity, and box model.
4. Explain Flexbox, Grid, and responsive design with examples.
5. Explain DOM manipulation, events, Fetch API, and error handling.

### Section A Answer Key
1. HyperText Markup Language.
2. \`<body>\`.
3. \`src\`.
4. \`<a>\`.
5. \`color\`.
6. Flexbox.
7. \`@media\`.
8. \`document.querySelector()\`.
9. Document Object Model.
10. Fetch API.

---

# FINAL REVISION CHECKLIST

## HTML
- [ ] HTML5 document structure.
- [ ] Elements, tags, attributes, void elements.
- [ ] Headings, paragraphs, formatting, links, images.
- [ ] Ordered, unordered, description lists.
- [ ] Tables and table attributes.
- [ ] Block vs inline and semantic elements.
- [ ] Forms, input types, labels, GET vs POST.
- [ ] Iframes, entities, audio, video.

## CSS
- [ ] Inline, internal, external CSS.
- [ ] Selectors, pseudo-classes, pseudo-elements, specificity.
- [ ] Colours, fonts, backgrounds, text properties.
- [ ] Box model, margin, padding, border, box-sizing.
- [ ] Display and positioning.
- [ ] Flexbox and Grid.
- [ ] Responsive design and media queries.
- [ ] CSS variables.

## Browser JavaScript
- [ ] Variables, data types, operators, conditions, loops, functions.
- [ ] Arrays, objects, ES6 features.
- [ ] DOM selectors and manipulation.
- [ ] Events and form handling.
- [ ] Fetch API and Promises.
- [ ] try/catch/finally.

## Project and GitHub
- [ ] Git basics and GitHub collaboration.
- [ ] Project planning and development workflow.
- [ ] Responsive testing and accessibility.
- [ ] README and final project presentation.

**Exam tip:** For a 5-mark answer, write a definition, explain 4–5 points, add a small diagram/table where useful, and include a code example. Practise writing HTML/CSS/JavaScript yourself rather than only reading solutions.


---

## How to use this guide

1. Read each concept and definition.
2. Type every code/command example yourself and check its output.
3. Attempt every question before checking notes.
4. Practise the relevant assignment files in the parent subject folder; do not skip teacher-assigned work.
5. Ask for a viva round after finishing each unit.

**Scope reminder:** This guide reflects the repository's current preparation document. Where it differs from the latest faculty instructions, follow the faculty's confirmed exam scope. Topics explicitly excluded by your teacher should be treated as out of scope for that exam.
