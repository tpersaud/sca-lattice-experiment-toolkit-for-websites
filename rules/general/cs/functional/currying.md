# Currying and Partial Application

Transform functions to accept arguments one at a time.

---

## Definitions

**Currying**: Transform f(a, b, c) into f(a)(b)(c)

**Partial Application**: Fix some arguments, get new function

---

## Currying

```javascript
// Regular function
function add(a, b, c) {
  return a + b + c;
}
add(1, 2, 3);  // 6

// Curried version
function addCurried(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}
addCurried(1)(2)(3);  // 6

// Arrow syntax
const addCurried = a => b => c => a + b + c;
```

---

## Auto-Curry Utility

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...more) => curried(...args, ...more);
  };
}

const add = curry((a, b, c) => a + b + c);

add(1, 2, 3);    // 6
add(1)(2)(3);    // 6
add(1, 2)(3);    // 6
add(1)(2, 3);    // 6
```

---

## Partial Application

```javascript
// Using bind
function greet(greeting, name) {
  return `${greeting}, ${name}!`;
}

const sayHello = greet.bind(null, 'Hello');
sayHello('Alice');  // 'Hello, Alice!'

// Partial utility
function partial(fn, ...preset) {
  return (...later) => fn(...preset, ...later);
}

const sayHello = partial(greet, 'Hello');
sayHello('Bob');  // 'Hello, Bob!'
```

---

## Practical Examples

### Configuration

```javascript
// Curried API client
const api = baseUrl => endpoint => options => 
  fetch(`${baseUrl}${endpoint}`, options);

const myApi = api('https://api.example.com');
const getUsers = myApi('/users');
const postUser = myApi('/users');

await getUsers({ method: 'GET' });
await postUser({ method: 'POST', body: JSON.stringify(user) });
```

### Event Handlers

```javascript
// Curried handler
const handleChange = field => event => {
  setFormData(prev => ({
    ...prev,
    [field]: event.target.value
  }));
};

// Usage in React
<input onChange={handleChange('email')} />
<input onChange={handleChange('password')} />
```

### Validation

```javascript
const minLength = min => str => str.length >= min;
const maxLength = max => str => str.length <= max;
const matches = regex => str => regex.test(str);

const isValidPassword = str => 
  minLength(8)(str) && 
  maxLength(100)(str) && 
  matches(/[A-Z]/)(str) &&
  matches(/[0-9]/)(str);
```

### Filtering

```javascript
const filter = predicate => arr => arr.filter(predicate);
const map = transform => arr => arr.map(transform);
const prop = key => obj => obj[key];
const equals = value => x => x === value;

const getActiveUserNames = pipe(
  filter(item => prop('active')(item) === true),
  map(prop('name'))
);

// Or more point-free
const isActive = pipe(prop('active'), equals(true));
const getName = prop('name');

const getActiveUserNames = pipe(
  filter(isActive),
  map(getName)
);
```

---

## Currying vs Partial Application

| Currying | Partial Application |
|----------|---------------------|
| Always unary functions | Any number of arguments |
| f(a)(b)(c) | f(a, b) with c fixed |
| Complete transformation | One-time fix |

---

## Benefits

- **Reusability** — Create specialized functions
- **Composition** — Works well with pipe/compose
- **Configuration** — Inject dependencies early
- **Point-free** — Cleaner function definitions

---

## See Also

- `composition.md` — Using curried functions
- `pure-functions.md` — Functions to curry
