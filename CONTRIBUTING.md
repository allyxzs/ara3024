# Contributing to ARA 3024 · Fantasy Guide

Thank you for helping the Fantasy Guide lead better journeys. This project is intentionally small: plain HTML, CSS and JavaScript in `index.html`, no build step, and documentation in three languages.

## Principles
- **Local-first:** no trackers, no analytics, no remote fonts and no network calls that send itineraries, party notes or choices anywhere. If a feature needs the network, it does not belong here.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. Update `README.md`, `README.pt-BR.md` and `README.es.md` together, and keep `docs/guide.md` trilingual.
- **Choices matter:** guides should present real forks with costs, not a single railroaded path.

## Making a change
1. Open `index.html` in a browser — that is the whole dev setup.
2. Keep commits small and specific, one concern per commit.
3. Run the test suite before pushing:

   ```bash
   node tests/run.mjs
   ```

   Node 20 is what CI uses (`.github/workflows/ci.yml`).
4. Manually check all three languages and the main flow: describe a traveler, outline a quest, refine the route, save locally and export a copy.
5. Open a pull request describing what changed, which languages were touched and how you tested. The Pages workflow (`.github/workflows/pages.yml`) deploys `main` to GitHub Pages.

## Resumo (PT)
Contribua mantendo o projeto local-first (sem rastreadores nem chamadas que enviem dados), com paridade i18n EN/PT-BR/ES, atualizando os três READMEs juntos e rodando `node tests/run.mjs` antes de enviar.

## Resumen (ES)
Contribuye manteniendo el proyecto local-first (sin rastreadores ni llamadas que envíen datos), con paridad i18n EN/PT-BR/ES, actualizando los tres README juntos y ejecutando `node tests/run.mjs` antes de enviar.
