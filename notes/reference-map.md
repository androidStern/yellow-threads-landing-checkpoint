# Reference Map

Date: 2026-06-29

## Source Ownership

The landing page must not average the three visual references. Each source has a fixed job.

| Local reference | Original role | Controls |
|---|---|---|
| `assets/references/reference-01-primary-hero.png` | Primary visual master | Header, hero, brand lockup scale, dark navy/yellow palette, left-copy/right-product geometry, trust strip, first role-card section |
| `assets/references/reference-02-driver-reporting.png` | Driver/reporting master | Driver photo overlay style, report-form proof section, driver benefit cards, lower driver CTA |
| `assets/references/reference-03-full-page.png` | Long-form master | Lower-page rhythm, stats band, feature grid, testimonials, final yellow CTA, footer density |

## Component Inventory

### Image #1 Components

- Full dark navy header.
- Yellow woven brand mark with `Yellow Threads` wordmark and transportation tagline.
- Center nav: Product, Solutions, Features, Resources, Pricing, About.
- Right actions: Log In, yellow `Book a Demo` CTA.
- Left hero eyebrow: transportation intelligence for safer schools.
- Three-line hero headline: `Every Incident.`, `Every Student.`, yellow script `Every Ride.`.
- Hero body copy about eliminating blind spots and data-driven safety decisions.
- Primary and secondary CTA row.
- Four hero benefit icon groups.
- Large right-side district dashboard product screenshot in a rounded frame.
- White trust strip directly below hero.
- Five trust-logo slots plus "many more" copy.
- White role-card row: drivers, admins, district leaders, business officials, safety teams.

### Image #2 Components

- Same dark navy header and CTA system.
- Driver-focused dark photo hero, with phone-in-bus lifestyle imagery.
- Left headline: `Report incidents in seconds.`
- Yellow marker/script line: `Make every report count.`
- Large right-side report-form product screenshot.
- Three driver benefit icon groups.
- White trust strip.
- Driver-love cards: simple/guided, fast/efficient, protected, voice matters, impact.
- Dark CTA strip with phone hand image.

### Image #3 Components

- Header and district dashboard hero variant.
- Expanded role cards with product/device images.
- Full-width dark stats band.
- Feature grid with compact icon/text items.
- Testimonials strip.
- Yellow final CTA.
- Dense dark footer.

## Locked Decisions

- Primary CTA text is always `Book a Demo`.
- Image #1 controls the first viewport.
- Image #2 controls the driver reporting section only.
- Image #3 controls lower-page rhythm only.
- Product UI must be actual app screenshots, not generated or manually recreated.
- Trust logos, stats, and testimonials may be placeholders, but manifest entries must mark them as placeholders.

## Phase 1 Adversarial Review

Pass:

- References are copied locally and no longer depend on Mail Downloads paths.
- Hashes and dimensions are recorded in `assets/manifest.json`.
- Visual source ownership is explicit.
- CTA conflict is resolved in favor of `Book a Demo`.

Open:

- Product screenshots still need actual app capture.
- Generated assets still need prompts and provenance.
- Static HTML still needs implementation and verification.
