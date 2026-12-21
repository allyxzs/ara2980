# Contributing to ARA 2980 — Host · Reading at Home

Thank you for helping improve this local-first, trilingual home reading agent.

## Ground rules
- **Local-first:** the page must work from `index.html` with no account, backend, tracking, or required network calls. User data stays in `localStorage` under the `ara2980:` namespace, with export/clear controls.
- **i18n parity:** every user-visible string must exist in English, Portuguese (pt-BR), and Spanish with the same keys and comparable meaning. Update `README.md`, `README.pt-BR.md`, and `README.es.md` together when behaviour changes.
- **Accessibility:** keep semantic HTML, visible focus, sufficient contrast, keyboard operation, and labels for all controls.
- **Small, specific changes:** one concern per commit; describe the reader/hosting situation your change helps.

## Develop and test
1. Open `index.html` in a browser (or serve the folder with any static server).
2. Try the full flow in EN, PT, and ES, including reload persistence and clearing saved data.
3. Run the test suite before committing:

```sh
node tests/run.mjs
```

CI runs the same command on push and pull requests. Do not commit secrets, personal reading lists, or generated files.

## Pull requests
Explain what changed, why it helps a Host preparing a reading session at home, how you tested it, and confirm i18n parity (EN/PT/ES) plus `node tests/run.mjs` passing.
