# HTML, CSS & Browser JavaScript Practical Exam Guide

Create separate files named index.html, style.css and script.js for integrated tasks.

## 1. HTML boilerplate
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
</head>
<body>
  <h1>Welcome</h1>
  <p>My first webpage.</p>
</body>
</html>
```

## 2. Registration form
```html
<form>
  <label for="name">Name</label>
  <input id="name" name="name" required>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">Register</button>
</form>
```

## 3. CSS box model
```css
* { box-sizing: border-box; }
.card {
  width: 280px;
  padding: 20px;
  border: 2px solid #333;
  margin: 16px;
}
```
Explain content, padding, border and margin.

## 4. Flexbox navbar
```css
.navbar {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
}
.links { display:flex; gap:16px; }
```

## 5. Responsive Grid
```css
.grid {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:16px;
}
@media(max-width:700px) {
  .grid { grid-template-columns:1fr; }
}
```

## 6. DOM click event
HTML: `<p id="message">Before</p><button id="btn">Change</button>`
```js
document.getElementById("btn").addEventListener("click",function(){
  document.getElementById("message").textContent="After";
});
```

## 7. Counter
Create increment, decrement and reset buttons. Update the displayed count after every click.

## 8. Form validation
On submit, use preventDefault(), read input values, check required fields and show a message in the page.

## 9. Generate student cards
```js
const students=[{name:"Aarav",age:19},{name:"Priya",age:18}];
const container=document.getElementById("container");
students.forEach(student=>{
  const card=document.createElement("div");
  card.innerHTML="<h3>"+student.name+"</h3><p>"+student.age+"</p>";
  container.append(card);
});
```

## 10. localStorage
```js
localStorage.setItem("studentName","Aman");
console.log(localStorage.getItem("studentName"));
```

## 11. Fetch JSON
```js
async function loadUsers(){
  try{
    const response=await fetch("https://jsonplaceholder.typicode.com/users");
    if(!response.ok) throw new Error("HTTP "+response.status);
    const users=await response.json();
    console.log(users.map(user=>user.name));
  }catch(error){ console.log(error.message); }
}
loadUsers();
```

## Perform without looking
1. Portfolio using semantic HTML.
2. Timetable using a table.
3. Registration form with correct input types.
4. Flexbox navigation bar.
5. Responsive product grid using CSS Grid.
6. Selectors, pseudo-classes and positioning demo.
7. Counter and form validation using DOM events.
8. Student cards from array of objects.
9. Search/filter student cards.
10. To-do list saved in localStorage.
11. Fetch data with loading and error handling.

## Exam checklist
- [ ] HTML structure, tags, attributes and semantic elements.
- [ ] Forms, tables, links, images and lists.
- [ ] CSS selectors, cascade and box model.
- [ ] Flexbox, Grid and media queries.
- [ ] DOM selection and event listeners.
- [ ] JSON, Promise, async/await and Fetch.
- [ ] Correctly link CSS and JS files.
- [ ] Explain and debug your own code.

Backend Node/Express is not assumed in this frontend practical guide unless faculty includes it.