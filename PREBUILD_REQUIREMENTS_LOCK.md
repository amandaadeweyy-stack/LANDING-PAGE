# PREBUILD_REQUIREMENTS_LOCK.md — ArtOfTekk Clean Figma Rebuild

## Purpose

This document locks the rebuild requirements before any Figma production work begins.

The goal is to prevent the rebuild from repeating prior structural mistakes.

This document must be approved before creating or editing the new Figma production file.

## Gate 0 Status

Gate 0 is the Pre-Build Requirements Lock.

No Figma design work begins until this document is approved.

## Clean Rebuild Decision

We are doing a true clean rebuild.

The old Figma file is archive only.

Do not use the old Figma file as visual reference.
Do not copy old frames.
Do not import old layouts.
Do not reuse old homepage, GI-OS, dashboard, assessment, or component frames.

Use only:

1. Signed project documents
2. This Pre-Build Requirements Lock
3. PROJECT_RULES.md
4. CLAUDE.md
5. Current user approvals

The old audit may be used only as a mistake-prevention reference.

## Required Figma Page Structure

Create 24 real Figma pages, numbered 00 through 23.

These must be real Figma pages, not frames inside a single page.

Required order:

1. 00 Cover
2. 01 Brand System
3. 02 Component Library
4. 03 Global Components
5. 04 Motion References
6. 05 Homepage
7. 06 GI-OS Methodology
8. 07 How It Works
9. 08 Verticals Index
10. 09 Vertical Pages
11. 10 Services Index
12. 11 Offer Pages
13. 12 Proof
14. 13 Insights
15. 14 Resources
16. 15 About
17. 16 Contact / Assessment
18. 17 Legal Pages
19. 18 Dashboard Systems
20. 19 Intelligence Layer Illustration
21. 20 Responsive Views
22. 21 Developer Notes
23. 22 Prototypes
24. 23 Archive / Experiments

## Page Purpose Definitions

### 00 Cover
Project overview, approval status, build gates, scope tracker.

### 01 Brand System
Color variables/styles, typography, spacing, radius, effects, grid, Webflow token notes.

### 02 Component Library
All reusable components and variants.

### 03 Global Components
Rendered global components for inspection: nav, footer, cookie consent, booking modal, 404, etc.

### 04 Motion References
Animation library, timing/easing, triggers, reduced-motion behavior.

### 05 Homepage
Homepage production and handoff frames.

### 06 GI-OS Methodology
GI-OS production and handoff frames.

### 07 How It Works
How It Works production page.

### 08 Verticals Index
Main verticals/industries index page.

### 09 Vertical Pages
Vertical page template and individual vertical page system.

### 10 Services Index
Services overview/index page.

### 11 Offer Pages
Offer page system and individual offer pages.

### 12 Proof
Proof, outcomes, case study, results, or credibility page.

### 13 Insights
Insights/thought leadership page.

### 14 Resources
Resources/lead magnets/downloads page.

### 15 About
About page.

### 16 Contact / Assessment
Contact, assessment, booking, and conversion flow page.

### 17 Legal Pages
Privacy Policy, Terms, Cookie Policy, and legal templates.

### 18 Dashboard Systems
Dashboard governance, metric definitions, launch-safe data rules.

### 19 Intelligence Layer Illustration
Illustration system and approved SVG/export assets.

### 20 Responsive Views
Compiled responsive overview after individual page responsive frames exist.

### 21 Developer Notes
Webflow handoff, CMS, classes, interactions, assets, QA notes.

### 22 Prototypes
Prototype wiring map and interactive flow documentation.

### 23 Archive / Experiments
Tests, discarded drafts, experiments, old directions.

## Frame Naming Rules

Production frames must follow:

- Page Name / Desktop 1440 / Production
- Page Name / Tablet 768 / Production
- Page Name / Mobile 375 / Production

Annotated/reference frames must follow:

- Page Name / Annotated Handoff
- Page Name / Motion Notes
- Page Name / CMS Notes
- Page Name / Data Notes
- Page Name / Responsive Notes

Archive frames must follow:

- Archive / Experiment / Description
- Archive / Rejected Draft / Description
- Archive / Old Direction / Description

## Production vs Reference Lock

Production frames are the developer build target.

Reference frames are documentation only.

Archive frames are never for handoff.

Do not allow multiple competing production frames for the same page.

If an alternate version is created, move it to Archive / Experiments immediately or clearly label it as not approved.

## Source of Truth Lock

If there is a conflict:

1. Signed documents win.
2. This Pre-Build Requirements Lock wins next.
3. PROJECT_RULES.md wins next.
4. CLAUDE.md wins next.
5. User approval wins next.
6. Model judgment is last.

Old Figma never wins.

## Design System Requirements

Before building production pages, create or verify:

- Color variables/styles
- Typography styles
- Mobile typography styles
- Spacing tokens
- Radius scale
- Border style rules
- Effects/glow styles
- Grid system
- Webflow token/class naming notes

