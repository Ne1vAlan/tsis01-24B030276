# TSIS #01 personal website
A responsive, trilingual (`kk`, `ru`, `en`) personal portfolio website built for Software Engineering TSIS #01 at KBTU using a traceable vibe-coding engineering workflow.

## Student
Full Name: Aimurzayev Alan 

Student ID: 24B030276

Group: Tuesday 16:00 - 19:00

University: Kazakh-British Technical University (KBTU)

Major: Information Systems 

## Links
Live Website (HTTPS): https://24B030276.freedev.app

Public GitHub Repository: https://github.com/Ne1vAlan/tsis01-24B030276

AI : Gemini plus

## Scope
- **Trilingual Support:** Instant switching between Kazakh (`kk`), Russian (`ru`), and English (`en`) across all sections with synchronized `<html lang>` updates.
- **Required Content Sections:** `intro`, `education` (KBTU, major, previous high school), `subjects`, `activities`, `projects`, `plans`, `contact`, and `privacy`.
- **Responsive Design:** Mobile-first layout verified at `375px` width with zero horizontal scrolling and an accessible mobile menu (`data-testid="menu"`).
- **Zero Backend / Zero PII Exposure:** Pure static HTML5, CSS3, and ES6 JavaScript hosted over HTTPS on InfinityFree with no cookies, trackers, or sensitive personal identifiers.

## How to run
1. **Local Static Preview (Zero Dependencies):**
   Open `src/index.html` directly in any modern web browser, or run a lightweight local HTTP server from the repository root:
   ```bash
   python -m http.server 8000 --directory src

## Repository map
- `src/` — Production website source files (`index.html`, `styles.css`, `app.js`) deployed to InfinityFree `htdocs/`.
- `docs/` — Requirements, privacy review, design, testing, agentic review, deployment, reflection, checkpoints, and CSV traceability tables.
- `diagrams/` — Editable Mermaid UML sources (`sequence.mmd`, `components.mmd`).
- `ai/` — Structured AI exchange logs (`exchange-01.md` through `exchange-06.md`).
- `submission/` — Final compiled PDFs, links, demo info, and presentation slides.

> This repository is public. Never commit passwords, tokens, test logins or private data.
> Every hosting platform and public URL used in this project must work over HTTPS.

> In submission.json, `group` must be exactly one of: `Tue, 13 - 16`, `Tue, 16 - 19`, `Thu, 14 - 17`.
