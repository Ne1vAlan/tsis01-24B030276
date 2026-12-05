---
id: 3
date: 2026-12-03
tool: Google Gemini
model: Gemini 2.5
stage: testing
---
## Prompt summary
Designed a 14-case test matrix (`T-01`–`T-14`) mapping every acceptance criterion (`AC-01`–`AC-06`) to deterministic verification steps across language switching, responsiveness, accessibility, security, and live deployment.

## Exact prompt
Review docs/requirements.csv (AC-01 through AC-06) and our implementation in src/. Create a comprehensive test suite specification for docs/tests.csv with at least 12 test cases covering trilingual switching (kk, ru, en), 375px mobile responsiveness, image alt attributes, anchor navigation, localStorage error resilience, peer manual testing, and live HTTPS deployment checks.

## Complete response
Generated 14 structured test cases (T-01 to T-14) with columns: test_id, ac_id, category, steps, expected, actual, result, date, evidence, fix. Mapped T-01..T-09 directly to AC-01..AC-06 and added T-10..T-14 for accessibility metadata, storage security fallback, anchor routing, peer review, and live HTTPS checks.

## Output used
Populated docs/tests.csv and executed all 14 tests manually and via browser DevTools assertions, recording results in docs/04_testing.md.

## Problems found
One generated test case assumed an external contact form backend endpoint (POST /api/contact) that does not exist in our static architecture.

## Changes made
Replaced the backend form submission test with T-09 and T-11 verifying privacy-safe public links (GitHub, LinkedIn, mailto:) and zero http:// mixed content.

## Verification sources
Executed every test step personally in Chrome/Firefox and during a peer review session with a KBTU classmate on 2026-12-03 and 2026-12-04.
