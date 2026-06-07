# PROJECT_RULES.md — ArtOfTekk Rebuild Operating Rules

## Project Mode

This is a clean rebuild.

The old Figma file is not the production source.
The old Figma file is not a visual reference.
The old Figma file is archive only.

The signed documents define the project.

## What Not To Repeat

The previous file had avoidable production risks. Do not repeat:

- Signed-scope pages created as frames instead of real Figma pages
- Reference frames confused with production frames
- Annotated handoff frames treated as developer build targets
- Raw repeated elements instead of component instances
- Missing Auto Layout
- Missing nav/footer in production frames
- Missing tablet frames
- Prototype wiring left until unclear
- Dashboard metrics without governance notes
- Competing GI-OS layouts
- Test artifacts inside production pages
- Component library created after visual layouts
- Mobile frames separated from their matching production page without clear reason

## Real Figma Page Rule

Every signed-scope area must be a real Figma page.

Do not create all project sections as top-level frames inside one page.

The required page structure is:

- 00 Cover
- 01 Brand System
- 02 Component Library
- 03 Global Components
- 04 Motion References
- 05 Homepage
- 06 GI-OS Methodology
- 07 How It Works
- 08 Verticals Index
- 09 Vertical Pages
- 10 Services Index
- 11 Offer Pages
- 12 Proof
- 13 Insights
- 14 Resources
- 15 About
- 16 Contact / Assessment
- 17 Legal Pages
- 18 Dashboard Systems
- 19 Intelligence Layer Illustration
- 20 Responsive Views
- 21 Developer Notes
- 22 Prototypes
- 23 Archive / Experiments

## Frame Naming Rules

Use clear, explicit frame names.

Production frames:

- Page Name / Desktop 1440 / Production
- Page Name / Tablet 768 / Production
- Page Name / Mobile 375 / Production

Reference and documentation frames:

- Page Name / Annotated Handoff
- Page Name / Motion Notes
- Page Name / CMS Notes
- Page Name / Responsive Notes
- Page Name / Data Governance Notes

Archive frames:

- Archive / Experiment / Description
- Archive / Rejected Draft / Description
- Archive / Old Direction / Description

Never leave vague names like:

- Frame 123
- Group 45
- Copy
- Test
- Draft
- Clone
- Untitled

## Production vs Reference Rules

Production frames are developer build targets.

Reference frames explain behavior, motion, CMS, data, and implementation rules.

Archive frames are not for client review or developer handoff.

Every production page must make its build target obvious.

If there is both a production frame and an annotated handoff frame, label both clearly.

## Design System Before Pages

Before building full pages, create or verify:

- Color variables/styles
- Text styles
- Mobile text styles
- Spacing tokens
- Radius scale
- Effects/glow styles
- Grid system
- Webflow class/token naming rules

Do not manually apply random colors or typography.

Use named styles/variables wherever possible.

If Figma MCP cannot attach a required style or variable, report it as a manual Figma task.

## Component Library Before Layouts

Build reusable components before building production pages.

Required components include:

- Desktop navigation
- Mobile navigation
- Footer desktop
- Footer mobile
- Button / Primary
- Button / Secondary
- Button / Ghost
- CTA group
- Section label
- Section header
- Content card
- Industry card
- Service card
- Offer card
- Resource card
- Proof card
- KPI card
- Dashboard module
- Dashboard insight card
- Revenue graph module
- Automation feed module
- Form field
- Form field states
- Form group
- FAQ item
- Booking modal
- Cookie consent
- Badge / label
- Glyph container
- 404 page

Repeated UI elements must use component instances.

If no component exists for a repeated pattern, create the component first or stop and ask.

## Auto Layout Rules

Use Auto Layout intentionally.

Required Auto Layout patterns:

- Sections: vertical Auto Layout
- Buttons: horizontal Auto Layout, center aligned
- Cards: vertical Auto Layout
- Forms: vertical Auto Layout
- Field groups: vertical Auto Layout
- Navigation: horizontal Auto Layout
- Footer: responsive Auto Layout
- Mobile menu: vertical Auto Layout
- Dashboard modules: Auto Layout where structure allows
- Repeated card grids: Auto Layout or clearly documented grid behavior

Set resizing intentionally:

- Hug contents
- Fill container
- Fixed size

Do not leave layout behavior accidental.

If manual positioning is required, annotate why.

## Responsive Rules

Every production page must eventually include:

- Desktop 1440
- Tablet 768
- Mobile 375

Responsive frames should live on the same Figma page as their matching production page unless the approved plan says otherwise.

Do not treat a separate mobile reference page as full responsive completion.

Build desktop first, then tablet/mobile after desktop approval.

## Pilot Page Rule

Homepage is the first pilot page.

Do not build all pages at once.

Homepage must pass review before GI-OS or other pages are built.

Homepage must include:

- Production desktop frame
- Correct nav and footer components
- Component instances for repeated UI
- Styles/variables
- Auto Layout
- Annotations where needed
- Clear Webflow handoff logic
- Responsive plan
- No test frames

## Motion Documentation Rules

Every animated element needs:

- Animation name
- Trigger
- Duration
- Easing
- Implementation method
- Developer notes
- Reduced-motion behavior where relevant

Motion References and Developer Notes must not contradict each other.

## Dashboard/Data Governance Rules

Every dashboard metric must explain:

- What the metric represents
- Whether it is real, representative, manual, CMS-driven, or future live data
- Source of truth
- Launch / Phase 2 / Future status

Do not create impressive-looking metrics without governance notes.

Do not use random dashboard numbers.

## Prototype Rules

Prototype wiring happens after production pages are stable.

Required prototype flows include:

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

Do not wire prototypes before page structure and production frames are stable.

## Webflow Handoff Rules

Developer handoff must include:

- Production frames
- Component library
- Styles/variables/tokens
- Motion notes
- CMS collection notes
- Dashboard data notes
- Asset export notes
- SVG naming notes
- Responsive behavior
- Prototype links
- Developer Notes page

The developer should not have to guess.

## Output Format After Each Build Step

Use this format:

### Completed
- ...

### Not Completed
- ...

### Risks / Issues
- ...

### Needs Review
- ...

### Next Step
- ...

### Approval Needed
- Yes / No
