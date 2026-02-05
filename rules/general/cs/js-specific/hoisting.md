# Hoisting

JavaScript moves declarations to the top of their scope.

---

## What Gets Hoisted

| Declaration | Hoisted | Initialized |
|-------------|---------|-------------|
| `var` | ✅ Yes | `undefined` |
| `let` | ✅ Yes | ❌ TDZ |
| `const` | ✅ Yes | ❌ TDZ |
| `function` | ✅ Yes | ✅ Yes |
| `class` | ✅ Yes | ❌ TDZ |

---

## var Hoisting

```javascript
console.log(x);  // undefined (not ReferenceError!)
var x = 5;
console.log(x);  // 5

// JavaScript sees it as:
var x;           // Declaration hoisted
console.log(x);  // undefined
x = 5;           // Assignment stays
console.log(x);  // 5
```

---

## let/const and TDZ

**Temporal Dead Zone**: Period between scope start and declaration.

```javascript
console.log(x);  // ReferenceError: Cannot access 'x' before initialization
let x = 5;

// The variable exists but is in TDZ
{
  // TDZ starts
  console.log(x);  // ReferenceError
  let x = 10;      // TDZ ends
  console.log(x);  // 10
}
```

---

## Function Hoisting

```javascript
// Function declarations — fully hoisted
sayHello();  // "Hello!" — works!

function sayHello() {
  console.log("Hello!");
}

// Function expressions — NOT fully hoisted
sayGoodbye();  // TypeError: sayGoodbye is not a function

var sayGoodbye = function() {
  console.log("Goodbye!");
};

// Arrow functions — same as expressions
greet();  // ReferenceError (TDZ)

const greet = () => console.log("Hi!");
```

---

## Class Hoisting

```javascript
const instance = new MyClass();  // ReferenceError

class MyClass {
  constructor() {}
}

// Classes are hoisted but in TDZ
```

---

## Practical Implications

### 1. Always Declare Before Use

```javascript
// ❌ Confusing — relies on hoisting
function example() {
  console.log(value);
  // ... 100 lines later ...
  var value = 42;
}

// ✅ Clear — declare at top
function example() {
  var value;
  console.log(value);
  // ...
  value = 42;
}
```

### 2. Use let/const Over var

```javascript
// ❌ var — hoisted to function scope
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 3, 3, 3 (all reference same i)

// ✅ let — block scoped
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0, 1, 2 (each iteration has own i)
```

### 3. Function Declaration Order

```javascript
// Works — functions fully hoisted
function a() { b(); }
function b() { console.log('b'); }
a();  // 'b'

// ❌ Doesn't work with expressions
const a = () => { b(); };
const b = () => { console.log('b'); };  // Error: b not defined yet
a();
```

---

## Summary

| Best Practice | Reason |
|---------------|--------|
| Use `const`/`let` | TDZ catches errors early |
| Declare at scope top | Clearer code flow |
| Avoid `var` | Confusing hoisting behavior |
| Use function declarations | If you need hoisting |

---

## See Also

- `scope.md` — Variable scope
- `closures.md` — Scope and closures
