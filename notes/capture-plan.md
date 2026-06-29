# Product Capture Plan

Date: 2026-06-29

The app may be run only to capture real product screenshots. The finished static page must not require the app.

## Required Product Screenshots

| Asset | Source state | Viewport | Intended use | Acceptance |
|---|---|---:|---|---|
| `assets/product-screenshots/hero-district-dashboard.png` | District admin dashboard with seeded data | `1440x900` or `1536x864` | Hero product frame | Shows dashboard/sidebar/product content, no loading or empty state |
| `assets/product-screenshots/desktop-report-form.png` | Report form filled enough to look real | `1440x900` | Driver reporting right panel | Shows Report an Incident form, bus info, date/time, school, report type, behavior chips |
| `assets/product-screenshots/mobile-report-form.png` | Driver report form on phone viewport | `390x844` | Mobile/product proof card | Shows real mobile report form; may crop but not fake UI |
| `assets/product-screenshots/incident-inbox-detail.png` | Admin incident inbox with detail panel open | `1440x900` | Admin proof card | Shows real incident list and detail panel |
| `assets/product-screenshots/school-dashboard-card.png` | School dashboard overview with data | `1024x768` or `1440x900` | School admin card | Shows dashboard summary, not an empty placeholder |
| `assets/product-screenshots/district-pulse-crop.png` | District Pulse section | `1440x900` | Detail/feature card | Shows real District Pulse section |

## Capture Rules

- Use browser zoom 100%.
- Use deterministic viewport and device scale.
- Hide tooltips/focus overlays unless naturally part of the page.
- Avoid private data.
- Prefer seeded E2E/demo data.
- Save PNG first.
- Record URL, role, org context, viewport, dimensions, and sha256 in `assets/manifest.json`.

## Rejection Criteria

- Generated/fake dashboard or form UI.
- Empty states where product proof is expected.
- Browser chrome visible.
- Loading skeletons.
- Broken charts.
- Sensitive data.
- Crops that hide the actual product value.

## 2026-06-29 Capture Attempt And Resolution

Fresh Playwright capture was attempted with temporary specs:

- `apps/web/e2e/static-landing-capture.spec.ts`
- `apps/web/e2e/static-landing-report-capture.spec.ts`

Both attempts reached the local E2E stack, but cached Clerk auth redirected to sign-in and fresh setup failed while resolving stale Clerk organization state. No fresh product screenshots were produced by those runs.

Resolution for phase one:

- Use existing first-party product screenshot artifacts already in the repo.
- Mark every promoted image as `sourceType: actual-app-capture` in `assets/manifest.json`.
- Record the original artifact path, dimensions, hash, and limitation notes.
- Use no generated or hand-drawn product UI.

Promoted product assets:

| Final asset | Source artifact |
|---|---|
| `hero-district-dashboard.png` | `artifacts/client-handoff/district-dashboard-overhaul-2026-02-20/screenshots/01-after-dashboard-overview.png` |
| `district-pulse-crop.png` | `artifacts/client-handoff/district-dashboard-overhaul-2026-02-20/screenshots/02-after-district-pulse.png` |
| `desktop-report-form.png` | `artifacts/onboarding-ux-audit-2026-03-24/peirce/reporter-report-form.png` |
| `mobile-report-form.png` | Cropped from `artifacts/onboarding-ux-audit-2026-03-24/peirce/driver-report-form.png` |
| `incident-inbox-detail.png` | `artifacts/incident-readonly-layout-2026-05-15/screenshots/02-district-selected-incident.png` |
| `school-dashboard-card.png` | `artifacts/school-reporting-completeness-2026-03-21/screenshots/02-slr-1-pacific-timezone.png` |

Adversarial note:

- The mobile report form is a crop from a real desktop-width driver report capture, not a fresh mobile viewport capture. It is acceptable for phase one only because it preserves actual product UI and avoids fake product imagery.
