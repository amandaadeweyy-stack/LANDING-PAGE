**FOR: UI/UX DESIGNER AND WEBFLOW DEVELOPER**

---

# **DOCUMENT 6 — RESPONSIVE EXPERIENCE SYSTEM**

*Art of Tekk | Master Responsive Authority | Version 1.0*

---

## **IMPORTANT — READ BEFORE DESIGNING OR BUILDING**

This document defines the complete responsive behavior of the Art of Tekk ecosystem across every breakpoint — desktop, tablet, and mobile. It is read alongside Document 1 — Visual Identity and Glyph System which defines the static visual specifications, and Document 2 — Motion and Continuity System which defines the motion reduction rules for each device tier.

The UI/UX designer reads this document before building any responsive frame in Figma. The Webflow developer reads this document before configuring any responsive behavior in Webflow. Every responsive decision references this document.

**The single most important responsive principle**

Responsive adaptation in this ecosystem is not compression. It is simplification. The intelligence atmosphere, the operational sophistication, and the cinematic quality of the ecosystem must be present on every device. What changes across breakpoints is the complexity of how that atmosphere is expressed — not the atmosphere itself. A visitor on mobile should feel they are inside the same intelligence operating environment as a visitor on desktop. They should simply experience a more focused, more essential version of it.

**Companion documents** Document 1 — Visual Identity and Glyph System — all color, surface, typography, and component specifications. Document 2 — Motion and Continuity System — all motion reduction specifications by device tier. Document 7 — Developer Handoff Specification V3.0 — all technical implementation standards including breakpoint configuration.

---

## **SECTION 1 — RESPONSIVE PHILOSOPHY**

### **The Core Principle**

Responsive adaptation simplifies complexity without removing identity. Every device receives the intelligence atmosphere. Every device receives operational clarity. Every device receives conversion clarity. The complexity of the orchestration system, the density of the dashboard ecosystem, and the intensity of the motion system all reduce as screens get smaller — but the fundamental experience of entering an intelligence operating environment remains intact on every device.

### **The Three Responsive Goals**

**Goal 1 — Atmosphere preservation.** The deep navy environment, the gold accent system, the glass surface treatment, the intelligence glyph language — these are present on every device at every breakpoint. The atmosphere is never sacrificed for simplicity.

**Goal 2 — Hierarchy clarity.** On smaller screens the visual hierarchy becomes more important not less. The headline, the subheadline, and the primary CTA must be immediately readable and immediately actionable on every device. Dashboard density and orchestration complexity reduce so they never compete with the core conversion hierarchy.

**Goal 3 — Performance integrity.** The intelligence environment must perform smoothly on every device. A beautiful but slow mobile experience is a failed mobile experience. Performance takes precedence over visual complexity at every breakpoint.

### **The Responsive Design Anti-Patterns**

The following responsive behaviors are never permitted in this ecosystem.

Desktop layout compressed onto smaller screens. Every breakpoint is a designed experience not a shrunken version of a larger one. Dashboard components that overflow horizontally requiring horizontal scroll. Every dashboard adapts to its container width. Typography that becomes illegible at smaller sizes. Every typographic element is readable at its breakpoint-specific size. Touch targets smaller than 44px by 44px on mobile. Every interactive element is accessible to touch input. Orchestration systems that break or display incorrectly at reduced sizes. Every orchestration component has a defined simplified state for each breakpoint. Motion that degrades performance on mobile. Every ambient motion system has a defined mobile reduction.

---

## **SECTION 2 — BREAKPOINT SYSTEM**

### **Confirmed Breakpoints**

| Breakpoint | Width Range | Primary Layout | Grid |
| ----- | ----- | ----- | ----- |
| Mobile Small | 320px to 374px | Single column | 4-column, 16px gutters, 20px margins |
| Mobile | 375px to 767px | Single column | 4-column, 16px gutters, 24px margins |
| Tablet | 768px to 1023px | Two-column where applicable | 8-column, 20px gutters, 48px margins |
| Desktop | 1024px to 1439px | Full layout | 12-column, 24px gutters, 80px margins |
| Large Desktop | 1440px and above | Full layout capped | 12-column, 24px gutters, 120px margins |

### **Content Width Caps**

Maximum content width — 1280px on all breakpoints. Backgrounds extend full width behind contained content. On Large Desktop — content is centered within the viewport. Backgrounds at full viewport width. Content never exceeds 1280px.

