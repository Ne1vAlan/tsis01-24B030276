# Agent instructions

## Scope
Build and maintain a static, client-side trilingual (`kk`, `ru`, `en`) personal portfolio website inside `src/`, accompanied by traceable software engineering artifacts in `docs/`, `diagrams/`, `ai/`, and `submission/`.
* **In Scope:** Semantic HTML5, responsive mobile-first CSS3, modular vanilla JavaScript, verified translations in Kazakh, Russian, and English, and complete engineering documentation.
* **Excluded / Forbidden:** Server-side databases, fake/cosmetic login forms (`has_auth: false`), paid dependencies, external `http://` assets, and any exposure of credentials, tokens, phone numbers, home addresses, grades, or private photos.

## Commands
* **Run Local Static Preview:**
  ```bash
  python -m http.server 8000 --directory src

## Conventions
Encoding & Markup: Save all text, CSV, Markdown, and source files in UTF-8. Every HTML page must declare <meta charset="utf-8">, a responsive <meta name="viewport">, and a meaningful <title>.

Automated Grader DOM Contract: Never remove or rename required testing attributes:

Language selector buttons on every main page: data-testid="lang-kk", data-testid="lang-ru", data-testid="lang-en"

Mobile navigation toggle button: data-testid="menu"

Content sections: data-section="intro", education, subjects, activities, projects, plans, contact, privacy

Synchronize <html lang="kk|ru|en"> whenever the active language changes.

Accessibility & Responsive Layout: Every <img> must include descriptive alt text. Maintain zero horizontal scrolling at 375px mobile viewport width.

Security & Asset Hygiene: Use only local relative files or verified https:// URLs. Never commit passwords, FTP credentials, or private personal identifiers.

## Acceptance criteria
All code and documentation updates must preserve the six baseline acceptance criteria defined in docs/requirements.csv:

AC-01 (Trilingual Switching): Clicking lang-kk, lang-ru, or lang-en updates all visible text to the selected language and synchronizes <html lang>.

AC-02 (Education Details): The education section clearly presents KBTU, the student's major, and previous high school in all three languages.

AC-03 (Subjects & Projects Accuracy): The subjects and projects sections display accurate, factual descriptions without placeholder text.

AC-04 (Activities & Future Plans): The activities and plans sections display hobbies, achievements, and career goals across kk, ru, and en.

AC-05 (375px Mobile Responsiveness): On a 375px wide mobile screen, the mobile menu opens cleanly, all controls are tappable, and there is zero horizontal overflow.

AC-06 (Safe Contact & Privacy): The contact and privacy sections provide safe public links and a clear privacy notice without exposing phone numbers, home addresses, or sensitive PII.


- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
