# Contributing to ARA 2786 — Field Biologist · Bats

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for field biology work with bats. Welcome contributions include survey protocols, identification characters, acoustic parameters, translations, accessibility fixes and tests.

## Ground rules
- **Local-first, always.** No accounts, no analytics, no network calls, no tracking. Data stays in the browser (`localStorage` under the `ara2786:` namespace).
- **i18n parity.** Every user-facing string must exist in English, Português (pt-BR) and Español in the same change, including the three READMEs and `docs/guide.md`.
- **Scientific honesty.** Separate diagnostic characters from impressions, record confidence and alternatives, and never present the tool as a substitute for permits, training or expert verification.
- **Wildlife ethics.** Never encourage handling bats, entering closed roosts, or publishing exact sensitive locations. Promote decontamination between sites.

## Development
1. Open `index.html` in a browser — there is no build step.
2. Make your change, keeping the page self-contained.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

All tests must pass; extend `tests/run.mjs` for new behaviour and its EN/PT/ES strings.

## Commits and pull requests
Use small, focused commits with clear messages. Describe what changed, why, and how you tested it. Never include real roost coordinates, permit numbers or personal data in commits, issues or screenshots.

## Translations
Native-speaker review is valued. Prefer field terminology local bat workers use (for example *levantamento* / *muestreo* for survey, *abrigo* / *refugio* for roost) and keep scientific names in italics.