### **Breakpoint Frame Sizes for Figma**

Every page requires frames at three primary breakpoints. Desktop — 1440px wide, auto-height. Tablet — 768px wide, auto-height. Mobile — 375px wide, auto-height.

Mobile Small at 320px is not a required Figma frame but the developer confirms all components render correctly at 320px before launch.

---

## **SECTION 3 — TYPOGRAPHY RESPONSIVE SYSTEM**

### **Type Scale by Breakpoint**

The complete type scale responds across breakpoints. All sizes are defined in Document 1 Section 4\. This section confirms the responsive behavior of each typographic element.

**Hero Headline — two lines** Desktop — 72px. Line height 0.96. Tracking \-0.04em. Tablet — 56px. Line height 0.98. Tracking \-0.03em. Mobile — 44px. Line height 1.0. Tracking \-0.02em. The two-line structure is maintained on all breakpoints. The gold Line 2 treatment is maintained on all breakpoints. Neither line wraps to a third line at any breakpoint — the designer confirms this at the design stage and adjusts tracking or size if a line would wrap.

**H1 — Page Headline** Desktop — 56px. Tablet — 44px. Mobile — 36px.

**H2 — Section Headline** Desktop — 44px. Tablet — 36px. Mobile — 30px.

**H3 — Subsection Headline** Desktop — 32px. Tablet — 28px. Mobile — 24px.

**H4 — Card Headline** Desktop — 22px. Tablet — 20px. Mobile — 20px.

**Body — Large** Desktop — 18px. Tablet — 17px. Mobile — 16px. Note — minimum 16px on all body text on mobile. Below 16px iOS auto-zooms form fields and text becomes difficult to read on smaller screens.

**Body — Standard** Desktop — 16px. Tablet — 16px. Mobile — 15px.

**Dashboard Metric** Desktop — 40px. Tablet — 34px. Mobile — 32px.

**Section Label** Desktop — 11px. Tablet — 11px. Mobile — 11px. Section labels do not reduce — they are already at their minimum legible size.

### **Typography Layout Rules by Breakpoint**

**Desktop** — copy is left-aligned by default. Center-aligned only in hero sections and standalone CTA sections.

**Tablet** — same alignment rules as desktop. Two-column layouts that have copy in one column and visuals in the other maintain their alignment.

**Mobile** — all copy becomes center-aligned in hero sections. Body copy in content sections remains left-aligned. CTA sections are center-aligned. Card copy is left-aligned within the card container.

**Maximum line length** Desktop — 680px maximum for body copy. Tablet — 560px maximum. Mobile — full container width minus padding. No additional line length cap — the mobile viewport width naturally constrains line length.

---

## **SECTION 4 — NAVIGATION RESPONSIVE SYSTEM**

### **Desktop Navigation**

The complete navigation bar specification is defined in Document 1 Section 9\. On desktop the full navigation displays — logo left, all navigation items center, Sign In and CTA button right.

### **Tablet Navigation**

On tablet the navigation maintains the desktop layout with minor adjustments. Navigation item spacing — reduced from desktop. Items use 20px gaps rather than 24px. CTA button — maintained at full specification. Never hidden on tablet. Dropdown menus — maintained at full specification.

### **Mobile Navigation**

On viewports below 768px the navigation collapses to a hamburger menu.

**Mobile navbar elements** Left — Art of Tekk logo. A mark only if the full logo with wordmark requires more than 50% of the available width. Full logo with wordmark if it fits comfortably within 50% of the viewport width. Right — CTA button and hamburger icon side by side.

The CTA button — Book a Revenue Systems Assessment — is never hidden on mobile. It sits to the left of the hamburger icon. On very small viewports — 320px to 374px — the CTA button text truncates to Book Assessment if the full label does not fit. The button is never removed.

Hamburger icon — three horizontal lines. 24px by 18px. Gold Primary \#C9A84C. Touch target minimum 44px by 44px.

**Mobile menu — full screen overlay** Background — rgba(5, 8, 22, 0.98) — Primary Intelligence Navy at near-full opacity. Backdrop filter blur(20px). Navigation items stacked vertically. 48px between items. H3 typography — 32px 500 Primary White. Each item has a gold chevron right indicator for items with sub-pages. Dropdowns expand inline on tap — the sub-items appear below the parent item in the same overlay. 20px indent. Body Large typography. Close icon — top right. X mark. Gold Primary. 44px touch target. Opening animation — opacity 0 to 1, scale 1.02 to 1.0. Duration 400ms. Ease Out. Items stagger in — 60ms per item from top to bottom. Closing — all items fade simultaneously. Duration 300ms. Ease In.

