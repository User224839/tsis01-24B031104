# T3. Software Design & Architecture

## 1. Sitemap & Navigation
Single-page architecture (`index.html`) with sticky top navigation linking to eight semantic sections (`#intro`, `#education`, `#subjects`, `#projects`, `#activities`, `#plans`, `#contact`, `#privacy`) plus a persistent language bar (`EN`, `ҚАЗ`, `РУС`, `TR`).

## 2. Low-Fidelity Wireframes (Desktop & Mobile)
- **Desktop (`>= 768px`):** Sticky single-row header (`Brand` left, `6 section links` center, `4 language buttons` right) -> 2-column hero (`Intro text + CTAs` left, `emblem.svg` right) -> vertically stacked `960px` max-width cards -> 2-column subcards where applicable -> footer.
- **Mobile (`375px`):** Wrapped sticky header (`Brand` + `Language buttons` top row, wrapped `Nav links` below) -> single-column stacked hero -> full-width cards with `16px` horizontal padding -> single-column contact form.

## 3. Architecture, Language Switching & Storage
- **Separation of Concerns:** `index.html` defines semantic structure and `data-section` / `data-testid` hooks; `styles.css` manages responsive layout via CSS custom properties and Flexbox; `app.js` holds the `translations` dictionary and DOM updater.
- **Language-Switching Mechanism:** Clicking any `.lang-btn` triggers `setLanguage(lang)`, which updates `document.documentElement.lang`, toggles `.active` button states, replaces text nodes by element ID, updates `<title>` and `<meta name="description">`, and persists the preference in `localStorage` (`tsis01_lang`) wrapped in `try/catch` for restricted browser contexts.

## 4. Design Decisions & Trade-Offs
1. **Client-Side Vanilla JS Dictionary vs. Separate HTML Pages per Language (`en/`, `kk/`, `ru/`, `tr/`):**
   - *Decision:* Single `index.html` with a structured `translations` object in `app.js`.
   - *Trade-off:* Eliminates duplicating markup across four HTML files and guarantees structural parity across languages, at the slight cost of requiring JavaScript for dynamic switching (mitigated by providing complete English fallback content in the initial HTML).
2. **Local Client-Side Form Validation vs. External Form Backend (PHP Mailer / Third-Party API):**
   - *Decision:* Local JavaScript validation with `aria-live` feedback and direct links to public GitHub/LinkedIn profiles.
   - *Trade-off:* Visitors cannot send emails directly from the static page, but it completely prevents spam, avoids exposing a personal email address, and requires zero server-side secrets or PHP mail configuration on InfinityFree.

## 5. Editable UML Diagrams
Editable Mermaid sources are stored in `docs/diagrams/sequence.mmd` and `docs/diagrams/component.mmd`.
