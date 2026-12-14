# HTML Viva Preparation — Complete Notes + Practical Codes

> **How to study:** Read the explanation first, type every code yourself, run it in a browser, then learn the viva answers. Examples are beginner-friendly and use plain HTML.

## 1. What is HTML?

HTML stands for **HyperText Markup Language**. It describes the structure and meaning of content on a web page. HTML is a markup language, not a programming language.

- HTML = structure/content
- CSS = design/presentation
- JavaScript = behaviour/interactivity
- Browser = reads HTML, CSS and JavaScript and displays the page

## 2. Basic HTML document

Save as `index.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>This is my first HTML webpage.</p>
</body>
</html>
```

**Explanation**
- `<!DOCTYPE html>`: tells the browser to use modern HTML5.
- `<html>`: root element of the document.
- `<head>`: metadata, title and linked resources.
- `<title>`: text shown in the browser tab.
- `<body>`: visible page content.
- `<meta charset="UTF-8">`: character encoding.
- viewport meta: helps pages scale correctly on mobile screens.

## 3. Tags, elements and attributes

- **Tag:** markup such as `<p>` or `</p>`.
- **Element:** complete unit, e.g. `<p>Hello</p>`.
- **Attribute:** extra information in the opening tag, e.g. `href` in `<a href="https://example.com">Visit</a>`.
- Most elements have opening and closing tags. Void elements such as `img`, `br`, `hr`, `input` do not wrap content.

## 4. Headings and paragraphs

```html
<h1>Main heading</h1>
<h2>Section heading</h2>
<h3>Sub-section heading</h3>
<h4>Heading level 4</h4>
<h5>Heading level 5</h5>
<h6>Smallest heading level</h6>

<p>This is a paragraph.</p>
<p>This is another paragraph.</p>
<p>First line<br>Second line after a line break.</p>
<hr>
```

Use headings in a logical hierarchy. Do not choose a heading only because of its default size.

## 5. Text formatting elements

```html
<p><b>Bold appearance</b></p>
<p><strong>Important text</strong></p>
<p><i>Italic appearance</i></p>
<p><em>Emphasized text</em></p>
<p><u>Underlined text</u></p>
<p><mark>Highlighted text</mark></p>
<p><small>Small text</small></p>
<p>Water formula: H<sub>2</sub>O</p>
<p>Square: x<sup>2</sup></p>
<p><del>Old price</del> <ins>New price</ins></p>
```

**Remember:** `b` and `i` are mainly presentational; `strong` and `em` add semantic importance/emphasis.

## 6. Links (anchor element)

```html
<!-- External link -->
<a href="https://www.google.com">Open Google</a>

<!-- Open in a new tab -->
<a href="https://www.example.com" target="_blank" rel="noopener noreferrer">
    Open Example
</a>

<!-- Email link -->
<a href="mailto:student@example.com">Send Email</a>

<!-- Phone link -->
<a href="tel:+911234567890">Call Us</a>

<!-- Link to a section on the same page -->
<a href="#contact">Go to Contact</a>
<h2 id="contact">Contact Section</h2>
```

- `href` specifies the destination.
- `target="_blank"` opens a new tab/window.
- `id` gives an element a unique identifier within the page.

## 7. Images

```html
<img src="images/college.jpg" alt="College building" width="400">
```

- `src`: image path or URL.
- `alt`: meaningful text alternative if the image cannot be seen/loaded.
- `width` and `height`: dimensions.
- Keep the image file in the correct folder; relative paths are resolved from the HTML file.

## 8. Lists

```html
<h2>Unordered list</h2>
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>

<h2>Ordered list</h2>
<ol>
    <li>Open the editor</li>
    <li>Write HTML</li>
    <li>Open the file in a browser</li>
</ol>

<h2>Description list</h2>
<dl>
    <dt>HTML</dt>
    <dd>Markup language for web page structure.</dd>
    <dt>CSS</dt>
    <dd>Style sheet language for page presentation.</dd>
</dl>
```