**Mobile anchor navigation** On pages that use the anchor navigation — How It Works, GI-OS, and all vertical pages — the anchor navigation collapses to a dropdown selector on mobile. A single line shows the current section name with a gold chevron right. Tapping opens a dropdown showing all section names. The visitor taps a section name to jump to it. Dropdown closes automatically after selection. Styling — glass surface treatment. Same dropdown surface as navigation dropdowns.

---

## **SECTION 5 — HERO RESPONSIVE SYSTEM**

### **Desktop Hero**

The complete desktop hero specification is defined in Document 4 Section 3\. Two-panel layout — 45% copy left, 55% orchestration right. Full dashboard below both panels.

### **Tablet Hero**

On tablet the hero adapts to a single-column layout.

**Orchestration system** — moves to the top of the hero, centered. Reduced scale — logo background circle 220px, inner ring 320px, outer ring 440px, glyph containers 44px by 44px. All six glyphs maintained on tablet.

**Copy block** — below the orchestration system, centered. Trust badge — centered above the headline. Headline — centered. Two lines maintained. Subheadline — centered. Maximum width 560px. CTA buttons — side by side, centered. If both buttons do not fit side by side they stack with 12px gap. Trust bar — centered below CTA buttons.

**Hero dashboard** — below the copy block. Four KPI cards — two-by-two grid on tablet. Not a single row. Revenue graph — full width below the KPI grid. No sidebar navigation on tablet — sidebar is desktop only. Top automations list below the graph — simplified to three items.

### **Mobile Hero**

On mobile the hero is a focused single-column experience.

**Orchestration system** — simplified version at the top of the hero, centered. Logo background circle — 160px diameter. Inner orchestration ring — 260px diameter. Maintained. Outer orchestration ring — hidden on mobile. Glyphs — four of six hidden. Two glyphs visible — Analytics at 12 o'clock and Intelligence at 6 o'clock. The two most important operational representations visible at all times. Signal paths — two paths visible corresponding to the two visible glyphs. Logo — centered within the background circle. 100px to 120px width.

**Copy block** — below the orchestration system, centered. Full width minus padding. Trust badge — centered. Headline — centered. Two lines. 44px. Maximum two lines — neither line wraps. Subheadline — centered. Maximum width 320px. CTA buttons — stacked vertically. Full width. Primary button above secondary button. 12px gap between buttons. Trust bar — centered below CTA buttons. Brand logos stack into two rows of three on very small viewports if needed.

**Hero dashboard** — below the copy block. Two KPI cards — stacked vertically. Full width each. Cards shown — Lead Response Time and Workflow Automations. The two most universally relevant KPIs across all verticals. Revenue graph — full width below the two KPI cards. Simplified — no sidebar navigation, no top automations list. Graph shows correctly with Y axis labels and X axis date labels reduced to every other label to prevent crowding. Dashboard card containing all elements — full width. Border radius 16px on mobile — reduced from 24px desktop to better fit smaller screens.

---

## **SECTION 6 — ORCHESTRATION SYSTEM RESPONSIVE BEHAVIOR**

The orchestration node system that appears throughout the ecosystem — in the hero, on the GI-OS page, and in section backgrounds — has defined responsive behavior at each breakpoint.

### **Desktop Orchestration — Full System**

All five layers active. Complete central node system with logo, both rings, all six glyphs, all six signal paths. Full ambient motion per Document 2\.

### **Tablet Orchestration — Balanced System**

All five layers maintained but at reduced scale. Logo background circle — 220px. Inner ring — 320px. Outer ring — 440px. All six glyphs — maintained at 44px containers. All six signal paths — maintained. Motion — full specification maintained on tablet. Signal frequency slightly reduced — every 4 to 10 seconds rather than every 3 to 8 seconds.

### **Mobile Orchestration — Essential System**

Significant simplification to preserve performance and visual clarity on small screens.

