# JavaScript Practical Exam Guide

Type, run, change values and explain every line.

## Core programs

### 1. Calculator
```js
let a = 20, b = 5;
console.log(a+b, a-b, a*b, a/b, a%b);
```

### 2. Even or odd
```js
let n = 17;
if (n % 2 === 0) console.log("Even");
else console.log("Odd");
```

### 3. Largest of three
```js
let a=12, b=35, c=21;
if (a>=b && a>=c) console.log(a);
else if (b>=a && b>=c) console.log(b);
else console.log(c);
```

### 4. Multiplication table
```js
let n=7;
for(let i=1;i<=10;i++) console.log(n+" x "+i+" = "+n*i);
```

### 5. Factorial
```js
let n=5, fact=1;
for(let i=1;i<=n;i++) fact*=i;
console.log(fact);
```

### 6. Function
```js
function area(length,width){ return length*width; }
console.log(area(10,5));
```

### 7. Array total and average
```js
const marks=[78,85,92,66];
let total=0;
for(let i=0;i<marks.length;i++) total+=marks[i];
console.log("Total:",total,"Average:",total/marks.length);
```

### 8. Object and destructuring
```js
const student={name:"Ravi",age:19,branch:"CSE"};
const {name,age,branch}=student;
console.log(name,age,branch);
```

### 9. Array methods
```js
const nums=[1,2,3,4,5];
console.log(nums.map(n=>n*2));
console.log(nums.filter(n=>n%2===0));
console.log(nums.reduce((sum,n)=>sum+n,0));
```

### 10. Promise and async/await
```js
function getMessage(){
  return new Promise(resolve=>setTimeout(()=>resolve("Done"),1000));
}
async function main(){
  const result=await getMessage();
  console.log(result);
}
main();
```

### 11. Fetch API
```js
async function loadPosts(){
  try{
    const response=await fetch("https://jsonplaceholder.typicode.com/posts");
    if(!response.ok) throw new Error("HTTP "+response.status);
    const posts=await response.json();
    console.log(posts.slice(0,5));
  }catch(error){ console.log("Error:",error.message); }
}
loadPosts();
```

## Node.js — only if your lab syllabus includes it

### 12. Run a file
Create app.js: `console.log("Hello from Node.js");`
Run: `node app.js`.

### 13. Built-in OS module
```js
const os=require("os");
console.log(os.platform(),os.arch());
```

### 14. HTTP server
```js
const http=require("http");
const server=http.createServer((req,res)=>{
  res.writeHead(200,{"Content-Type":"text/plain"});
  res.end("Hello from server");
});
server.listen(3000,()=>console.log("Server running"));
```

## Solve independently
1. Swap two values; check leap year.
2. Reverse a string; check palindrome; count vowels.
3. Find largest array element; remove duplicates; sort numerically.
4. Count character frequency.
5. Create an array of student objects and display each student.
6. Demonstrate rest, spread, default parameters and arrow functions.
7. Demonstrate Promise resolve/reject and catch.
8. Fetch data and display selected fields.
9. Build a counter using DOM events if browser JS is in scope.
10. Create a simple Node server if Node is in scope.

## Lab checklist
- [ ] Run a JS file in the correct environment.
- [ ] Write conditions, loops and functions without copying.
- [ ] Use arrays and objects.
- [ ] Explain ES6 features.
- [ ] Explain Promise, async/await and Fetch.
- [ ] Read errors and debug your code.
- [ ] Explain every statement in your submitted program.

Node.js, filesystem and HTTP-server tasks are scope-dependent. Follow the latest faculty instructions.