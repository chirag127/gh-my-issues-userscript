---
type: Architecture
description: How gh-my-issues.user.js injects and keeps the My issues link.
tags: [userscript, github, dom]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `gh-my-issues.user.js`, version 1.0.0, `@grant none`, matches `https://github.com/*`.
- `mount()` exits if an element with id `chirag-my-issues-link` exists.
- It finds the header nav: `.AppHeader-nav`, then `nav[aria-label="Global"]`, then `header nav`.
- It clones the first link's `li` (or the link) so styling matches. Without one it builds a new `li` and `a`.
- It sets id, `href` `https://github.com/issues`, text and title `My issues`. It strips `data-hotkey`, `aria-current`, `data-selected-links` and `data-ga-click`.
- It appends to the nav if it is a `ul`, else the first inner `ul`, else the nav.
- A `MutationObserver` on `document.documentElement` calls `mount()` on every DOM change, so the link returns after client-side navigation.
- `gh-my-issues-userscript.user.js` is a byte-identical copy.