Logo background circle — 160px. Solid \#0D1B3E fill maintained. Inner ring — 260px. Maintained with rotation animation. Outer ring — hidden. Not rendered on mobile. Glyphs — two of six visible. Analytics at 12 o'clock, Intelligence at 6 o'clock. Remaining four glyphs hidden — their signal paths are also hidden. Glyph containers — 40px by 40px on mobile. Reduced from 52px desktop. Signal paths — two paths visible. One signal transmission every 15 to 30 seconds. Maximum one signal at any time. Motion — ring rotation maintained. Node breathing at 50% intensity. Spark animation maintained at 70% timing. Particles per Document 2 mobile specification — 12 to 18 particles, static SVG with opacity breathing only.

### **Section Background Orchestration**

Ambient orchestration nodes that appear in section backgrounds throughout the ecosystem — not the central hero system but the supporting atmosphere nodes — have the following responsive behavior.

Desktop — full specification. Nodes visible, signal transmission active. Tablet — node count reduced by 30%. Signal frequency reduced. Mobile — section background orchestration hidden entirely. The central hero orchestration system and the dashboard surfaces provide sufficient operational atmosphere on mobile without additional background nodes.

---

## **SECTION 7 — DASHBOARD RESPONSIVE SYSTEM**

### **Desktop Dashboard — Complete Ecosystem**

Full dashboard specification per Document 3\. Four KPI cards single row, revenue graph with sidebar and automations list, all intelligence panels.

### **Tablet Dashboard**

**KPI card grid** — two-by-two on tablet. Four cards maintained but in two rows of two rather than one row of four.

**Revenue graph** — full width of the dashboard content area. Maintained at full specification. Sidebar navigation hidden — desktop only component.

**Top automations list** — appears below the revenue graph on tablet. Simplified to four items rather than five.

**Intelligence insight cards** — maintained at full specification on tablet. Cards remain side by side if two are shown — tablet width supports two-column card layout.

**Dashboard card container** — maintained. Border radius 20px on tablet — reduced from 24px desktop.

### **Mobile Dashboard**

On mobile the dashboard is its most focused version — showing only the highest-value components clearly and accessibly.

**KPI cards** — two cards stacked vertically. Full width each. The two most contextually relevant cards for the section or page. Lead Response Time and Workflow Automations on the homepage hero. Vertical-specific cards on vertical pages.

**Revenue graph** — full width. Maintained. Y axis labels show every other value on mobile to prevent crowding. X axis date labels show every other date. The gold line, area fill, and tooltip interaction are all maintained on mobile — these are critical credibility elements.

**Top automations list** — hidden on mobile hero. Appears as a simplified single-column list on dedicated dashboard sections if they appear below the hero.

**Intelligence insight cards** — one card visible at a time on mobile. If multiple insight cards are in a section they are displayed in a horizontally scrollable container — the visitor can swipe to see additional insights. Scroll indicator — small dots below the container showing position in the card stack.

**Activity feed** — maintained on mobile at full specification. The activity feed is one of the most powerful mobile elements — it communicates operational liveliness without requiring complex visual layout. Feed updates at the same frequency as desktop. Maximum four items visible on mobile rather than six.

**Dashboard card surfaces** — backdrop filter blur reduced from 20px to 12px on mobile. If any performance impact is detected blur is removed entirely and replaced with solid rgba(13,27,62,0.92) background. Performance takes precedence over the blur effect on mobile.

---

## **SECTION 8 — CARD GRID RESPONSIVE SYSTEM**

### **Three-Column Grids**

Used for — vertical cards on the Verticals Index page, insight article cards, resource cards, and lead magnet cards.

Desktop — three columns. 24px gaps. Tablet — two columns. 20px gaps. Mobile — single column. Full width each card. 16px gaps between stacked cards.

### **Two-Column Grids**

Used for — quality standards cards, methodology proof points, and content blocks with paired visuals.

Desktop — two columns. 24px gaps. Tablet — two columns maintained if card content is concise. Single column if card content requires more vertical space than a two-column tablet layout allows. Mobile — single column. Full width.

### **Five-Column Grids**

Used for — the GI-OS five-layer card row on the homepage GI-OS introduction section.

Desktop — five columns in a single row. 16px gaps. Tablet — three columns first row, two columns second row. Staggered layout. Mobile — single column. All five cards stacked. Full width each.

### **Offer Card Grid**

Used for — the three offer cards on the Services Index page and the How It Works engagement options section.

Desktop — three columns in a single row. The featured middle card has the gold all-sides border treatment. Tablet — three columns maintained. Card padding reduced slightly to fit three cards at tablet width. Mobile — single column. Cards stacked. Featured card maintains gold all-sides border treatment. MOST COMMON STARTING POINT label appears above the featured card.

