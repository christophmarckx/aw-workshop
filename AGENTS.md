# AI Agent Guide for aw-workshop

## Project Overview
This is a Node.js workshop project demonstrating a simple calculator utility with intentional bugs for learning purposes. The codebase follows a minimal structure with source code in `sample project/` subdirectory.

## Project Structure
```
sample project/
├── src/          # Source code (CommonJS modules)
├── test/         # Tests using Node.js native test runner
└── .github/      # CI/CD workflows
```

## Testing Workflow
- **Run tests**: `npm test` (uses Node.js built-in test runner `node --test`)
- **No dependencies**: Project uses zero npm dependencies - relies on Node.js native features
- Tests use native `node:test` and `node:assert` modules (not Jest, Mocha, etc.)
- Test files follow pattern `test/*.test.js` and import from `../src/`

## Code Conventions
- **Module system**: CommonJS (`module.exports` / `require()`)
- **Intentional bugs**: Code contains documented bugs for workshop purposes (see `calculator.js` line 6-7 comment)
- **No transpilation**: Plain JavaScript, no build step required
- **Node version**: CI runs on Node 20 (see `.github/workflows/ci.yml`)

## Key Files
- `sample project/src/calculator.js` - Main implementation with known bugs
- `sample project/test/calculator.test.js` - Test suite that catches bugs
- `sample project/package.json` - Minimal config with single test script

## When Making Changes
1. Check if bugs are intentional (marked with `// BUG:` comments) before fixing
2. Run `npm test` from `sample project/` directory (not workspace root)
3. Tests will fail if bugs exist - this may be expected for workshop exercises
4. No build step needed - edit and test directly

## CI/CD
- GitHub Actions runs on push to `main` and PRs
- Single job: checkout, setup Node 20, run `npm test`
- Tests run without installing dependencies (none exist)

