
# Lexical Structure Errors in Plain JavaScript

## Example 1: Missing Semicolons
```javascript
let a = 5
let b = 10
if(a < b) {
    console.log("a is less than b")
    } 
    let sum = a + b
    console.log("Sum: " + sum)
```

### Errors:
- Missing semicolons after `let a = 5` and `let b = 10`.
- Misaligned closing brace for the `if` block.
- Incorrect indentation of `let sum = a + b`.

### Corrected Code:
```javascript
let a = 5;
let b = 10;

if (a < b) {
    console.log("a is less than b");
}

let sum = a + b;
console.log("Sum: " + sum);
```

---

## Example 2: Incorrect Variable Naming
```javascript
let 1stVar = 10;
let secondVar = 20;
console.log(1stVar + secondVar);
```

### Errors:
- Variable names in JavaScript cannot start with a number (e.g., `1stVar`).

### Corrected Code:
```javascript
let firstVar = 10;
let secondVar = 20;
console.log(firstVar + secondVar);
```

---

## Example 3: Unused Variables
```javascript
let a = 10;
let b = 20;
let c = 30;
console.log(a + b);
```

### Errors:
- The variable `c` is declared but never used.

### Corrected Code:
```javascript
let a = 10;
let b = 20;
console.log(a + b);
```

---

## Example 4: Missing Closing Parenthesis
```javascript
let x = 10;
if(x > 5 {
    console.log("x is greater than 5");
}
```

### Errors:
- The `if` statement is missing a closing parenthesis.

### Corrected Code:
```javascript
let x = 10;
if(x > 5) {
    console.log("x is greater than 5");
}
```

---

## Example 5: Extra Comma in Object
```javascript
let person = {
    name: "Alice",
    age: 25,
    gender: "female",
};
```

### Errors:
- There is an unnecessary comma after the last property in the object.

### Corrected Code:
```javascript
let person = {
    name: "Alice",
    age: 25,
    gender: "female"
};
```

---

## Example 6: Misplaced Brackets
```javascript
function greet(name) {
    console.log("Hello, " + name);
  }
greet("John")
```

### Errors:
- The function's closing bracket is misaligned with the indentation of the function body.

### Corrected Code:
```javascript
function greet(name) {
    console.log("Hello, " + name);
}

greet("John");
```

---

## Example 7: Redundant Code
```javascript
let a = 10;
let b = 20;
let result = a + b;
console.log(result);
let x = 30;
let result = x * 2;
```

### Errors:
- The variable `result` is redeclared unnecessarily.

### Corrected Code:
```javascript
let a = 10;
let b = 20;
let result = a + b;
console.log(result);

let x = 30;
let newResult = x * 2;
```

---

## Example 8: Missing `return` Statement
```javascript
function add(a, b) {
    let sum = a + b;
    console.log(sum);
}
let result = add(5, 7);
```

### Errors:
- The function `add()` doesn't return the result of the sum.

### Corrected Code:
```javascript
function add(a, b) {
    let sum = a + b;
    return sum;
}

let result = add(5, 7);
console.log(result);
```

---

## Example 9: Undefined Variable
```javascript
let x = 5;
console.log(y);
```

### Errors:
- `y` is used without being defined first.

### Corrected Code:
```javascript
let x = 5;
let y = 10;
console.log(y);
```

---

## Example 10: Missing `else` Block
```javascript
let a = 10;
if(a > 5) {
    console.log("a is greater than 5");
}
```

### Errors:
- The code could benefit from an `else` block for the case when `a` is not greater than 5.

### Corrected Code:
```javascript
let a = 10;
if(a > 5) {
    console.log("a is greater than 5");
} else {
    console.log("a is not greater than 5");
}
```

---

## Conclusion:
These examples highlight common lexical structure errors in JavaScript, such as missing semicolons, misaligned braces, and variable misuse. Proper indentation, clear variable names, and handling syntax errors are essential for writing clean, functional code.
