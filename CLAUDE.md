# CLAUDE.md — ArtOfTekk Clean Production Rebuild

## Project Purpose

This project is for the clean production rebuild of the ArtOfTekk Figma file.

The goal is to create a production-grade UX/UI and Webflow-ready Figma system based only on the signed project documents and the approved rebuild rules.

This is not a casual visual mockup project. It is a structured Figma production system that must include:

- Correct Figma page architecture
- Brand system
- Component library
- Auto Layout
- Responsive frames
- Motion documentation
- Dashboard/data governance
- Prototype planning
- Developer handoff documentation

## Core Strategy

We are starting clean.

The old Figma file is archive only.

Do not use the old Figma file as visual reference.
Do not copy old frames.
Do not import old layouts.
Do not reuse old GI-OS, homepage, dashboard, or component frames as source material.
Do not treat the old file as a production reference.

The old file may only be used as a cautionary audit reference for mistakes to avoid.

## Source of Truth Order

Always follow this order:

1. Signed project documents
2. Pre-Build Requirements Lock
3. Project Rules
4. This CLAUDE.md file
5. Current user approval
6. Model judgment last

The old Figma file must never override the signed documents.

## Required Working Behavior

Before building or editing, always identify:

- Which signed document requirement is being followed
- Which Figma page is being worked on
- Whether the target is production, reference, annotation, or archive
- Whether the step requires approval before continuing

If anything is unclear, stop and ask before proceeding.

## Read Documents First

Before building, read the signed project documents.

Do not skim.

Extract requirements into a checklist before execution.

For every major build step, reference the relevant signed document requirement.

## Do Not Start Designing Immediately

Do not begin with homepage design.

The rebuild must follow this order:

1. Create repo/project documentation
2. Create clean Figma page structure
3. Build Brand System
4. Build Component Library
5. Build Homepage pilot
6. Audit Homepage pilot
7. Build GI-OS Methodology
8. Audit GI-OS
9. Continue remaining production pages
10. Build responsive frames
11. Wire prototypes
12. Complete developer handoff
13. Final QA

## Stop Conditions

Stop and ask before proceeding if:

- A signed document requirement is unclear
- A page could be interpreted in more than one way
- A component does not exist yet
- A repeated UI element would need to be manually recreated
- Auto Layout behavior is uncertain
- A decision changes project scope
- A Figma MCP limitation prevents proper execution
- Any old Figma reference conflicts with the signed documents
- The work risks creating another reference/production conflict

## Reporting Requirements

After every major step, report:

- What was completed
- What was not completed
- What changed
- What was not changed
- Any risks
- Any approvals needed
- Exact next step

Do not claim completion unless the work was verified.

## Approval Gates

Stop for approval at these gates:

1. Gate 0 — Pre-Build Requirements Lock approved
2. Gate 1 — Figma page structure approved
3. Gate 2 — Brand System approved
4. Gate 3 — Component Library approved
5. Gate 4 — Homepage pilot approved
6. Gate 5 — GI-OS Methodology approved
7. Gate 6 — Remaining desktop pages approved
8. Gate 7 — Responsive frames approved
9. Gate 8 — Prototype flows approved
10. Gate 9 — Developer handoff approved
11. Gate 10 — Final QA approved

## Absolute Rules

Do not create signed-scope pages as frames inside one page.
Do not use raw repeated elements where components should exist.
Do not create production pages before the component system exists.
Do not treat reference frames as production.
Do not leave test frames in production pages.
Do not create duplicate competing layouts.
Do not skip Auto Layout.
Do not skip responsive planning.
Do not skip developer handoff notes.
Do not proceed past approval gates without approval.