### **KPI Card Grid in Dashboard**

Desktop — four columns in a single row. Tablet — two-by-two grid. Mobile — single column. Two cards shown. Remaining cards hidden.

---

## **SECTION 9 — SECTION LAYOUT RESPONSIVE SYSTEM**

### **Two-Column Sections**

Many sections throughout the ecosystem use a two-column layout — copy in one column, visual or dashboard in the other.

**Desktop** — two columns side by side. Column proportions vary by section — 45/55, 48/52, or 50/50 as defined in each page architecture document.

**Tablet** — two columns maintained for sections where both columns contain compact content. Single column for sections where one column contains a large dashboard or complex illustration — the visual stacks below the copy on tablet.

**Specific tablet two-column rules** Sections where the visual is a dashboard preview — single column on tablet. Dashboard stacks below copy. Sections where the visual is a simple orchestration diagram or glyph illustration — two columns maintained on tablet. Sections where both columns contain copy — two columns maintained on tablet.

**Mobile** — all two-column sections become single column. The ordering on mobile is always copy first, visual or dashboard second. The visitor reads the strategic context before seeing the visual confirmation.

Exception — the hero section on mobile places the orchestration system above the copy. This exception exists because the orchestration system establishes the brand positioning before the visitor reads a word. On all non-hero sections copy is always above the visual on mobile.

### **Three-Column Sections**

Used for — the category distinction comparison columns, the CTA value breakdown columns, and the infrastructure gap columns.

Desktop — three columns. Equal width. 24px gaps. Tablet — three columns maintained for short-content sections. Two-column plus full-width third for longer content. Mobile — single column. All three column contents stack vertically in reading order.

### **Timeline Sections**

Used for — the How It Works process timeline and the offer page milestone timelines.

Desktop — horizontal timeline. Milestones left to right. Gold numeral above each milestone. Navy horizontal connecting line. Description below. Tablet — horizontal timeline maintained. Milestone spacing reduced proportionally. Mobile — vertical timeline. Milestones stack top to bottom. Gold numeral to the left of each milestone. Navy vertical connecting line on the left side. Description to the right of the numeral. 16px gap between numeral and description text.

### **GI-OS Layer Sections**

Used on the GI-OS Methodology page, all vertical pages, and the Growth Infrastructure Partner offer page.

Desktop — two-column. Left column copy. Right column dashboard preview or illustration. Tablet — two-column maintained. Dashboard preview scales to fit the tablet right column width. Mobile — single column. Copy above. Dashboard preview below as a full-width simplified panel.

The gold vertical connecting line — maintained on desktop and tablet. Hidden on mobile. On mobile the layer numbers sit above each layer name creating a stacked numbered list rather than a connected vertical sequence.

---

## **SECTION 10 — FORM RESPONSIVE SYSTEM**

### **Contact Page Form**

Desktop — two-column layout. Left column 55% — the seven-field form. Right column 45% — qualifier copy and vertical tag list. Tablet — two-column layout maintained. Column proportions shift to 60/40 — the form gets more horizontal space on tablet to keep input fields at a comfortable width. Mobile — single column. The qualifier copy appears above the form — the visitor reads the context before filling in the form. The form below at full width.

### **Form Field Responsive Behavior**

All form fields — full width of their containing column at every breakpoint. Label — above the field at every breakpoint. Never inside the field as a placeholder that disappears on focus. Minimum field height — 52px on mobile. Generous touch target. Minimum font size — 16px on all input fields at every breakpoint. iOS auto-zoom prevention. Submit button — full width on mobile. Standard width on desktop and tablet.

### **Lead Magnet Capture Forms**

Desktop — email field with inline submit button on the same line. Tablet — same as desktop. Mobile — email field full width. Submit button full width below the email field. Stacked rather than inline. This prevents the inline submit button from becoming too small to tap comfortably on mobile.

---

## **SECTION 11 — STRATEGIC WHITE ZONE RESPONSIVE BEHAVIOR**

Strategic White Zones — the content decompression sections between intelligence-heavy content — have specific responsive behavior.

**On all breakpoints** — the white background extends full viewport width. The content within the white zone uses the navy text system for readability on white. Gold accent elements maintain their gold color — gold is legible on both dark navy and Strategic White backgrounds.

