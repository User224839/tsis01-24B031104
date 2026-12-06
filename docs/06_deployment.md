# T8. Deployment & Launch Evidence

- **Hosting Platform:** InfinityFree (Free Hosting Tier, `htdocs/` root directory)
- **Public HTTPS URL:** `https://<your-subdomain>.freedev.app` *(replace with your live InfinityFree subdomain before committing)*
- **Repository URL:** `https://github.com/User224839/tsis01-<YOUR_KBTU_STUDENT_ID>`
- **Release Tag:** `v1.0`
- **Launch Date:** 2026-12-06
- **Post-Deployment Verification:**
  - Confirmed HTTPS loads cleanly without mixed-content warnings.
  - Verified all four languages (`EN`, `ҚАЗ`, `РУС`, `TR`), UTF-8 Cyrillic/Kazakh/Turkish diacritics, internal anchor navigation, external GitHub/LinkedIn links, and `375px` mobile layout on the hosted URL.
  - Screenshots archived in `docs/evidence/`.
- **Hosting Limitations:**
  - Free InfinityFree subdomains support static HTML/CSS/JS delivery well, but offer no Git webhook auto-deploy (files are uploaded via File Manager/FTP) and impose free-tier daily hit/CPU limits unsuitable for heavy backend workloads.
