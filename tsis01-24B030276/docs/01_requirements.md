# Requirements baseline

## Target audience
* University instructors and teaching assistants evaluating engineering traceability and web standards.
* Potential internship recruiters and tech team leads reviewing my technical skills and projects.
* Fellow students and academic peers interested in collaboration.

## User goals
* **Visitor / Recruiter:** Quickly understand my educational background, core technical competencies, and completed projects in their preferred language (KZ, RU, or EN) on both desktop and mobile devices.
* **Instructor / Automated Grader:** Verify all required content sections (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`), language toggles, semantic HTML structure, and accessibility compliance.

## Scope
* **In Scope:**
  * Static/client-side responsive personal website hosted over HTTPS on InfinityFree.
  * Full trilingual support (Kazakh, Russian, English) with persistent or instant UI switching.
  * Required sections: Home/Intro, Education (KBTU, major, previous high school), Completed Subjects, Hobbies & Achievements, Projects, Future Plans, Contact, and Privacy Statement.
* **Constraints:**
  * Zero paid hosting, paid domains, or paid AI subscriptions.
  * Must pass automated browser DOM checks (`data-testid` language buttons, `data-section` markers, `<html lang>` updates, no horizontal scroll at 375px).
  * Strict privacy compliance: no phone numbers, home addresses, grades, personal IDs, or private photos published.
* **Exclusions:**
  * No backend database, server-side user registration, payment processing, or cosmetic/fake login forms.

## Constraints
* **Zero-Cost Infrastructure:** No paid hosting, paid custom domains, or paid AI coding subscriptions; must use free InfinityFree hosting/subdomain and free tier AI/vibe-coding tools.
* **Automated Grader HTML Contract:** Must include exact attributes (`data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`, `data-testid="menu"`, and `data-section` markers for `intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`), `<meta charset="utf-8">`, viewport meta tag, and meaningful `<title>`.
* **Responsive & Security Rules:** Zero horizontal scrolling at `375px` mobile width, descriptive `alt` text on every image, and HTTPS-only assets/links with no mixed-content `http://` requests.
* **Strict Privacy & Integrity:** No phone numbers, home addresses, grades, personal IDs, private photos, or exposed secrets/credentials anywhere in the site or Git history.

## Risks
1. **Translation Inconsistency:** Automated translations into Kazakh or Russian may produce awkward phrasing or leave UI labels untranslated. *Mitigation:* Manual proofreading of every string across all three languages.
2. **Mobile Layout Overflow:** Multi-column grids or long Kazakh words may cause horizontal scrolling on 375px screens. *Mitigation:* Mobile-first responsive CSS testing at 375px width.
3. **Automated Grader Selector Mismatch:** Missing `data-testid` or `data-section` attributes could cause automated checks to fail. *Mitigation:* Enforce exact HTML attribute contract in `AGENTS.md` and verify via DOM inspection.
4. **Hosting / HTTPS Issues:** Free hosting assets or external links might load over insecure `http://`. *Mitigation:* Use relative paths and HTTPS-only external assets, verified on the live InfinityFree URL.

## Exclusions
* **No Backend or Database:** No server-side databases, persistent user accounts, payment gateways, or external REST APIs requiring secret API keys.
* **No Cosmetic Authentication:** No fake or non-functional login forms (authentication is excluded to avoid credential-exposure risks and keep the site 100% static and verifiable).
* **No Unverified or Placeholder Content:** No Lorem Ipsum filler text, unverified claims, or third-party assets without explicit license attribution in `LICENSES.md`.

## Backlog and iterations
### Iteration 1: Core Structure, Content & Multilingual Foundation
* **Backlog Item 1.1 (High):** Create semantic HTML5 layout with `<meta charset="utf-8">`, viewport meta tag, and all 8 `data-section` blocks (`FR-02`–`FR-07`, `NFR-01`, `NFR-06`).
* **Backlog Item 1.2 (High):** Implement trilingual dictionary and switcher (`data-testid="lang-kk"`, `lang-ru`, `lang-en`) updating all visible content and `<html lang>` (`FR-01`, `NFR-01`, `US-01`).
* **Backlog Item 1.3 (High):** Populate authentic student profile details for KBTU, major, previous high school, subjects, projects, activities, plans, contact, and privacy (`FR-02`–`FR-07`, `US-02`–`US-04`, `US-06`).

### Iteration 2: Responsive Polish, Accessibility & Deployment Hardening
* **Backlog Item 2.1 (High):** Implement collapsible mobile menu (`data-testid="menu"`) and verify zero horizontal scrolling at `375px` width (`FR-08`, `NFR-02`, `US-05`).
* **Backlog Item 2.2 (Medium):** Verify descriptive `alt` text on all images, keyboard focus visibility, and privacy-safe contact links (`NFR-03`, `NFR-04`, `US-06`).
* **Backlog Item 2.3 (High):** Deploy production files to InfinityFree over HTTPS, validate all links/assets across `kk`/`ru`/`en`, and record test evidence (`NFR-05`).

## Supervision checkpoint notes
* **Checkpoint #01 (Requirements Approval):** Confirmed scope boundaries, excluded optional authentication to eliminate credential risks, locked exact `data-testid` and `data-section` names for automated testing, and established 8 FRs, 6 NFRs, 6 User Stories, and 6 Acceptance Criteria across two iterations.