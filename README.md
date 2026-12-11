# ERESOLVE Reader

Paste an npm `ERESOLVE` error and read it plainly: which package wants which version, who asked for each side, and the fixes in order of safety.

**Live:** https://thiraphat-ps-dev.github.io/eresolve-reader/

One HTML file. No build step, no dependencies, no network requests.

## What it does

npm reports a peer dependency conflict as three indented lists: what it found, what it could not resolve, and sometimes a conflicting version. ERESOLVE Reader turns that into one card per conflict.

- **One sentence first.** For example: react-beautiful-dnd 13.1.0 needs react `^16.8.5 || ^17.0.0`, but 18.3.1 is what the rest of the tree uses.
- **Which way the gap goes.** It checks the installed version against the range and says whether it is too new, too old, or between the allowed versions, with the allowed majors drawn next to the installed one.
- **Who asked for each side.** Both sides are shown as a path from your project down to the package, including dev, peer and optional peer links. Other dependents that the installed version does not satisfy are marked.
- **Fixes, safest first.** Update the package that is behind (or the top-level package that brings it in), move the shared package, add an `overrides` entry, and `--legacy-peer-deps` last, each with a command to copy and a note on what it costs. If moving the shared package would break another dependent listed in the error, it says which.
- **Several conflicts at once.** Output from `--force` often prints many warnings about the same package. They are grouped, repeated blocks are counted once, and a table shows whether one version would satisfy everyone.

## Input it understands

- `npm ERR!` (npm 7 to 9) and `npm error` (npm 10 and later) output
- `npm WARN ERESOLVE overriding peer dependency` warnings, as printed with `--force` or for conflicts deeper in the tree
- The `eresolve-report.txt` file npm points to
- CI logs that put a timestamp or other prefix before each line

Lines that are not part of a conflict are ignored, so you can paste a whole log.

## Limits

- It reads the error text only. It does not contact the npm registry and never sees your package.json, so it cannot say which newer versions exist. The first fix always starts with a command that checks.
- npm shortens long lists (`3 more (…)`). The ranges of those packages are not in the text and cannot be checked.
- Ranges that are not semver (git URLs, tags such as `latest`, `workspace:`) are shown as they are, without the version comparison.
- The `overrides` fix needs npm 8.3 or later.
- The message format is not a stable API. The patterns were checked against npm 10.9 output and the older `npm ERR!` layout.
- pnpm and Yarn report peer problems in other formats, which are not read yet.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4183
```

## License

MIT