Do not start Homepage until the Brand System is at least structurally complete.

## Component Library Requirements

Before building full production pages, create the core component system.

Required components:

- Desktop navigation
- Mobile navigation
- Footer desktop
- Footer mobile
- Buttons with variants
- CTA groups
- Section labels
- Section headers
- Content cards
- Industry/vertical cards
- Service cards
- Offer cards
- Resource cards
- Proof/case study cards
- KPI cards
- Dashboard modules
- Forms
- Form field states
- FAQ items
- Booking modal
- Cookie consent
- Badge/label system
- Glyph/icon containers
- 404 page

Each component must include:

- Clear component name
- Variants where applicable
- Auto Layout
- Intentional resizing behavior
- Notes if needed for Webflow

## Auto Layout Requirements

Auto Layout must be applied intentionally.

Minimum requirements:

- Sections use vertical Auto Layout
- Cards use vertical Auto Layout
- Buttons use horizontal Auto Layout
- Forms use vertical Auto Layout
- Navigation uses horizontal Auto Layout
- Footer uses Auto Layout
- Mobile menu uses vertical Auto Layout
- Dashboard modules use Auto Layout where structure allows

Every repeated layout pattern must use component instances or Auto Layout-based patterns.

Manual positioning is allowed only when intentional and documented.

## Responsive Requirements

Each production page must eventually include:

- Desktop 1440
- Tablet 768
- Mobile 375

Build sequence:

1. Desktop production frame
2. Desktop approval
3. Tablet frame
4. Mobile frame
5. Responsive QA

Responsive frames should live on the same Figma page as the desktop production frame.

The compiled Responsive Views page is created after individual responsive frames exist.

## Homepage Pilot Requirement

Homepage is the first pilot page.

Do not build all pages at once.

Homepage must be built and audited before continuing to GI-OS or other pages.

Homepage must include:

- Desktop 1440 production frame
- Nav component instance
- Footer component instance
- Component instances for repeated elements
- Styles/variables
- Auto Layout
- Motion/data/CMS annotations where needed
- Clear developer build target
- No test frames
- No copied old layouts

Homepage approval is required before continuing.

## GI-OS Requirement

GI-OS is built only after Homepage pilot approval.

There must be one clear production frame.

Do not create competing GI-OS layouts.

If an annotated handoff frame exists, it must not conflict visually with the production frame.

## Motion Requirements

Every animation must document:

- Name
- Trigger
- Duration
- Easing
- Implementation method
- Developer notes
- Reduced-motion behavior where relevant

Motion References and Developer Notes must stay aligned.

## Dashboard/Data Requirements

Dashboard visuals must be launch-safe and annotated.

Every metric must include:

- What it means
- Whether it is real, representative, manual, CMS-driven, or future live data
- Source of truth
- Launch / Phase 2 / Future status

No random dashboard numbers.

## Prototype Requirements

Prototype wiring comes after production page approval.

Required flows:

- Main navigation
- Mobile menu
- Dropdowns
- Homepage to GI-OS
- Homepage to Contact / Assessment
- Homepage to Services
- Homepage to Proof
- Booking modal
- Form submitted state
- FAQ accordion
- GI-OS anchor navigation
- Services routing
- Vertical page routing

## Developer Handoff Requirements

Final handoff must include:

- Production frames
- Component library
- Global components
- Brand system
- Motion references
- Dashboard/data rules
- CMS notes
- Responsive notes
- Asset export notes
- SVG naming notes
- Prototype notes
- Developer QA checklist

The developer must not have to guess.

## Build Gates

### Gate 0 — Pre-Build Requirements Lock
Approve this document.

### Gate 1 — Page Structure
Create the 24 real Figma pages only. Stop for approval.

### Gate 2 — Brand System
Build/verify the Brand System. Stop for approval.

### Gate 3 — Component Library
Build/verify core components. Stop for approval.

### Gate 4 — Homepage Pilot
Build Homepage desktop production frame. Stop for approval.

### Gate 5 — Homepage Responsive
Build Homepage tablet/mobile. Stop for approval.

### Gate 6 — GI-OS
Build GI-OS desktop and responsive frames. Stop for approval.

### Gate 7 — Remaining Pages
Build remaining desktop pages in approved order. Stop for approval.

### Gate 8 — Responsive Completion
Build remaining tablet/mobile frames. Stop for approval.

### Gate 9 — Prototype Wiring
Wire prototype flows. Stop for approval.

### Gate 10 — Developer Handoff
Complete Developer Notes and handoff documentation. Stop for approval.

### Gate 11 — Final QA
Run final production audit.

## First Build Step After Approval

After Gate 0 is approved:

Create only the 24 real Figma pages in the exact order listed.

Do not design.
Do not create components.
Do not copy old frames.
Do not import old layouts.
Do not start Homepage.
Do not start Brand System content.
Do not use the old Figma file.

After page creation, report:

1. All pages created
2. Exact page order
3. Any issues
4. New Figma file link
5. Confirmation that no design/layout/component work was started