**Desktop** — full two-column layout maintained within the white zone. **Tablet** — two-column where content is compact. Single column where visual complexity requires it. **Mobile** — single column. Copy first, visual or illustration second.

**The ambient orchestration fade** — defined in Document 2 Section 11 — applies at all breakpoints. As the visitor scrolls into a Strategic White Zone the orchestration motion fades to zero. As they scroll out it returns. This behavior is implemented at all breakpoints including mobile — even though mobile orchestration is already significantly simplified the fade still applies to whatever ambient motion is active on mobile.

---

## **SECTION 12 — FOOTER RESPONSIVE SYSTEM**

### **Desktop Footer**

Four-column layout. Logo and positioning statement left. Navigation links center-left. Contact information center-right. Legal links right. Gold accent line 2px at the very top. Copyright line at the bottom.

### **Tablet Footer**

Three-column layout. Logo and positioning statement left occupies one column. Navigation links and contact information share the center two columns. Legal links right. Same gold accent line and copyright.

### **Mobile Footer**

Single column stacked layout.

Row 1 — Art of Tekk logo centered. Positioning statement below — centered. 16px below logo. Row 2 — Navigation links. Six links in a two-column grid — three links left, three links right. 32px above Row 2\. Row 3 — Contact information. Email and location centered. 24px above Row 3\. Row 4 — Legal links. Privacy Policy and Terms of Service side by side centered. 24px above Row 4\. Row 5 — Copyright line centered. 24px above Row 5\. 32px padding below — this is the last element before the bottom of the viewport.

Ambient orchestration in the footer background — hidden on mobile. The footer is already the calmest section of the ecosystem. On mobile removing the background nodes ensures the footer loads and renders without any additional overhead.

---

## **SECTION 13 — PERFORMANCE AND TECHNICAL RESPONSIVE STANDARDS**

### **Image and Asset Responsive Loading**

All images are served at the correct size for each breakpoint. Webflow's built-in responsive image system handles this — the designer specifies the maximum display size for each image at each breakpoint and Webflow generates the appropriate srcset.

Orchestration system SVG files — single SVG file that scales responsively using viewBox. The same SVG file is used at every breakpoint — only the container dimensions change.

Dashboard component backgrounds — the backdrop-filter blur is the primary performance consideration. Blur values by breakpoint. Desktop — 20px blur on all glass surfaces. Tablet — 16px blur. Mobile — 10px blur. If any frame rate impact is detected blur is removed and replaced with solid rgba(13,27,62,0.92) on mobile.

### **Touch Target Requirements**

Every interactive element on mobile has a minimum touch target of 44px by 44px. This applies to all of the following.

Navigation items in the mobile menu. Hamburger icon. CTA buttons. Card components — the entire card is a touch target where the card links to another page. Anchor navigation dropdown items. FAQ accordion items. Form fields — minimum height 52px. Glyph containers in the orchestration system — 44px minimum even if the visual container is 40px. The invisible touch target extends beyond the visible container. Activity feed items where they link to additional content.

### **Scroll Performance**

Smooth scroll implementation — Lenis if performance is confirmed. Native browser scroll if Lenis causes any degradation on mobile.

On mobile — native browser scroll is the default. Lenis is only added if it demonstrably improves the scroll experience without any performance cost.

Scroll-triggered animations — Webflow's IntersectionObserver-based interactions. These are performance-efficient — they observe element visibility rather than firing on every scroll event.

### **Font Loading**

Inter — loaded from Google Fonts with display=swap. Four weights — 400, 500, 600, 700\. No additional weights. Font loading does not block page render. The swap behavior ensures text is visible while fonts load — a brief flash of system font is acceptable and preferable to invisible text during font loading. On mobile — fonts load in the same order as desktop. No mobile-specific font loading modifications.

---

## **SECTION 14 — RESPONSIVE QA CHECKLIST**

Every page is reviewed against this checklist before launch. The checklist is completed at all three primary breakpoints — 1440px desktop, 768px tablet, and 375px mobile.

### **Typography QA**

* \[ \] Hero headline maintains two-line structure at all breakpoints — neither line wraps to a third line  
* \[ \] All body text is minimum 16px on mobile  
* \[ \] Section labels are legible at 11px on all breakpoints  
* \[ \] Dashboard metrics are legible at their mobile size of 32px  
* \[ \] No text overflows its container at any breakpoint  
* \[ \] Copy alignment follows the rules defined in Section 3 at every breakpoint