## 9. Tables

Use tables for tabular data, not for the overall layout of a web page.

```html
<table border="1">
    <caption>Student Marks</caption>
    <thead>
        <tr>
            <th scope="col">Roll No.</th>
            <th scope="col">Name</th>
            <th scope="col">Marks</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>101</td>
            <td>Aman</td>
            <td>85</td>
        </tr>
        <tr>
            <td>102</td>
            <td>Riya</td>
            <td>92</td>
        </tr>
    </tbody>
</table>
```

- `table`: table container.
- `tr`: table row.
- `th`: header cell.
- `td`: data cell.
- `caption`: table title.
- `thead`, `tbody`, `tfoot`: group table sections.
- `colspan`: makes a cell span columns.
- `rowspan`: makes a cell span rows.

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th colspan="2">Contact</th>
    </tr>
    <tr>
        <td>Neha</td>
        <td>Email</td>
        <td>Phone</td>
    </tr>
</table>
```

## 10. Block and inline elements

**Block elements** normally start on a new line and take the available width: `div`, `p`, `h1`, `section`, `ul`.

**Inline elements** normally remain in the text flow and take only the space they need: `span`, `a`, `strong`, `em`, `img`.

```html
<div>
    This is a block container.
    <p>Paragraph inside the div.</p>
</div>

<p>This is <span>an inline span</span> inside a paragraph.</p>
```

## 11. div and span

- `div`: generic block-level container, useful for grouping larger sections.
- `span`: generic inline container, useful for styling or targeting a small part of text.

```html
<div class="card">
    <h2>Student Profile</h2>
    <p>Name: <span class="highlight">Aman</span></p>
</div>
```

## 12. Forms and input types

Forms collect information from users.

```html
<form action="/submit" method="post">
    <label for="fullName">Full name:</label>
    <input type="text" id="fullName" name="fullName" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" minlength="8">

    <label for="age">Age:</label>
    <input type="number" id="age" name="age" min="1" max="100">

    <label for="dob">Date of birth:</label>
    <input type="date" id="dob" name="dob">

    <p>Gender:</p>
    <label><input type="radio" name="gender" value="male"> Male</label>
    <label><input type="radio" name="gender" value="female"> Female</label>

    <p>Skills:</p>
    <label><input type="checkbox" name="skill" value="html"> HTML</label>
    <label><input type="checkbox" name="skill" value="css"> CSS</label>

    <label for="course">Course:</label>
    <select id="course" name="course">
        <option value="">Choose a course</option>
        <option value="cse">CSE</option>
        <option value="aiml">AI & ML</option>
    </select>

    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="4"></textarea>

    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
</form>
```

Important form attributes:
- `action`: where form data is sent.
- `method`: HTTP method, commonly GET or POST.
- `name`: key used when form data is submitted.
- `required`: field must be completed.
- `placeholder`: hint shown inside an empty field.
- `value`: initial/submitted value.
- `for` on label matches the input's `id`.
- Radio buttons with the same `name` form one choice group.
- Checkboxes allow multiple selections.

Common input types: `text`, `password`, `email`, `number`, `date`, `radio`, `checkbox`, `file`, `submit`, `reset`, `tel`, `url`, `search`, `range`, `color`.

## 13. Semantic HTML

Semantic elements describe the role of the content. They improve readability, accessibility and page structure.

```html
<header>
    <h1>My College Website</h1>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#courses">Courses</a>
</nav>

<main>
    <section id="about">
        <h2>About Us</h2>
        <p>Information about the college.</p>
    </section>

    <article>
        <h2>Latest Notice</h2>
        <p>Exam schedule has been published.</p>
    </article>

    <aside>
        <p>Related information</p>
    </aside>
</main>

<footer>
    <p>Copyright 2026 My College</p>
