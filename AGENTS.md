# AGENTS.md — Repository & Engineering Instructions

## Scope & Constraints
- Build a static multilingual personal portfolio (`kk`, `ru`, `en`, `tr`) for KBTU Software Engineering TSIS #01.
- Never hardcode secrets, credentials, phone numbers, home addresses, student grades, or private documents.
- Do not add paid dependencies, tracking scripts, or insecure `http://` resources.

## Automated Checker Markers (Mandatory)
- Language buttons must retain `data-testid="lang-kk"`, `data-testid="lang-ru"`, and `data-testid="lang-en"`.
- Switching language must update `document.documentElement.lang` (`kk`, `ru`, `en`, `tr`).
- Content sections must retain `data-section` attributes: `intro`, `education`, `subjects`, `projects`, `activities`, `plans`, `contact`, `privacy`.
- Every `<img>` must include a descriptive `alt` attribute.
- Layout must render cleanly with zero horizontal scroll at `375px` width.

## Acceptance Criteria Summary
- All 8 Functional Requirements (`FR-01`..`FR-08`) and 6 Non-Functional Requirements (`NFR-01`..`NFR-06`) verified in `docs/tests.csv`.
