# Folder Structure Rules

## Project Scaffold

```
project/
├── public/
│   └── index.html
├── src/
│   ├── css/
│   │   └── main.css
│   └── js/
│       ├── main.js
│       └── [feature]/
│           ├── index.js
│           └── [module].js
├── assets/
└── docs/
    └── rules/
```

## Barrel File Convention

Every folder with 2+ exports gets an `index.js` that re-exports all.

## Depth Limit

Max 3 levels from `src/`.
