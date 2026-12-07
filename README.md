> Maintained in [chirag127/gh-my-issues-userscript](https://github.com/chirag127/gh-my-issues-userscript). [Install](https://raw.githubusercontent.com/chirag127/gh-my-issues-userscript/main/gh-my-issues.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# GitHub: My Issues Button

Adds a **My issues** button to GitHub's global header. It opens `https://github.com/issues`, GitHub's own page for every issue involving your account.

## Install

Install `gh-my-issues.user.js` with ScriptCat, Tampermonkey or Violentmonkey. The script needs no permissions (`@grant none`), makes no external requests and runs on `https://github.com/*`.

## Behaviour

- One link in the top navigation on every GitHub page.
- Re-attaches after GitHub's client-side navigation.
- No settings, no data collection.

## Update

`@updateURL` and `@downloadURL` point at raw `main`, so ScriptCat picks up new versions automatically.

## License

MIT

## Run

There is no build step. Install the `.user.js` file in a userscript manager and open any `https://github.com/*` page.

## Test

```sh
node --check gh-my-issues.user.js
node --test navigation.test.cjs
```

`node --check` checks syntax only. `navigation.test.cjs` runs the script against a small fake DOM. On 2026-12-07 it reported 34 tests, 13 pass, 21 fail. The tests target remount behaviour (ownership markers, stale cleanup) that the current 1.0.0 script does not have.

## Configuration

None. The link id, URL and label are constants at the top of the script.

## Project layout

- `gh-my-issues.user.js`: the script and install target.
- `gh-my-issues-userscript.user.js`: identical copy; the test file loads this one.
- `navigation.test.cjs`: `node:test` suite with a fake DOM.
- `AGENTS.md`: agent rules. `okf/`: knowledge bundle.
