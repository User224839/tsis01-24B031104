# T1. Requirements Baseline & Agile Plan

## 1. Target Audience & User Goals
- **Course Evaluators & Instructors (KBTU):** Verify traceable software engineering artifacts, multilingual completeness (`kk`, `ru`, `en`, `tr`), automated HTML marker compliance, and HTTPS deployment.
- **Peers & Potential Collaborators:** Explore completed coursework (`ВТиПО`), collaborative projects (`G1_OOP_Project`), and technical profiles on GitHub and LinkedIn.
- **Academic & Agribusiness Mentors:** Understand dual interests spanning software/hardware engineering, traditional Kazakh poetry/aitys/equestrian culture, and future goals in teaching or livestock entrepreneurship.

## 2. Project Scope, Constraints, Risks & Exclusions
- **In Scope:** Single-page responsive portfolio (`src/index.html`, `src/styles.css`, `src/app.js`, `src/emblem.svg`), 4-language client-side localization (`EN`, `ҚАЗ`, `РУС`, `TR`), local contact validation, privacy notice, and HTTPS hosting on InfinityFree.
- **Constraints:** Zero-budget hosting (InfinityFree free subdomain) and free-tier AI tooling; static frontend architecture without paid backend databases; strict deadline of December 6, 2026, 23:59 (UTC+5).
- **Exclusions:** No user authentication/login portal (eliminates credential-storage attack surface), no server-side database, and no publication of grades, phone numbers, home addresses, or student ID numbers.
- **Identified Risks & Mitigations:**
  - *Oversharing PII:* Mitigated by pre-publication content classification (`docs/02_content_privacy.md`).
  - *Machine-translation inaccuracy in Kazakh cultural terms (`шайыр`, `атбегі`, `сал-сері`, `көкпар`, `айтыс`):* Mitigated by manual native-speaker review and cultural adaptation across `kk`, `ru`, `en`, and `tr`.
  - *Mobile overflow at 375px:* Mitigated by flexible CSS wrapping (`flex-wrap: wrap`) and viewport testing.

## 3. Functional & Non-Functional Requirements
Full structured requirements, user stories (`US-01`..`US-08`), and `Given / When / Then` acceptance criteria (`AC-01`..`AC-08`) are maintained in `docs/requirements.csv` (8 FRs, 6 NFRs, 8 User Stories, 8 Acceptance Criteria across 2 iterations).

## 4. Prioritized Backlog & Iterations
- **Iteration 1 (Core Structure & Multilingual Content — Checkpoint #01/#02):** `FR-01` through `FR-06`, `NFR-01`, `NFR-03`, `NFR-06`. Delivered semantic HTML sections, CSS responsive layout, and full `en`/`kk`/`ru`/`tr` translation dictionary.
- **Iteration 2 (Validation, Privacy, Automated Markers & Launch — Checkpoint #03/#04/#05):** `FR-07`, `FR-08`, `NFR-02`, `NFR-04`, `NFR-05`. Added `data-testid` and `data-section` automated check hooks, local form validation with `aria-live`, SVG emblem with `alt` text, and InfinityFree HTTPS deployment.
