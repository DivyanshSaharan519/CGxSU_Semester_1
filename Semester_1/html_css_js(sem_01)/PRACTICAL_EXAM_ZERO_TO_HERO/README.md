# START HERE — Complete Preparation Pack

**Read this first:** [COMPLETE_EXAM_NOTES.md](./COMPLETE_EXAM_NOTES.md). This contains the detailed subject preparation notes, including definitions, explanations, examples, question banks, output-tracing questions, programming/command practice and a model paper where provided.

**Preparation order:** 1) Study the complete notes unit by unit. 2) Write every listed program/command yourself. 3) Solve the question bank and model paper without looking at answers. 4) Complete the original assignments listed below. 5) Revise viva questions and the checklist.

---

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


---

## Existing repository assignments — do not ignore

This repository already contains **34 assignment/task Markdown files** for this subject. Complete the relevant ones after learning the matching topic. The links below point to the original class material; this guide does not replace it.

- [01.selectors.md](../CSS/00.assignment/01.level_1/01.selectors.md)
- [02.colors.md](../CSS/00.assignment/01.level_1/02.colors.md)
- [03.box_model.md](../CSS/00.assignment/01.level_1/03.box_model.md)
- [04.text_fonts.md](../CSS/00.assignment/01.level_1/04.text_fonts.md)
- [05.links_&_icons.md](../CSS/00.assignment/01.level_1/05.links_%26_icons.md)
- [README.md](../CSS/00.assignment/02.level_2/07.kidz-world/README.md)
- [01.md](../HTML/00.assignments/01.md)
- [02.md](../HTML/00.assignments/02.md)
- [03.md](../HTML/00.assignments/03.md)
- [04.md](../HTML/00.assignments/04.md)
- [05.md](../HTML/00.assignments/05.md)
- [06.md](../HTML/00.assignments/06.md)
- [07.md](../HTML/00.assignments/07.md)
- [08.md](../HTML/00.assignments/08.md)
- [09.md](../HTML/00.assignments/09.md)
- [10.md](../HTML/00.assignments/10.md)
- [11.md](../HTML/00.assignments/11.md)
- [12.md](../HTML/00.assignments/12.md)
- [13.md](../HTML/00.assignments/13.md)
- [14.md](../HTML/00.assignments/14.md)
- [15.md](../HTML/00.assignments/15.md)
- [16.md](../HTML/00.assignments/16.md)
- [17.md](../HTML/00.assignments/17.md)
- [18.md](../HTML/00.assignments/18.md)
- [19.md](../HTML/00.assignments/19.md)
- [01.Assignment.md](../HTML/02.images/01.Assignment.md)
- [02.Assignment.md](../HTML/03.formatting_elements/02.Assignment.md)
- [03.Assignments.md](../HTML/03.formatting_elements/03.Assignments.md)
- [04.Assignments.md](../HTML/04.style_attribute/04.Assignments.md)
- [05.Assignments.md](../HTML/06.HTML_linking/05.Assignments.md)
- [06.Assignments.md](../HTML/06.table/06.Assignments.md)
- [06.Assignments.md](../HTML/07.List/06.Assignments.md)
- [01.md](../assignment/01.md)
- [Assignment (1).md](../assignment/Assignment%20(1).md)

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
