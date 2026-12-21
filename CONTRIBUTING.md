# Contributing to ARA 2943 — Everyday Guide · Shopping

Thanks for improving ARA 2943, a local-first, trilingual (EN/PT/ES) Everyday Guide agent for Shopping. Welcome: seasonal guidance, unit-price rules, daily/weekly rhythm logic, translation fixes, new scenarios in `examples/scenarios.md`.

## Principles
- **Local-first:** no accounts, servers, analytics or network calls. Routines, lists and budgets stay in the browser.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one, update all three; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Single-file app:** the agent lives in `index.html`, dependency-free, offline after first load.
- **Practical guidance:** advice must be concrete, seasonal and budget-aware — never pushy or salesy.

## Development
1. Open `index.html` or serve the folder statically.
2. Edit `index.html`, `docs/guide.md` or `examples/scenarios.md`.
3. Run tests before committing:

```bash
node tests/run.mjs
```

CI runs the same command on push and pull request.

## Pull requests
- One topic per PR; explain the everyday benefit in any of the three languages.
- Confirm `node tests/run.mjs` passes; note manual checks (browser, language, seasonal data).
- Update `CHANGELOG.md` under "Unreleased" for behaviour changes.

## Translations
Use everyday vocabulary — daily/diário/diario, seasonal/da estação/de temporada, budget/orçamento/presupuesto — with locale-aware units and currency.
