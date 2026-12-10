---
type: Architecture
description: How gh-my-issues.user.js injects and keeps the My issues link.
tags: [userscript, github, dom]
generated: {by: claude-code, at: 2026-12-10}
---

# Architecture

- One IIFE in `gh-my-issues.user.js`, version 1.0.7, `@grant none`, matches `https://github.com/*`.
- Ownership tracking uses `data-chirag-nav-id="chirag-my-issues-link"` on the wrapper (or direct anchor) and `Symbol.for('chirag-my-issues-link:owned-link')` on the anchor, so unowned lookalikes and sibling userscripts are left untouched.
- Fast path: if `#chirag-my-issues-link` is already mounted inside an owned node with the expected `href` and label, `mount()` returns without querying the document; if its `href` or label drifted, it repairs them in place.
- Reconciliation cleans up stale wrappers carrying this script's `data-chirag-nav-id` and restores lost ids on owned links.
- Header discovery checks `.AppHeader-nav`, then `nav[aria-label="Global"]`, then `header nav`, choosing the first non-foreign `ul`/`ol` inside it (or the nav itself).
- Cloning shallow-clones the first native `a[href]` (excluding `.chirag-gh-nav-button`) and its host `li`, strips non-`class` attributes and `active`/`selected` classes, and sets id, `href` `https://github.com/issues`, text, and title `My issues`.
- A `MutationObserver` on `document.documentElement` calls `mount()` on DOM changes so the link returns after client-side navigation.
