# Acceptance Checklist

Date started: 2026-06-29

## Phase Gates

- [x] Phase 1: References copied locally.
- [x] Phase 1: Reference hashes and dimensions recorded.
- [x] Phase 1: Source ownership documented.
- [x] Phase 2: Tokens implemented in standalone HTML.
- [x] Phase 3: Real product screenshots captured and approved.
- [x] Phase 4: Generated visual assets created and approved.
- [x] Phase 5: Static HTML scaffold exists.
- [x] Phase 6: Macro layout assembled.
- [x] Phase 7: Micro layout hardened.
- [x] Phase 8: Responsive viewport matrix passes.
- [x] Phase 9: Visual comparison recorded.
- [x] Phase 10: Static isolation and final handoff complete.

## Static Isolation

- [x] Opens from `file://`.
- [x] Works with network disabled.
- [x] No remote `http://` or `https://` requests.
- [x] No app route dependencies.
- [x] No CDN fonts or icon kits.
- [x] No React/Vite/Tailwind runtime dependency.
- [x] Every referenced asset exists under `static-landing/assets/`.

## Required Viewports

- [x] `390x844`
- [x] `430x932`
- [x] `768x1024`
- [x] `1024x768`
- [x] `1366x768`
- [x] `1440x900`
- [x] `1536x864`
- [x] `1920x1080`

Each viewport must have no horizontal scroll, no clipped text, no overlap, visible primary CTA, usable header, visible product proof, and readable footer.

## CTA And Copy

- [x] Every primary CTA reads exactly `Book a Demo`.
- [x] No product-facing copy mentions app routes, screenshots, generated assets, tests, local files, branches, or implementation details.

## Product Screenshots

- [x] `hero-district-dashboard.png`
- [x] `desktop-report-form.png`
- [x] `mobile-report-form.png`
- [x] `incident-inbox-detail.png`
- [x] `school-dashboard-card.png`
- [x] `district-pulse-crop.png`

Each product screenshot must have manifest provenance and `sourceType: actual-app-capture`.
