# Pre-commit Hooks

## Setup

After pulling this change:

```bash
npm install
```

Husky installs automatically.

## What It Does

Every commit runs:
- ESLint: checks and auto-fixes issues
- Prettier: formats code
- Commit validation: checks message format

## Commit Message Format

Format: `type(scope): subject`

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Code style
- refactor: Code refactoring
- test: Tests
- chore: Build/tools
- perf: Performance
- ci: CI/CD
- build: Build system

Examples:
```bash
git commit -m "feat: add dark mode toggle"
git commit -m "fix(api): handle null response"
git commit -m "docs: update API examples"
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Hook not running | Run `npm install` |
| Permission denied | `chmod +x .husky/*` |
| Bypass hooks (emergency) | `git commit --no-verify` |

## Documentation

[Husky docs](https://typicode.github.io/husky/)
