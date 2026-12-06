# T7. Agentic Code Review & Verification

After generating the initial prototype, an AI code review was executed against the TSIS #01 requirements, automated DOM checker rules, accessibility standards, and privacy constraints.

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Add explicit `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"` attributes and `data-section` markers on all 8 sections for automated browser verification. | accepted | Required for deterministic automated grading scripts to locate language controls and content blocks reliably. | `src/index.html`, `docs/tests.csv` (`T-01`..`T-10`) |
| R-02 | Wrap `localStorage.getItem` and `localStorage.setItem` in `try/catch` blocks to prevent `SecurityError` in strict privacy/incognito modes. | accepted | Improves dependability and graceful degradation when browser storage is disabled. | `src/app.js` (`setLanguage` & init block) |
| R-03 | Add `rel="noopener noreferrer"` to all external GitHub and LinkedIn links opening in new tabs. | accepted | Prevents reverse tabnabbing security vulnerabilities on external links. | `src/index.html` (`#subjects`, `#projects`, `#contact`) |
| R-04 | Include a Kazakh-language cultural explanation alongside literal translations for `атбегі`, `шайыр`, and `сал-сері` instead of machine-translating them literally. | corrected | AI initially translated `атбегі` simply as "horse breeder" and omitted `сал-сері`; corrected to preserve authentic Kazakh cultural terminology across `kk`, `ru`, `en`, and `tr`. | `src/app.js` (`translations.en/kk/ru/tr.heroIntro`) |
| R-05 | Add a PHP backend script (`send_mail.php`) on InfinityFree to forward contact form submissions to a personal Gmail address. | rejected | Rejected because storing an email address or SMTP credentials in a public repository violates TSIS #01 privacy/security rules and introduces spam risk. | `docs/03_design.md` (Decision #2), `src/index.html` (`#privacy`) |
