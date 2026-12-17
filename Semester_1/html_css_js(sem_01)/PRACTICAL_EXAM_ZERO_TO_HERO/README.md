# HTML & CSS Practical Exam — Zero to Hero

**Goal:** Build a clean webpage from a blank file and explain the HTML/CSS used.

## Study order

### 1. HTML foundation
- HTML = structure/content of a webpage; CSS = presentation/design.
- Basic document structure: doctype, html, head, title, body.
- Elements, tags, attributes, nesting and comments.
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Page</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>This is my first webpage.</p>
</body>
</html>
```

### 2. Common HTML elements
- Headings `h1-h6`, paragraph, line break, horizontal rule.
- Links, images, ordered/unordered lists.
- Tables: table, tr, th, td, thead, tbody.
- Semantic tags: header, nav, main, section, article, footer.

### 3. Forms
- form, label, input, textarea, select, option, button.
- Input types: text, email, password, number, date, radio, checkbox, submit.
- Attributes: name, value, placeholder, required, min, max.
- Connect a label to an input using matching `for` and `id`.

### 4. CSS basics
- Inline, internal and external CSS.
- Syntax: selector { property: value; }.
- Selectors: element, class, id, grouping, descendant.
- Colors, background, font-family, font-size, font-weight, text-align.
```css
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  color: #222;
}
.card {
  background: white;
  padding: 20px;
  border-radius: 12px;
}
```

### 5. Box model
- Content → padding → border → margin.
- Width/height, border, margin, padding, `box-sizing: border-box`.
- Difference between margin (outside) and padding (inside).

### 6. Layout and positioning
- Display: block, inline, inline-block, none.
- Position: static, relative, absolute, fixed, sticky.
- Flexbox: display:flex, justify-content, align-items, gap, flex-wrap.
- Grid: display:grid, grid-template-columns, gap.
- Understand when to use Flexbox (one dimension) and Grid (rows + columns).

### 7. Responsive design
- Viewport meta tag.
- Flexible widths, max-width, percentages.
- Media queries and mobile-first layout.
```css
.container {
  width: min(90%, 1000px);
  margin: 0 auto;
}
@media (max-width: 600px) {
  .cards {
    grid-template-columns: 1fr;
  }
}
```

## Must-build practicals
1. Personal profile page with image, headings and links.
2. Student registration form with validation attributes.
3. Student marks table.
4. Navigation bar with header and footer.
5. Product/student cards using CSS.
6. Responsive two/three-column layout using Grid.
7. Center a card using Flexbox.
8. Create a simple landing page combining semantic HTML and CSS.

## One complete practice task
Create a student profile page containing:
- Header with college and student name.
- Navigation links.
- Main section with profile image and details.
- Table of subjects and marks.
- Contact form.
- Footer.
Make it responsive and use external `style.css`.

## Viva quick questions
- What is HTML? HyperText Markup Language; it structures webpage content.
- What is CSS? Cascading Style Sheets; it styles webpage content.
- Difference between class and id? A class can be reused; an id should identify one unique element on a page.
- What is semantic HTML? Elements whose names describe their meaning/role.
- Difference between div and span? div is a generic block container; span is an inline container.
- What is an attribute? Extra information written in an opening tag.
- What is the box model? Content, padding, border and margin.
- Difference between margin and padding? Outside spacing vs inside spacing.
- What is Flexbox? A one-dimensional layout system.
- What is CSS Grid? A two-dimensional layout system.
- What is a media query? CSS condition used to apply styles at specified viewport conditions.
- Why use label in a form? It gives a form control an accessible text label.

## Self-test checklist
- [ ] I can write HTML boilerplate without help.
- [ ] I can create links, images, tables and forms.
- [ ] I can link an external CSS file.
- [ ] I understand selectors and the box model.
- [ ] I can make a layout with Flexbox and Grid.
- [ ] I can make the page work on a mobile screen.
