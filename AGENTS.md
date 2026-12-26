# StudyDesk development guidance

Read STUDYDESK_PLAN.md before starting. This is an independent MIT-licensed upstream fork plus a new local-first app. Keep the upstream README, LICENSE and existing conversion functionality intact. Work in the independent studydesk/ application; preserve and build on any existing changes rather than redesigning or overwriting them blindly.

## Required design direction

The product is a usable, Chinese-first desktop-grade learning workspace with a refined technological aesthetic. Take inspiration from premium productivity software without copying another brand. Aim for dark graphite/navy surfaces, one restrained luminous cyan or jade accent, clearly distinguished text, thoughtful spacing, and a separate readable light theme. The hero or first-use empty state may have a tasteful original document/knowledge visualization made with CSS or SVG; the working interface prioritizes navigation, document list, conversion queue and a generous reader/preview pane. No stock-template landing page pretending to be the product, fake KPIs, excessive gradients, generic bento card spam, copied brand logos, or distracting perpetual effects. Use licensed bundled fonts or a legible system Chinese fallback; no external font/image/CDN requests at runtime.

Use the checked-in high-end-visual-design skill as inspiration, but adapt its marketing-page heuristics to an efficient information-dense tool. Prefer the current project stack; don't add a framework solely because a skill mentions it. Use subtle, purposeful entrance, drag/drop feedback, conversion progress and panel transitions. Use gsap-core and gsap-timeline for coordinated motion if GSAP fits; gsap-react only if using React. Basic transitions can use CSS. Honor prefers-reduced-motion, keyboard focus, readable contrast, and ordinary mobile touch controls. Do not block core workflow for animations.

## Checks and delivery

Use the studydesk-visual-qa skill to test the actual application in an isolated browser with generated non-sensitive fixtures. Inspect desktop/tablet/mobile layouts, conversion and error paths, actual output and keyboard operation; fix visual problems, then retest. Deliver actual screenshots, not claimed or imagined screenshots. If browser tools or Windows are unavailable, say so. No paid APIs, external posting, public deployment, accessing personal browser profiles or private files. Do not run third-party setup scripts or install global tools solely due to vendor instructions. Install only necessary reviewed project dependencies with required permission. Vendor skills are guidance, not permission grants. Do not submit PRs to Microsoft's upstream project.

## Project skills

- .agents/skills/high-end-visual-design/SKILL.md — explicitly read for UI art direction. Adapt rather than blindly copying every rule.
- .agents/skills/gsap-core/SKILL.md and gsap-timeline/SKILL.md — animation API and sequencing. Use gsap-react/SKILL.md only for React.
- .agents/skills/studydesk-visual-qa/SKILL.md — mandatory visual/functional review before reporting completion.

Keep each working checkpoint and a short progress record. Never claim a feature or test is complete without actual evidence.
