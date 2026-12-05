# Deployment and launch

## Hosting platforms (all must use HTTPS)
* **Web Hosting Platform:** InfinityFree (`https://dash.infinityfree.com`) — free static hosting account with SSL/HTTPS enabled on the free subdomain (`https://24B030276.freedev.app`).
* **Source Code Repository Hosting:** GitHub (`https://github.com/Ne1vAlan/tsis01-24B030276`) — public repository served over HTTPS.
* **Vibe-Coding Assistant Platform:** `[Vibe Platform Name, e.g., Google Gemini / Bolt.new]` (`https://...`).

## Public URL
* **Live Production Website (HTTPS):** `https://24B030276.freedev.app`

## Release tag
* **Git Release Tag:** `v1.0` (created after committing `submission.json` and all final documentation/source files).

## Launch date
* **Deployment & Verification Date:** `2026-12-05`

## Screenshots
Deployment and testing visual evidence is stored in `docs/evidence/`:
* `docs/evidence/01_initial_prompt.png` — Exact initial prompt used to generate the baseline website structure.
* `docs/evidence/02_first_output.png` — First usable prototype output prior to responsive and accessibility refinements.
* `docs/evidence/03_live_desktop_en_ru_kk.png` — Live InfinityFree HTTPS deployment verified across English, Russian, and Kazakh on desktop (`1280px`).
* `docs/evidence/04_live_mobile_375px.png` — Live HTTPS mobile layout verification at `375px` width showing open navigation menu (`data-testid="menu"`) and zero horizontal scrolling.

## Checks on hosted site
After uploading `src/index.html`, `src/styles.css`, and `src/app.js` into the InfinityFree `htdocs/` folder, the following production checks were verified directly on the live `https://` URL:
1. **HTTPS & Asset Loading:** Verified valid TLS/HTTPS lock in the browser address bar with zero mixed-content `http://` warnings, zero 404 network errors, and clean loading of `styles.css` and `app.js`.
2. **Trilingual Switching (`kk`, `ru`, `en`):** Tested `KZ`, `RU`, and `EN` buttons on the live URL; confirmed all eight `data-section` blocks, Kazakh/Cyrillic UTF-8 characters, and `<html lang>` update immediately.
3. **Desktop & Mobile Responsiveness:** Verified desktop (`1280×800`) and mobile (`375×812`) viewports on the live host; confirmed mobile menu toggling (`data-testid="menu"`) and zero horizontal overflow.
4. **Link & Privacy Audit:** Confirmed all navigation anchors (`#intro`–`#privacy`) and external GitHub/LinkedIn links work properly and zero sensitive PII is exposed.

## Hosting limitations
* **Static Hosting Only:** InfinityFree free tier supports static files (`HTML`, `CSS`, `JS`) and basic `PHP`, without Node.js runtime execution or custom server-side build pipelines; therefore, the site is deployed as pure client-side assets inside `htdocs/`.
* **Free Subdomain & Caching:** Free subdomains may experience occasional DNS/SSL propagation delays on initial setup and aggressive browser caching of static CSS/JS files after re-uploads.
