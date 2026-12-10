---
type: Reference
description: Local checks for gh-my-issues and their observed output.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-10}
---

# Commands

Run from the repository root. Node.js is the only requirement.

## Syntax check

```sh
node --check gh-my-issues.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-10.

## Fake-DOM tests

```sh
node --test navigation.test.cjs
```

Healthy output ends with `ℹ tests 34`, `ℹ pass 34`, `ℹ fail 0`. Verified 2026-12-10 against `gh-my-issues.user.js` (v1.0.7).

## Live check

Install the script, open GitHub and confirm the header link opens `https://github.com/issues`. Not automated.
