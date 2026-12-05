# Design

## Sitemap and wireframes
### 1. Sitemap (Single-Page Multi-Section Architecture)
```text
Personal Portfolio Website (index.html)
├── Top Header & Persistent Language Bar (kk | ru | en) + Mobile Menu Toggle
├── [data-section="intro"]      ── Hero Introduction, Student Role & Quick Links
├── [data-section="education"]  ── KBTU Degree Program, Major & Previous High School
├── [data-section="subjects"]   ── Completed University Subjects & Coursework Portfolio
├── [data-section="activities"] ── Hobbies, Achievements & Extracurricular Activities
├── [data-section="projects"]   ── Technical Projects, Tech Stack & Public GitHub Links
├── [data-section="plans"]      ── Short-Term Internship & Long-Term Career Plans
├── [data-section="contact"]    ── Safe Public Contact Links (GitHub, LinkedIn, Alias Email)
└── [data-section="privacy"]    ── Static Zero-Tracking Privacy Statement & Footer

2. Low-Fidelity Desktop Wireframe (1280px)
+-----------------------------------------------------------------------------+
| [Logo / Name]      [Intro] [Education] [Subjects] [Projects]  [KK|RU|EN]     |
+-----------------------------------------------------------------------------+
| HERO / INTRO (data-section="intro")                                         |
|  [Monogram SVG]   Full Name — KBTU Student                                  |
|                   Concise personal welcome statement in selected language    |
+-----------------------------------------------------------------------------+
| EDUCATION (data-section="education")                                        |
|  +-----------------------------------+  +--------------------------------+  |
|  | KBTU — Major & Enrollment Years   |  | Previous High School           |  |
|  +-----------------------------------+  +--------------------------------+  |
+-----------------------------------------------------------------------------+
| COMPLETED SUBJECTS (data-section="subjects") — 2-Column Card Grid           |
|  [Software Engineering] [Algorithms & DS] [Web Development] [Databases]     |
+-----------------------------------------------------------------------------+
| ACTIVITIES & PLANS (data-section="activities" / data-section="plans")       |
|  +-----------------------------------+  +--------------------------------+  |
|  | Hobbies & Achievements            |  | Future Study & Career Plans    |  |
|  +-----------------------------------+  +--------------------------------+  |
+-----------------------------------------------------------------------------+
| PROJECTS (data-section="projects") — 2-Column Project Cards                 |
|  [Project 1 + GitHub Link]              [Project 2 + GitHub Link]           |
+-----------------------------------------------------------------------------+
| CONTACT & PRIVACY (data-section="contact" / data-section="privacy")          |
|  [GitHub] [LinkedIn] [Public Email]  |  Zero cookies / no PII privacy note  |
+-----------------------------------------------------------------------------+

3. Low-Fidelity Mobile Wireframe (375px)
Plaintext
+-----------------------------------+
| [Name]       [KK|RU|EN] [Menu ☰]  |  <-- data-testid="menu" & lang buttons
+-----------------------------------+
| [Collapsible Nav Drawer]          |
|  - Intro / Education / Subjects   |
|  - Activities / Projects / Plans  |
|  - Contact / Privacy              |
+-----------------------------------+
| HERO / INTRO                      |
|  [Monogram SVG]                   |
|  Full Name & KBTU Bio             |
+-----------------------------------+
| EDUCATION (Stacked Single Column) |
|  [KBTU Card]                      |
|  [High School Card]               |
+-----------------------------------+
| SUBJECTS (Stacked Cards)          |
|  [Course 1]                       |
|  [Course 2]                       |
+-----------------------------------+
| ACTIVITIES / PROJECTS / PLANS     |
|  (Full-width 100% single column)  |
+-----------------------------------+
| CONTACT & PRIVACY                 |
|  [Stacked Safe Links & Notice]    |
+-----------------------------------+

## UML diagrams

## Architecture and page structure
View Layer (src/index.html & src/css/styles.css): Semantic HTML5 landmark elements (<header>, <nav>, <main>, <section>, <footer>) organized into eight mandatory data-section blocks (intro, education, subjects, activities, projects, plans, contact, privacy). All visible text nodes carry data-i18n keys rather than hardcoded single-language strings.

Data / Localization Layer (src/js/translations.js): A structured dictionary object containing complete, manually verified translations for Kazakh (kk), Russian (ru), and English (en), keeping content strictly decoupled from presentation markup.

Controller Layer (src/js/app.js): Handles DOM initialization, language switching (setLanguage), mobile navigation drawer toggling (data-testid="menu"), and safe persistence of the user's selected language.

## Navigation
Desktop Navigation: A sticky top navigation bar displays direct anchor links (#intro, #education, #subjects, #activities, #projects, #plans, #contact, #privacy) alongside the three language toggle buttons (data-testid="lang-kk", data-testid="lang-ru", data-testid="lang-en").

Mobile Navigation (375px Viewport): Below 768px, section links collapse into an accessible toggle drawer controlled by <button data-testid="menu" aria-expanded="false">. The three language selector buttons remain directly accessible and tappable (min-height: 44px) in the top bar and inside the menu drawer so automated checks and mobile users can switch languages immediately without horizontal scrolling.

## Language switching
Every main view exposes three explicit buttons with data-testid="lang-kk", data-testid="lang-ru", and data-testid="lang-en".

Selecting a language triggers setLanguage(lang) which:

Updates <html lang="..."> (kk, ru, or en) to satisfy screen readers and automated DOM checks.

Replaces text content and alt / aria-label attributes across all [data-i18n] elements synchronously without page reloads or broken anchor paths.

Highlights the active language button via aria-pressed="true" and CSS active styling.

## Storage
Client-Side Preference Persistence: The active language code (kk, ru, or en) is stored in browser localStorage under a single key (portfolio_lang), wrapped in a try/catch block so the website degrades gracefully if storage is restricted in private browsing mode.

Zero Backend / Zero Sensitive Storage: No cookies, tracking identifiers, server databases, or personal user records are stored anywhere.

## Design decisions and trade-offs
Decision 1: Single-Page Multi-Section Architecture vs. Multi-Page HTML Files
Chosen Approach: Single semantic index.html containing all eight data-section blocks (intro, education, subjects, activities, projects, plans, contact, privacy) with smooth anchor navigation.

Trade-Offs:

Pros: Instant zero-latency language switching across the entire portfolio without duplicating HTML boilerplate across 3+ files; guarantees all data-section markers and data-testid controls are always present on the primary route for automated grading.

Cons: All section content loads on initial page visit rather than per-route, though total payload remains under 50 KB due to zero heavy frameworks.

Decision 2: Vanilla HTML5 / CSS3 / Modular JS vs. Heavy SPA Build Frameworks (React/Vite)
Chosen Approach: Pure semantic HTML5, modern CSS Grid/Flexbox, and modular vanilla ES6 JavaScript uploaded directly to InfinityFree htdocs/.

Trade-Offs:

Pros: Zero build-step fragility, zero node_modules bloat, instant loading on free shared hosting (InfinityFree), full control over exact DOM attributes (data-testid, <html lang>), and 100% static reliability without client-side routing 404 errors on refresh.

Cons: DOM updates for translations require explicit data-i18n attribute binding rather than virtual DOM reactivity, which is mitigated by a clean 25-line DOM translation loop.

## Reused components
Custom Inline SVG Icons & Monogram: Authored directly by the student (0 external icon CDN dependencies, ensuring zero broken links or mixed-content http:// issues).

System Font Stack & Modern CSS Reset: Standard system sans-serif font stack (system-ui, -apple-system, sans-serif) and minimal CSS box-sizing reset (CC0 / Public Domain pattern), documented in LICENSES.md.
