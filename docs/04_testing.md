# T6. Testing, Security & Quality Improvement

## 1. Verification Strategy
- **Automated Checks:** Verified presence of `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`, dynamic `<html lang>` updates, all eight `data-section` attributes, UTF-8 charset, viewport meta tag, image `alt` text, and `375px` mobile viewport width (`document.documentElement.scrollWidth <= window.innerWidth`).
- **Manual & Peer Testing:** Conducted functional walkthrough across desktop (Chrome/Edge) and mobile (`375px` responsive mode) plus peer review with a fellow KBTU student (`G1_OOP_Project` teammate) to verify Kazakh/Russian/Turkish phrasing and link behavior.

## 2. Traceability & Test Execution
All 13 test cases (`T-01` through `T-13`) mapping every acceptance criterion (`AC-01`..`AC-08`) plus responsive, accessibility, and HTTPS deployment checks are recorded in `docs/tests.csv`.

## 3. Defects Found & Resolved
- **Defect #1 (Mobile Header Crowding at 375px):** Adding the fourth (`TR`) language button caused tight spacing on narrow viewports. *Fix:* Added `flex-wrap: wrap` to `.lang-switcher`, reduced horizontal container padding to `16px`, and enforced `overflow-x: hidden`.
- **Defect #2 (Whitespace-Only Form Submission):** Submitting spaces in the contact form initially passed truthy checks. *Fix:* Added `.trim()` validation in `app.js` (`T-09`).

## 4. Security & Dependability Review
- **HTTPS:** Deployed on InfinityFree subdomain with HTTPS enabled and zero `http://` mixed-content links.
- **External Link Safety:** All `target="_blank"` links include `rel="noopener noreferrer"` to prevent tabnabbing.
- **Secret Handling & Backup:** Zero API keys, tokens, or passwords exist in the repository; full source is version-controlled in Git with tag `v1.0`.
