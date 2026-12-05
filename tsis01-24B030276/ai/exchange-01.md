---
id: 1
date: 2026-12-01
tool: Google Gemini
model: Gemini 2.5
stage: planning
---
## Prompt summary
Requested a structured requirements baseline (`FR-01`–`FR-08`, `NFR-01`–`NFR-06`, `US-01`–`US-06`, `AC-01`–`AC-06`) and two-iteration Agile plan aligned with KBTU TSIS #01 rules, automated DOM selectors, and strict privacy constraints.

## Exact prompt
Act as a software engineering assistant. Help me structure a complete T1 requirements baseline and two-iteration Agile plan for a trilingual (kk, ru, en) personal portfolio website for a KBTU student.
Constraints:
- Must include exact automated grader attributes: data-testid="lang-kk", lang-ru, lang-en, data-testid="menu", and data-section markers (intro, education, subjects, activities, projects, plans, contact, privacy).
- Zero backend, zero paid hosting, and strict privacy (no phone numbers, home addresses, grades, or fake login pages).
- Produce 8 FRs, 6 NFRs, 6 User Stories, and Given/When/Then Acceptance Criteria in CSV format.

## Complete response
Proposed a two-iteration Agile plan:
- Iteration 1: Semantic HTML5 skeleton, dynamic trilingual dictionary (kk, ru, en) updating <html lang>, and authentic KBTU student content across all 8 data-section blocks.
- Iteration 2: Mobile navigation drawer (data-testid="menu") verified at 375px width, alt-text accessibility audit, and HTTPS deployment on InfinityFree.
Provided structured CSV rows for FR-01..FR-08, NFR-01..NFR-06, US-01..US-06, and AC-01..AC-06.

## Output used
Adopted the two-iteration Agile backlog structure and the 26-row traceability baseline (8 FR, 6 NFR, 6 US, 6 AC) into docs/01_requirements.md and docs/requirements.csv.

## Problems found
Initial draft included an optional authentication user story (US-07) that conflicted with our decision to keep the site 100% static without login surfaces.

## Changes made
Removed the optional login user story and explicitly documented has_auth: false under Exclusions in docs/01_requirements.md.

## Verification sources
Verified manually against TSIS #01 Submission Guide 1.pdf requirements for CSV schema, minimum requirement counts, and automated check markers.
