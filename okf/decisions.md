---
type: Reference
description: Design decisions evident in the gh-my-issues code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Plain JavaScript, no build, no dependencies, `@grant none`. Source: AGENTS.md.
- Link to GitHub's own `/issues` page instead of building a query.
- Clone a native header item so the button matches GitHub styling.
- A fixed element id prevents duplicates on remount.
- `@updateURL` and `@downloadURL` point at raw `main`; bump `@version` when behaviour changes.
