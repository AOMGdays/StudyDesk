---
name: studydesk-visual-qa
description: Review StudyDesk's local app UI for visual polish, responsive behavior, accessibility and working interactions; use before shipping frontend changes.
---

# StudyDesk visual QA

Use the local application only. Read STUDYDESK_PLAN.md and AGENTS.md first. Use a new isolated browser test context with generated sample documents and no personal browser profile, credentials, or network uploads. Prefer the available browser/test tools and the existing Playwright test stack; if tools are not available, report which checks could not run. Never bypass browser permissions or install unrelated tooling just to run a check.

1. Open the actual working application, not a static design mock. Inspect it at desktop 1440×900, tablet 768×1024 and mobile 390×844. Also test narrow 320-pixel width. Capture screenshots of the real states. Check both dark and light themes if offered.
2. Verify typography, Chinese text flow, spacing, contrast, readable labels, keyboard focus, semantic buttons, no unintended horizontal scroll, no overlapping controls, and sensible responsive panel collapse. Ensure reduced motion disables decorative movement. No always-running decorative effects on reading views.
3. Walk through import of a generated test document, conversion progress, preview, search, error/empty/loading states, note editing and download. Use real fixture-generated content with no invented statistics or fake functions.
4. Check console errors, failed requests, no unexpected external network requests, stable focus, and animation cleanup. Keep transitions short. Use CSS transforms and opacity; use GSAP for coordinated sequences only when it adds value.
5. Fix concrete defects, re-run the affected cases, save a short review log and actual screenshots with fixture data, and list any unverified environment or tests honestly. Do not publish the app or send test artifacts externally.

References: [Playwright test documentation](https://playwright.dev/docs/test-intro), [Playwright emulation](https://playwright.dev/docs/emulation), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
