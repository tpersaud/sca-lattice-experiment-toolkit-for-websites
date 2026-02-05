# Scope

Where variables are accessible in your code.

---

## Scope Types

### Global Scope

```javascript
var globalVar = 'I am global';
let globalLet = 'Also global';

function anywhere() {
  console.log(globalVar);  // Accessible
  console.log(globalLet);  // Accessible
}
```

### Function Scope

```javascript
function example() {
  var functionScoped = 'Only in function';
  let alsoFunctionScoped = 'Also only in function';
}

console.log(functionScoped);  // ReferenceError
```

### Block Scope (let/const only)

```javascript
if (true) {
  var varScoped = 'Function scoped';
  let blockScoped = 'Block scoped';
  const alsoBlock = 'Also block';
}

console.log(varScoped);    // Works!
console.log(blockScoped);  // ReferenceError
console.log(alsoBlock);    // ReferenceError
```

---

## Scope Chain

Inner scopes access outer scopes:

```javascript
const global = 'global';

function outer() {
  const outerVar = 'outer';
  
  function inner() {
    const innerVar = 'inner';
    
    console.log(innerVar);  // ✅ Own scope
    console.log(outerVar);  // ✅ Parent scope
    console.log(global);    // ✅ Global scope
  }
  
  inner();
  console.log(innerVar);  // ❌ ReferenceError
}
```

```
┌─────────────────────────────────┐
│ Global Scope                    │
│  global = 'global'              │
│  ┌───────────────────────────┐  │
│  │ outer() Scope             │  │
│  │  outerVar = 'outer'       │  │
│  │  ┌─────────────────────┐  │  │
│  │  │ inner() Scope       │  │  │
│  │  │  innerVar = 'inner' │  │  │
│  │  └─────────────────────┘  │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

---

## Lexical Scope

Scope is determined by **where** code is written, not where it's called.

```javascript
const x = 10;

function foo() {
  console.log(x);  // Uses x from where foo is defined
}

function bar() {
  const x = 20;
  foo();  // Still prints 10, not 20!
}

bar();  // 10
```

---

## var vs let/const

| Feature | var | let/const |
|---------|-----|-----------|
| Scope | Function | Block |
| Hoisting | Yes (undefined) | Yes (TDZ) |
| Redeclaration | Allowed | Error |
| Global object | Yes | No |

```javascript
// var attaches to global object
var globalVar = 'hello';
console.log(window.globalVar);  // 'hello' (browser)

// let/const don't
let globalLet = 'world';
console.log(window.globalLet);  // undefined
```

---

## Common Patterns

### IIFE for Scope Isolation

```javascript
(function() {
  var private = 'hidden';
  // ...
})();

console.log(private);  // ReferenceError
```

### Block Scope for Temporary Variables

```javascript
function process(data) {
  // Limit scope of intermediate values
  let result;
  
  {
    const temp = transform(data);
    const validated = validate(temp);
    result = format(validated);
  }
  // temp and validated no longer accessible
  
  return result;
}
```

### Module Scope

```javascript
// Each module has its own scope
// variables.js
const privateVar = 'private';
export const publicVar = 'public';

// other.js
import { publicVar } from './variables.js';
console.log(publicVar);   // 'public'
console.log(privateVar);  // ReferenceError
```

---

## this and Scope

`this` is NOT lexically scoped (except in arrow functions):

```javascript
const obj = {
  name: 'Object',
  
  // Regular function — dynamic this
  regular() {
    console.log(this.name);  // 'Object'
    
    function inner() {
      console.log(this.name);  // undefined (or global)
    }
    inner();
  },
  
  // Arrow function — lexical this
  arrow() {
    console.log(this.name);  // 'Object'
    
    const inner = () => {
      console.log(this.name);  // 'Object' — inherits this
    };
    inner();
  }
};
```

---

## Best Practices

1. **Use `const` by default**, `let` when needed
2. **Avoid `var`** — confusing scope rules
3. **Minimize global variables**
4. **Keep scopes small** — easier to reason about
5. **Use modules** for isolation

---

## See Also

- `hoisting.md` — Declaration hoisting
- `closures.md` — Scope and closures
