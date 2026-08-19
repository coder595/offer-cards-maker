# Contributing to Offer Card Maker

Thanks for your interest in improving this project! Contributions of all kinds are welcome — bug reports, ideas, docs, and code.

## Guiding principle

**Keep it single-file and build-free.** The entire app lives in `index.html` (HTML + CSS + vanilla JavaScript). No frameworks, no bundlers, no dependencies, no network calls. That simplicity is the whole point — anyone can download one file and use it offline. Please don't add a build step or external libraries.

## Ways to contribute

- **Report a bug** — open an issue with steps to reproduce (see the bug template).
- **Suggest a feature** — open an issue describing the use case (see the feature template).
- **Send a fix or feature** — open a pull request.

## Development

There is nothing to install.

1. Fork the repo and clone your fork.
2. Create a branch: `git checkout -b short-description`.
3. Edit `index.html`.
4. Open `index.html` in a browser to test. To preview locally over HTTP (optional):
   ```
   python3 -m http.server 8080
   # then visit http://localhost:8080
   ```

## Testing checklist (please run before opening a PR)

- [ ] Add a single card, edit it, duplicate it, and remove it.
- [ ] Bulk-add several lines, including one with a **numeric code** (e.g. `Toilet, 3766, 20.900`) and one with **no code** (e.g. `Lamp, , 0.850`).
- [ ] Try a **very long product name** and a **large price** — both should auto-fit without clipping.
- [ ] Check each badge mode: Auto, None, a preset, and Custom.
- [ ] **Print to PDF** at A5 / Landscape / margins None / background graphics on, and confirm the cards look correct.
- [ ] Reload the page and confirm autosave restored your cards; test Export then Import.
- [ ] No errors in the browser console.

## Code style

- Match the existing style in `index.html` (2-space indentation, `var`/function style already used).
- Keep the JavaScript inside the single IIFE at the bottom of the file.
- Keep colors and sizing in the CSS `:root` tokens where practical.
- Prefer small, focused changes with clear commit messages.

## Pull requests

- Describe **what** changed and **why**.
- Include a **before/after screenshot** for any visual change.
- Reference any related issue (e.g. `Closes #12`).
- One logical change per PR where possible.

## Reporting security or privacy concerns

This tool stores data only in the browser and makes no network requests. If you find anything that breaks that promise, please open an issue describing it.

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE.md).
