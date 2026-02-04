# README Standards

## Purpose

A README is the **first thing anyone sees**. It should answer:

1. What is this?
2. How do I run it?
3. How is it organized?

---

## Required Sections

### Minimal README (Small Projects)

````markdown
# Project Name

Brief description of what this project does.

## Quick Start

```bash
npm install
npm run dev
```
````

## License

MIT

````

### Standard README (Most Projects)
```markdown
# Project Name

Brief description. What problem does it solve? Who is it for?

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Open in browser
open http://localhost:3000
````

## Prerequisites

- Node.js 20+
- npm 10+

## Installation

```bash
git clone https://github.com/user/project.git
cd project
npm install
cp .env.example .env
# Edit .env with your values
npm run dev
```

## Environment Variables

| Variable       | Required | Description          |
| -------------- | -------- | -------------------- |
| `API_URL`      | Yes      | Backend API endpoint |
| `ANALYTICS_ID` | No       | Google Analytics ID  |

## Available Scripts

| Script          | Description              |
| --------------- | ------------------------ |
| `npm run dev`   | Start development server |
| `npm run build` | Create production build  |
| `npm run test`  | Run tests                |
| `npm run lint`  | Lint code                |

## Project Structure

```
src/
├── css/           # Stylesheets
├── js/            # JavaScript modules
│   ├── main.js    # Entry point
│   └── components/
└── assets/        # Static assets
```

## Usage

Brief examples of how to use the project.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT - see [LICENSE](LICENSE) for details.

````

---

## Comprehensive README (Open Source / Team Projects)

```markdown
# Project Name

[![Build Status](https://img.shields.io/badge/build-passing-green)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()

Brief description. What problem does it solve?

## Features

- Feature 1
- Feature 2
- Feature 3

## Demo

[Live Demo](https://example.com) | [Screenshots](#screenshots)

## Quick Start

```bash
npm install
npm run dev
````

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Contributing](#contributing)
- [License](#license)

## Installation

### Prerequisites

- Node.js 20+
- npm 10+

### Steps

```bash
git clone https://github.com/user/project.git
cd project
npm install
```

## Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

| Variable  | Required | Default | Description |
| --------- | -------- | ------- | ----------- |
| `API_URL` | Yes      | -       | Backend API |
| `PORT`    | No       | 3000    | Server port |

## Usage

### Basic Example

```javascript
import { something } from 'project';

something.doThing();
```

### Advanced Example

```javascript
// More complex usage
```

## API Reference

### `functionName(param)`

Description of what it does.

**Parameters:**

- `param` (string) - Description

**Returns:** Description of return value

**Example:**

```javascript
functionName('value');
```

## Project Structure

```
project/
├── public/          # Static files
├── src/
│   ├── css/         # Styles
│   ├── js/          # JavaScript
│   └── assets/      # Images, fonts
├── docs/            # Documentation
├── tests/           # Test files
└── README.md
```

## Scripts

| Script   | Description                        |
| -------- | ---------------------------------- |
| `dev`    | Development server with hot reload |
| `build`  | Production build                   |
| `test`   | Run test suite                     |
| `lint`   | Check code style                   |
| `format` | Auto-format code                   |

## Testing

```bash
npm test
```

## Deployment

```bash
npm run build
# Deploy dist/ folder to hosting
```

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.

## License

MIT - see [LICENSE](LICENSE) for details.

## Acknowledgments

- Library X for Y
- Person Z for inspiration

````

---

## Section Guidelines

### Title
- Use the actual project name
- No need for "README" in the title

### Description
- One sentence: what it does
- Second sentence: who it's for or why it exists
- Keep it under 3 sentences

### Quick Start
- Absolute minimum to run the project
- Should work on a fresh clone
- 3-5 commands max

### Prerequisites
- List required software with versions
- Link to installation guides if complex

### Environment Variables
- Use table format
- Mark required vs optional
- Don't include actual secret values

### Project Structure
- Use tree format
- Only show important directories
- Brief comment on each

---

## Formatting Rules

### Use Fenced Code Blocks
```markdown
```bash
npm install
````

```

### Use Tables for Data
| Column | Column |
|--------|--------|
| Value | Value |

### Use Badges Sparingly
Only include badges that are useful:
- Build status
- Version
- License

### Keep It Updated
README should reflect current state, not aspirational features.

---

## What NOT to Include

- Long explanations (link to docs instead)
- Outdated information
- Every single file in structure
- Internal notes
- TODO lists (use issues)
- Commit history

---

## Checklist

- [ ] Project name and description
- [ ] Quick start (install + run)
- [ ] Prerequisites listed
- [ ] Environment variables documented
- [ ] Available scripts listed
- [ ] Basic project structure shown
- [ ] License specified
- [ ] All code blocks have language specified
- [ ] Links work
- [ ] No outdated information
```
