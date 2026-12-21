# Contributing to ARA 2862 — Archivist · Manuscripts

Thank you for helping improve this local-first, trilingual history and heritage agent.

## Ground rules
- **Local-first:** the page must keep working from `index.html` without a server, account or network call. No trackers, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update all three in the same commit, keeping terms for fonds, series, reference codes and restrictions consistent.
- **Archival principles:** examples must respect provenance and original order, describe hierarchically, and apply access restrictions and privacy rules. Never include real restricted catalogue data.
- **Small commits:** one concern per commit with a clear message.

## Before you commit
1. Open `index.html` locally and switch through EN, PT and ES.
2. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   CI runs the same command on push and pull request.
3. Check `docs/guide.md` and `examples/scenarios.md` still agree across languages.

## Reporting problems
Open an issue with browser, language, workflow step, expected versus actual behaviour. Do not paste donor personal data or restricted finding-aid content.

## Português
Mantenha o caráter local-first, a paridade EN/PT/ES, a proveniência e a ordem original. Antes do commit, abra `index.html`, alterne os idiomas e execute `node tests/run.mjs`.

## Español
Mantenga el carácter local-first, la paridad EN/PT/ES, la procedencia y el orden original. Antes del commit, abra `index.html`, cambie de idioma y ejecute `node tests/run.mjs`.
