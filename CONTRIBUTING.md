# Contributing to ARA 2613 — Seasons Chronicler · Rivers

Thank you for helping this local-first, trilingual (EN/PT/ES) earth and climate agent grow. Contributions that improve seasonal phenology, dated observations, year-to-year comparison and honest anomaly reporting are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` directly, with no server, account, tracker or network dependency for core features. Store user data only in the browser.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. Update all three languages in the same change, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Dates or it didn't happen:** chronicle entries need a date, place and observer method. Distinguish observation, memory and official record, and never present phenology as a forecast.
- **Small, focused changes:** one topic per commit or pull request, with a clear message.

## Before you submit
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass. The suite verifies repository structure and trilingual parity; extend it when you add files or language strings.
2. Open `index.html` and try the feature in EN, PT and ES.
3. Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` and `examples/scenarios.md` in all three languages.

## Style
- Plain HTML, CSS and JavaScript; no build step.
- Accessible markup: labels, contrast and keyboard-friendly controls.
- Specific, real content: name the season, species or ice event, gauge reading and comparison year you describe.

## Reporting problems
Open an issue with language, browser, steps to reproduce and expected behaviour. For seasonal records, cite the dated source we should follow.
