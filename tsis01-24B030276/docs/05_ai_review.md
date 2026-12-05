# AI workflow and agentic review

## Context given to the agent
To ensure structured, traceable, and constraint-compliant output during code generation and agentic code review, the AI assistant was provided with an explicit context package rather than vague one-line prompts:
1. **Repository Operating Rules (`AGENTS.md`):** Strict scope boundaries (`has_auth: false`, static HTML/CSS/JS only), forbidden actions (no secrets, no PII, no `http://` assets), and exact automated grading selectors (`data-testid="lang-kk"`, `lang-ru`, `lang-en`, `data-testid="menu"`, and all 8 `data-section` attributes).
2. **Requirements & Acceptance Criteria (`docs/01_requirements.md`, `docs/requirements.csv`):** Complete list of `FR-01`–`FR-08`, `NFR-01`–`NFR-06`, and Given/When/Then criteria `AC-01`–`AC-06`.
3. **Architecture & Design Constraints (`docs/03_design.md`):** Single-page multi-section layout, `375px` mobile-first responsive target, and centralized `data-i18n` dictionary architecture.
4. **Source Files (`src/index.html`, `src/styles.css`, `src/app.js`):** Full source code supplied during the review stage with instructions to audit against requirements, accessibility, security, and maintainability.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Add `aria-pressed` state synchronization on `.lang-btn` buttons and `aria-expanded` updates on `[data-testid="menu"]` to improve screen-reader accessibility. | accepted | Directly improves keyboard and screen-reader usability (`NFR-04`) without altering required `data-testid` selectors. | `src/index.html`, `src/app.js` (`setLanguage`, `T-10`) |
| R-02 | Wrap `localStorage.getItem` and `localStorage.setItem` calls in `try/catch` blocks so private browsing modes with blocked storage do not throw uncaught `SecurityError` exceptions. | accepted | Essential for graceful failure handling (`T-11`) in strict browser privacy configurations. | `src/app.js` (`setLanguage`, `DOMContentLoaded`, `T-11`) |
| R-03 | Close the mobile navigation drawer automatically when a user clicks an anchor link inside `#primary-nav` on narrow viewports. | accepted | Fixes mobile UX issue (`D-01`) where the expanded menu remained covering content after navigation on `375px` screens. | `src/app.js` (`nav.querySelectorAll("a")`, `T-08`) |
| R-04 | Use `innerHTML` when injecting translated strings from `translations` so bold formatting tags can be embedded inside paragraph strings. | corrected | Using `innerHTML` introduces unnecessary DOM XSS risk if strings are ever modified; kept `el.textContent` for safe plain-text rendering and separated semantic HTML elements instead. | `src/app.js` (`setLanguage` uses `el.textContent`, `T-11`) |
| R-05 | Add a simulated login modal (`has_auth: true`) with hardcoded demo credentials in `app.js` so visitors can preview a "private student area". | rejected | Violates `AGENTS.md` and assignment integrity rules: cosmetic login pages receive zero credit and committing test credentials in client-side JS exposes secrets. | `AGENTS.md`, `docs/01_requirements.md` (Exclusions), `submission.json` (`has_auth: false`) |