### **Navigation QA**

* \[ \] Desktop navigation displays all items without crowding  
* \[ \] Tablet navigation displays all items without crowding  
* \[ \] Mobile hamburger menu opens and closes correctly  
* \[ \] CTA button is visible beside hamburger on all mobile viewports including 320px  
* \[ \] Mobile menu items are legible and have correct 44px minimum touch targets  
* \[ \] Dropdown menus function correctly on desktop and tablet  
* \[ \] Anchor navigation collapses to dropdown on mobile and functions correctly

### **Hero QA**

* \[ \] Desktop hero two-column layout displays correctly  
* \[ \] Tablet hero single-column layout displays correctly with correct element order  
* \[ \] Mobile hero simplified orchestration system displays correctly  
* \[ \] Mobile hero two KPI cards display correctly below the copy block  
* \[ \] Mobile hero revenue graph displays correctly at full width  
* \[ \] CTA buttons stack correctly on mobile  
* \[ \] Trust bar displays correctly at all breakpoints

### **Orchestration System QA**

* \[ \] Desktop — all six glyphs and both rings display correctly  
* \[ \] Tablet — all six glyphs display at reduced scale  
* \[ \] Mobile — two glyphs display correctly, outer ring hidden  
* \[ \] Logo background circle \#0D1B3E displays correctly at all breakpoints  
* \[ \] Signal paths display correctly at all breakpoints  
* \[ \] Ring rotation animation functions on desktop and tablet  
* \[ \] Mobile orchestration animation reduction confirmed

### **Dashboard QA**

* \[ \] Desktop KPI four-card row displays correctly  
* \[ \] Tablet KPI two-by-two grid displays correctly  
* \[ \] Mobile two-card stack displays correctly  
* \[ \] Revenue graph displays correctly at all breakpoints  
* \[ \] Sidebar navigation hidden on tablet and mobile  
* \[ \] Top automations list adapts correctly at each breakpoint  
* \[ \] Dashboard card backdrop blur reduced correctly on mobile  
* \[ \] All KPI counter animations function on all breakpoints

### **Card Grid QA**

* \[ \] Three-column grids collapse correctly to two-column tablet and single-column mobile  
* \[ \] Two-column grids maintain correct responsive behavior  
* \[ \] Five-column GI-OS grid adapts correctly to tablet and mobile  
* \[ \] Offer card featured treatment maintained at all breakpoints  
* \[ \] Coming soon card displays correctly at all breakpoints

### **Form QA**

* \[ \] All form fields are minimum 52px height on mobile  
* \[ \] All form field font sizes are minimum 16px — iOS auto-zoom prevention confirmed  
* \[ \] Contact form qualifier copy appears above form on mobile  
* \[ \] Lead magnet forms stack field and button on mobile  
* \[ \] Form submission success states display correctly on mobile

### **Touch Target QA**

* \[ \] All interactive elements confirmed minimum 44px by 44px touch target on mobile  
* \[ \] Navigation items confirmed  
* \[ \] Hamburger icon confirmed  
* \[ \] CTA buttons confirmed  
* \[ \] Card components confirmed  
* \[ \] FAQ accordion items confirmed  
* \[ \] Form fields confirmed minimum 52px height

### **Performance QA**

* \[ \] Google PageSpeed Mobile score 85 or above on all core pages  
* \[ \] Google PageSpeed Desktop score 90 or above on all core pages  
* \[ \] 60fps confirmed on all desktop and tablet animations  
* \[ \] No frame rate drops detected on mobile during orchestration initialization  
* \[ \] Dashboard backdrop blur reduced correctly on mobile if performance requires  
* \[ \] Particle system disabled on mobile if any performance impact detected  
* \[ \] Font loading confirmed non-blocking  
* \[ \] All images in WebP format with correct srcset for each breakpoint

### **Strategic White Zone QA**

* \[ \] White zone background extends full viewport width at all breakpoints  
* \[ \] Navy text system applied correctly in white zones at all breakpoints  
* \[ \] Orchestration motion fade confirmed on scroll into and out of white zones at all breakpoints

### **Footer QA**

* \[ \] Desktop four-column layout correct  
* \[ \] Tablet three-column layout correct  
* \[ \] Mobile single-column stacked layout correct with correct element order  
* \[ \] All footer links functional at all breakpoints  
* \[ \] Copyright line displays correctly at all breakpoints

---

