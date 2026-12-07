---
type: Reference
description: Local checks for gh-my-issues and their observed output.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repository root. Node.js is the only requirement.

## Syntax check

```sh
node --check gh-my-issues.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Fake-DOM tests

```sh
node --test navigation.test.cjs
```

Healthy output ends with `ℹ fail 0`. Observed 2026-12-07: `ℹ tests 34`, `ℹ pass 13`, `ℹ fail 21`. The suite expects ownership and repair behaviour that the 1.0.0 script lacks. [GUESS] The tests came from the v1.0.4 fix (commit e7063f5) and the script was reset to 1.0.0 in commit 45ab997.

## Live check

Install the script, open GitHub and confirm the header link opens `https://github.com/issues`. Not automated.
