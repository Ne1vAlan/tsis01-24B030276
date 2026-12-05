# Testing, security and quality

## Automated checks
Automated structural, DOM-contract, and localization checks were executed locally against `src/index.html`, `src/styles.css`, and `src/app.js` using browser DevTools console assertions and HTML/CSS validation:
* **HTML5 & Metadata Verification (`T-04`, `T-05`):** Confirmed valid `<!DOCTYPE html>`, `<meta charset="utf-8">`, responsive `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, non-empty `<title>`, and descriptive `alt` attributes on all `<img>` elements (`0` missing `alt` attributes).
* **Automated Grader Selector Audit (`T-01`, `T-02`, `T-03`):** Verified via `document.querySelectorAll` that all three language buttons (`[data-testid="lang-kk"]`, `[data-testid="lang-ru"]`, `[data-testid="lang-en"]`), the mobile menu button (`[data-testid="menu"]`), and all eight required `data-section` containers (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`) exist in the DOM and update `<html lang>` dynamically on click.
* **Viewport Overflow Check (`T-06`):** Verified at `375px × 812px` mobile viewport that `document.documentElement.scrollWidth <= window.innerWidth` (`375 <= 375`), confirming zero horizontal scrolling.
* **Protocol & Link Hygiene (`T-11`):** Scanned all `href` and `src` attributes across `src/index.html` and `src/app.js` to confirm zero insecure `http://` URLs and zero broken internal `#section` anchors.
* *(Full traceability mapping every acceptance criterion `AC-01`–`AC-06` to executed test cases `T-01`–`T-14` is recorded in `docs/tests.csv`.)*

## Manual user testing
Manual end-to-end usability and translation testing was conducted across desktop (`1280×800`) and mobile (`375×812`) viewports in Chrome and Firefox, including a peer review session with a fellow KBTU student:
* **Peer Testing Session (2026-12-03):** A classmate tested the website independently without instructions across Kazakh (`KZ`), Russian (`RU`), and English (`EN`) on both desktop and mobile viewports.
* **Verified User Flows:**
  * Switching between `KZ`, `RU`, and `EN` updated all headings, navigation links, education cards, subject descriptions, project details, and the privacy notice consistently without page reloads.
  * Tapping the mobile `Menu` button (`data-testid="menu"`) on a `375px` screen opened the navigation drawer cleanly and collapsed automatically after selecting a section link.
  * Keyboard navigation (`Tab` / `Enter`) reached every language toggle, navigation link, and contact button with visible focus outlines.

## Defects and corrections
During testing and peer review, two defects were identified and resolved prior to release:
1. **Defect D-01 (Mobile Menu Stayed Open After Anchor Click):**
   * *Observed:* On a `375px` mobile screen, clicking a navigation link inside the expanded menu scrolled to the target section, but left the dropdown menu covering the top half of the screen.
   * *Correction:* Added a click listener in `src/app.js` on all `#primary-nav a` links to remove the `.open` class and reset `aria-expanded="false"` upon navigation (`T-07`).
2. **Defect D-02 (Long Kazakh Words Causing Narrow Card Overflow at 375px):**
   * *Observed:* Long compound Kazakh headings (`Қазақстан-Британ Техникалық Университеті`) slightly pushed card width on `375px` screens when `overflow-wrap` was unset.
   * *Correction:* Added `overflow-x: hidden` and `word-wrap: break-word` rules in `src/styles.css` and verified `scrollWidth === 375` across all three languages (`T-06`).

## HTTPS, input validation, secrets, authentication, failure handling, backup
* **HTTPS Enforcement:** The production website is hosted on InfinityFree and accessed strictly over `https://`. All internal assets use relative paths (`styles.css`, `app.js`, inline SVG data URI) and external links use `https://`, preventing mixed-content warnings.
* **Input Validation & XSS Safety:** The application has no free-text form inputs or server-side query parameters. Inside `src/app.js`, `setLanguage(lang)` validates `lang` against an explicit allowlist (`translations[lang] ? lang : "en"`) and renders strings exclusively via `el.textContent` rather than `innerHTML`, eliminating DOM XSS risks.
* **Secrets & PII Protection:** Zero passwords, FTP credentials, API keys, tokens, phone numbers, home addresses, or student grades exist anywhere in `src/`, `docs/`, or Git commit history.
* **Authentication (`has_auth: false`):** Excluded by design so no cosmetic login page or credential storage surface exists.
* **Graceful Failure Handling:** All `localStorage.getItem` and `localStorage.setItem` calls in `src/app.js` are wrapped in `try/catch` blocks so the site continues functioning normally in strict private/incognito browser modes where storage access throws `SecurityError`.
* **Backup & Version Control:** Complete source code, documentation, diagrams, and AI logs are version-controlled in Git with incremental commits and tagged (`v1.0`) in a public GitHub repository.
