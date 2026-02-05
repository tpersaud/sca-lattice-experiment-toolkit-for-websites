# Closures

Functions that remember their lexical scope.

---

## Definition

A **closure** is a function that has access to variables from its outer (enclosing) scope, even after the outer function has returned.

```javascript
function outer() {
  const message = 'Hello';  // Outer scope variable
  
  function inner() {
    console.log(message);   // Accesses outer variable
  }
  
  return inner;
}

const fn = outer();  // outer() returns, but...
fn();  // "Hello" — inner still has access to message!
```

---

## How Closures Work

```
┌─────────────────────────────────────┐
│ Global Scope                        │
│  └── outer()                        │
│       ├── message = 'Hello'         │
│       └── inner() ←─────────────────┼── Closure captures 'message'
└─────────────────────────────────────┘

When outer() returns:
- outer's execution context is gone
- BUT inner still references message
- JavaScript keeps message alive
```

---

## Common Patterns

### Data Privacy

```javascript
function createCounter() {
  let count = 0;  // Private — not accessible outside
  
  return {
    increment() { return ++count; },
    decrement() { return --count; },
    getCount() { return count; },
  };
}

const counter = createCounter();
counter.increment();  // 1
counter.increment();  // 2
counter.count;        // undefined — private!
counter.getCount();   // 2
```

### Factory Functions

```javascript
function createMultiplier(factor) {
  return (number) => number * factor;
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

double(5);  // 10
triple(5);  // 15
```

### Event Handlers

```javascript
function setupButton(buttonId, message) {
  const button = document.getElementById(buttonId);
  
  button.addEventListener('click', () => {
    alert(message);  // Closure captures 'message'
  });
}

setupButton('btn1', 'Hello');
setupButton('btn2', 'Goodbye');
```

### Partial Application

```javascript
function greet(greeting) {
  return function(name) {
    return `${greeting}, ${name}!`;
  };
}

const sayHello = greet('Hello');
sayHello('Alice');  // "Hello, Alice!"
sayHello('Bob');    // "Hello, Bob!"
```

---

## The Classic Loop Problem

```javascript
// ❌ Problem — all callbacks share same 'i'
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 3, 3, 3

// ✅ Solution 1 — use let (block scope)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0, 1, 2

// ✅ Solution 2 — closure with IIFE
for (var i = 0; i < 3; i++) {
  ((j) => {
    setTimeout(() => console.log(j), 100);
  })(i);
}
// Output: 0, 1, 2
```

---

## Module Pattern

```javascript
const calculator = (function() {
  // Private
  let result = 0;
  
  function validate(n) {
    return typeof n === 'number';
  }
  
  // Public API
  return {
    add(n) {
      if (validate(n)) result += n;
      return this;
    },
    subtract(n) {
      if (validate(n)) result -= n;
      return this;
    },
    getResult() {
      return result;
    },
    reset() {
      result = 0;
      return this;
    }
  };
})();

calculator.add(5).add(3).subtract(2).getResult();  // 6
```

---

## Memory Considerations

Closures keep referenced variables alive:

```javascript
// ❌ Memory leak risk
function createHandler() {
  const largeData = new Array(1000000);
  
  return () => {
    console.log(largeData.length);  // Keeps largeData in memory!
  };
}

// ✅ Better — only keep what you need
function createHandler() {
  const largeData = new Array(1000000);
  const length = largeData.length;  // Extract needed value
  
  return () => {
    console.log(length);  // largeData can be GC'd
  };
}
```

---

## See Also

- `scope.md` — Lexical scope
- `hoisting.md` — Variable declarations
- `../functional/currying.md` — Closures enable currying
