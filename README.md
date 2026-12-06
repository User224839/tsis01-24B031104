# TSIS #01 — Personal Academic & Engineering Portfolio

**Author:** Nurdaulet Serikbay (Серікбай Нұрдәулет Нұрғалиұлы)  
**University:** Kazakh-British Technical University (KBTU) — Major: ВТиПО (Software & Hardware Engineering)

## Scope
A static, responsive, multilingual (`kk`, `ru`, `en`, plus `tr`) personal portfolio built through a documented vibe-coding engineering workflow and hosted over HTTPS on InfinityFree.

## Repository Structure
- `src/` — Production website files (`index.html`, `styles.css`, `app.js`, `emblem.svg`) uploaded to InfinityFree `htdocs/`.
- `docs/` — Requirements, privacy/ethics review, architecture/UML design, testing logs, AI review, deployment evidence, reflection, and checkpoints.
- `ai/` — Six documented AI exchanges (`exchange-01.md` through `exchange-06.md`).
- `submission/` — Final submission artifacts (`01_Report.pdf`, `02_Source.txt`, `03_AI_Evidence.pdf`, `04_Demo.txt`, `05_presentation.pptx`).

## Commands & Local Verification
```bash
python3 -m http.server 8000 --directory src
```

## Coding Conventions & Acceptance Criteria
- Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) with `data-section` markers (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`).
- Language switcher buttons with `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"` (and `lang-tr`), dynamically updating `<html lang>` and `localStorage`.
- Zero horizontal overflow at `375px` viewport width; all external assets and links strictly HTTPS.
