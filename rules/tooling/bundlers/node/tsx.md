# tsx

Run TypeScript directly in Node.js without compilation.

---

## Why tsx

- **No build step** — Run `.ts` files directly
- **Fast** — Uses esbuild under the hood
- **Watch mode** — Auto-restart on changes
- **ESM + CJS** — Supports both module systems

## When to Use

- ✅ Node.js development
- ✅ Express/Fastify servers
- ✅ CLI tools
- ✅ Scripts and utilities

---

## Installation

```bash
npm install -D tsx
```

---

## Usage

### Run File

```bash
npx tsx src/server.ts
```

### Watch Mode

```bash
npx tsx watch src/server.ts
```

### In package.json

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "start": "tsx src/server.ts"
  }
}
```

---

## Example: Express Server

```typescript
// src/server.ts
import express from 'express';

const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.json({ message: 'Hello from TypeScript!' });
});

app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});
```

```bash
npx tsx watch src/server.ts
```

---

## With Environment Variables

```bash
# Using dotenv
npx tsx -r dotenv/config src/server.ts

# Or with env file
npx tsx --env-file=.env src/server.ts
```

---

## Path Aliases

### tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

tsx respects tsconfig paths automatically.

---

## Comparison

| Tool | Speed | TypeScript | ESM | CJS |
|------|-------|------------|-----|-----|
| `tsx` | ⚡ Fast | ✅ | ✅ | ✅ |
| `ts-node` | 🐢 Slow | ✅ | ⚠️ | ✅ |
| `node --loader` | Medium | ⚠️ | ✅ | ❌ |

---

## vs ts-node

```bash
# ts-node (slower, more compatible)
npx ts-node src/server.ts

# tsx (faster, esbuild-based)
npx tsx src/server.ts
```

Use tsx unless you need specific ts-node features (like custom transformers).

---

## Production

For production, compile TypeScript instead of using tsx:

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

Or use `tsup` for bundled output.

---

## Debugging

### VS Code

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug with tsx",
      "type": "node",
      "request": "launch",
      "runtimeExecutable": "npx",
      "runtimeArgs": ["tsx", "${workspaceFolder}/src/server.ts"],
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

---

## See Also

- `tsup.md` — Bundle for production
- `../esbuild.md` — What tsx uses internally
