---
id: 4
date: 2026-12-03
tool: Google Gemini
model: Gemini 2.5
stage: debugging
---
## Prompt summary
Diagnosed and fixed two mobile layout and UX defects (`D-01` and `D-02`) discovered during `375px` viewport testing in Kazakh and Russian.

## Exact prompt
text
During 375px mobile testing of src/index.html and src/styles.css, I found two issues:
1. Tapping a section link inside the opened mobile menu (#primary-nav.open) scrolls to the section, but the menu stays open covering the screen.
2. Long Kazakh headings in cards slightly widen the layout on 375px viewports.
Provide minimal, targeted fixes for src/app.js and src/styles.css without changing any data-testid or data-section attributes.

## Complete response
1. In src/app.js, attach a click event listener to each anchor inside #primary-nav to remove the .open class and set menuBtn aria-expanded="false".
2. In src/styles.css, add overflow-x: hidden on html/body and word-wrap: break-word on body so long Kazakh compound words wrap cleanly within 375px containers.

## Output used
Applied both targeted patches directly to src/app.js and src/styles.css.

## Problems found
None in the logic; verified that adding overflow-x: hidden did not break sticky header positioning (position: sticky; top: 0) in Chrome or Firefox.

## Changes made
Updated src/app.js and src/styles.css and documented both defects (D-01, D-02) in docs/04_testing.md and docs/tests.csv (T-07, T-08).

## Verification sources
Verified in browser DevTools at 375×812 across kk, ru, and en, confirming document.documentElement.scrollWidth === 375.