</footer>
```

Common semantic tags: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `figcaption`, `time`.

## 14. Audio and video

```html
<audio controls>
    <source src="audio/song.mp3" type="audio/mpeg">
    Your browser does not support audio.
</audio>

<video controls width="500" poster="images/preview.jpg">
    <source src="video/demo.mp4" type="video/mp4">
    Your browser does not support video.
</video>
```

The `controls` attribute displays playback controls. Other common boolean attributes include `autoplay`, `loop`, `muted` and `playsinline`.

## 15. iframe

An iframe embeds another web page or document inside the current page.

```html
<iframe
    src="https://example.com"
    title="Example website"
    width="600"
    height="350">
</iframe>
```

Some websites block embedding for security reasons. Always provide a meaningful `title`.

## 16. HTML entities

Entities display reserved characters or special symbols.

| Character | Entity |
|---|---|
| less-than sign | `&lt;` |
| greater-than sign | `&gt;` |
| ampersand | `&amp;` |
| non-breaking space | `&nbsp;` |
| copyright | `&copy;` |
| registered | `&reg;` |
| rupee | `&#8377;` |

Example: `<p>5 &lt; 10 &amp; 10 &gt; 5</p>`

## 17. Meta tags

Metadata is written inside `head`.

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Beginner HTML learning page">
    <meta name="author" content="Student">
    <title>HTML Practice</title>
</head>
```

## 18. id and class

- `id`: should be unique on a page; targets one specific element.
- `class`: can be shared by many elements; groups elements for CSS or JavaScript.

```html
<h1 id="main-title">Welcome</h1>
<p class="note">First note</p>
<p class="note">Second note</p>
```

## 19. Complete practical: Student registration page

This combines headings, links, images, lists, tables, semantic elements and forms.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Registration</title>
</head>
<body>
    <header>
        <h1>Student Registration Portal</h1>
        <p>Welcome to the registration page.</p>
    </header>

    <nav>
        <a href="#details">Student Details</a> |
        <a href="#subjects">Subjects</a> |
        <a href="#register">Register</a>
    </nav>

    <main>
        <section id="details">
            <h2>About the Student Portal</h2>
            <p>Use this page to practise basic HTML elements.</p>
            <img src="college.jpg" alt="College campus" width="300">
        </section>

        <section id="subjects">
            <h2>Available Subjects</h2>
            <ul>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>

            <h2>Sample Student Records</h2>
            <table border="1">
                <tr><th>Roll No.</th><th>Name</th></tr>
                <tr><td>1</td><td>Aman</td></tr>
                <tr><td>2</td><td>Riya</td></tr>
            </table>
        </section>

        <section id="register">
            <h2>Registration Form</h2>
            <form action="#" method="get">
                <label for="name">Name:</label>
                <input id="name" name="name" type="text" required>
                <br><br>

                <label for="mail">Email:</label>
                <input id="mail" name="email" type="email" required>
                <br><br>

                <label for="course">Course:</label>
                <select id="course" name="course">
                    <option value="cse">CSE</option>
                    <option value="aiml">AI & ML</option>
                </select>
                <br><br>

                <button type="submit">Register</button>
                <button type="reset">Clear</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Student Portal</p>
    </footer>
</body>
</html>
```

## 20. Common HTML viva questions and answers

**Q1. What is HTML?**  
HTML stands for HyperText Markup Language. It is used to structure content on web pages.

**Q2. Is HTML a programming language?**  
No. HTML is a markup language because it structures and describes content; it does not provide general programming logic.

**Q3. What is the full form of HTML?**  
HyperText Markup Language.

**Q4. What is an HTML tag?**  
A tag is a markup keyword enclosed in angle brackets, such as `<p>`.

**Q5. What is an HTML element?**  
An element usually consists of an opening tag, content and a closing tag, such as `<p>Hello</p>`.

**Q6. What is an attribute?**  
An attribute provides extra information about an element, such as `href`, `src`, `id` or `class`.

