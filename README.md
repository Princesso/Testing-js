# Testing-js

A small Jest practice project. `functions.js` exports `add`, which returns the sum of two numbers, and `isNull`, which returns `null`. `functions.test.js` checks both.

The default branch `master` was left at the initial commit, where `functions.js` is empty and the test script exits with an error. The finished functions and tests were on the `develop` branch, and this project now includes them.

## Requirements

- Node.js 22 or newer (see `.nvmrc`)
- npm

## Setup

```bash
nvm use        # optional, picks up .nvmrc
npm ci
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm test` | Runs the Jest tests |

## Continuous integration

GitHub Actions runs `npm ci`, `npm test` and `npm audit` on Node.js 22 and 24 for pushes and pull requests targeting `master`.