**Q7. What is the purpose of DOCTYPE?**  
It tells the browser to render the document using standards mode for HTML.

**Q8. What is the purpose of the head element?**  
It contains metadata, the page title, links to stylesheets and other resources.

**Q9. What is the purpose of the body element?**  
It contains the content displayed in the browser window.

**Q10. What is a hyperlink?**  
A clickable link that takes the user to another page, file, email address or page section.

**Q11. Which tag is used to insert an image?**  
The `img` element.

**Q12. What is the use of alt?**  
It provides alternative text describing an image for accessibility and when the image cannot load.

**Q13. Difference between ordered and unordered lists?**  
An ordered list uses `ol` and displays a sequence; an unordered list uses `ul` and displays bullets.

**Q14. Which tag creates a table row?**  
The `tr` element.

**Q15. Difference between th and td?**  
`th` represents a header cell; `td` represents a data cell.

**Q16. What is colspan?**  
It makes a table cell span multiple columns.

**Q17. What is rowspan?**  
It makes a table cell span multiple rows.

**Q18. What is a form?**  
A form collects user input through controls such as text fields, radio buttons and checkboxes.

**Q19. Difference between GET and POST?**  
GET typically sends data in the URL and is suitable for retrieval. POST sends data in the request body and is commonly used when submitting data.

**Q20. Difference between radio and checkbox?**  
Radio buttons usually allow one choice in a group; checkboxes allow multiple independent choices.

**Q21. What is the label element?**  
It gives a text label to a form control. Its `for` value should match the control's `id`.

**Q22. What are semantic elements?**  
Elements whose names describe their meaning or role, such as `header`, `nav`, `main`, `article` and `footer`.

**Q23. Difference between div and span?**  
`div` is a generic block container; `span` is a generic inline container.

**Q24. Difference between id and class?**  
An id identifies one element uniquely; a class can be applied to multiple elements.

**Q25. What is an iframe?**  
It embeds another web page or document inside the current page.

**Q26. What is HTML5?**  
HTML5 is the modern HTML standard that introduced semantic elements, native audio/video support and many useful form features.

**Q27. What are void elements?**  
Elements that do not have closing tags or contain child content, such as `img`, `br`, `hr` and `input`.

**Q28. What is the use of the title element?**  
It sets the title shown in the browser tab and used by bookmarks.

**Q29. What is the use of the viewport meta tag?**  
It helps the page use the device's screen width and scale correctly on mobile devices.

**Q30. What is the difference between HTML and CSS?**  
HTML defines page structure; CSS controls its visual presentation.

## 21. Practical programs to type without copying

1. Create a page with all six heading levels and three paragraphs.
2. Create a page with bold, italic, underline, mark, subscript and superscript text.
3. Add an image with alt text and set its width.
4. Create an external link, email link and same-page link.
5. Create ordered, unordered and description lists.
6. Create a student marks table with caption, thead and tbody.
7. Demonstrate colspan and rowspan in separate tables.
8. Create a student registration form with text, email, password, date, radio, checkbox, select and textarea.
9. Demonstrate block and inline elements using div and span.
10. Create a semantic page using header, nav, main, section, article, aside and footer.
11. Add audio and video with controls.
12. Embed an example page using iframe.
13. Display special characters using HTML entities.
14. Build the complete student registration page from Section 19.

## 22. Last-minute revision

- HTML = structure; CSS = styling; JavaScript = behaviour.
- HTML is a markup language, not a programming language.
- `head` = metadata; `body` = visible content.
- `a` = link; `img` = image; `ul/ol/li` = lists.
- `table/tr/th/td` = table, row, heading cell, data cell.
- `form/input/label` = user input.
- `div` = block container; `span` = inline container.
- `id` = unique identifier; `class` = reusable group.
- Semantic tags describe the role of content.
- Practise typing the complete document structure without looking.

---
**Viva tip:** Give a one- or two-sentence definition first. If the examiner asks for an example, write a small code snippet and explain each important line.
