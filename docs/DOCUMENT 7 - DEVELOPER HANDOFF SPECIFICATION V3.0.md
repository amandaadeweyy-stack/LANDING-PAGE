**FOR: WEBFLOW DEVELOPER**

---

# **DOCUMENT 7 — DEVELOPER HANDOFF SPECIFICATION V3.0**

*Art of Tekk | Master Implementation Authority | Enterprise Intelligence Environment Edition | Version 3.0*

---

## **IMPORTANT — READ BEFORE BUILDING ANYTHING**

This document is the complete technical reference for the artoftekk.com Webflow build. It is read alongside four companion documents — Document 1 Visual Identity and Glyph System Version 3.2, Document 2 Motion and Continuity System Version 1.1, Document 3 Dashboard and Intelligence Visualization System Version 1.0, and Document 6 Responsive Experience System Version 1.0. All five documents must be read in full before build begins.

Every visual decision not covered in this document references Document 1\. Every motion behavior not covered in this document references Document 2\. Every dashboard component not covered in this document references Document 3\. Every responsive behavior not covered in this document references Document 6\.

**Developer experience requirement** The developer building this ecosystem is required to have prior experience with the following. Webflow advanced interactions and CMS. GSAP animation library including the MotionPath plugin. GoHighLevel webhook integration and form connection. Google Tag Manager installation and custom event configuration. Performance optimization for animation-heavy Webflow sites. SVG animation using GSAP. Backdropfilter and glassmorphism implementation in Webflow. The developer confirms this experience before build begins. No independent design or motion decisions are made — every decision references the companion documents or is escalated to the Founder.

**The single most important implementation principle** The Art of Tekk ecosystem should be implemented as a cinematic intelligence operating environment — not as a standard animated marketing site. Every technical decision serves the visual and motion philosophy defined in Documents 1 and 2\. Performance is never sacrificed for visual complexity. Visual complexity is never reduced without first consulting the companion documents and confirming with the Founder.

---

## **SECTION 1 — PLATFORM AND TECHNOLOGY STACK**

### **Primary Build Platform**

Platform — Webflow Domain — artoftekk.com Primary conversion goal — Revenue Systems Assessment booking Primary market — Quebec and Ontario, Canada

### **Complete Technology Stack**

| Layer | Technology | Phase |
| ----- | ----- | ----- |
| Frontend Build | Webflow | Launch |
| CMS | Webflow CMS | Launch |
| Primary Animation | GSAP with MotionPath plugin | Launch |
| Lightweight Animation | Lottie — optional | Launch |
| Interaction Layer | Webflow Interactions | Launch |
| Advanced Logic | Custom JavaScript | Launch |
| Smooth Scroll | Lenis — optional, performance dependent | Launch |
| Page Transitions | Barba.js — optional, performance dependent | Launch |
| Analytics | GA4 via GTM | Launch |
| Tag Management | Google Tag Manager | Launch |
| Advertising Pixels | Meta Pixel via GTM | Launch |
| LinkedIn Tracking | LinkedIn Insight Tag via GTM | Launch |
| CRM | GoHighLevel via webhook | Launch |
| Calendar | GoHighLevel Calendar embed | Launch |
| Cookie Consent | Lightweight Webflow-compatible solution | Launch |
| Payment | Stripe | Launch |
| Client Portal | Softr connected to Notion | Phase 2 |
| Orchestration Layer | n8n | Phase 2 |
| AI Coordination | AI workflow systems | Phase 3 |

### **Optional Technology Decision Criteria**

**Lenis** — implement if and only if smooth scroll demonstrably improves the user experience on desktop and tablet without any performance cost on mobile. Test on actual target devices before implementing. If any mobile performance degradation is detected use native browser scroll.

**Barba.js** — implement if and only if the page transition orchestration persistence behavior — the ambient environment continuing through page transitions — is achievable without performance cost and without implementation complexity that delays launch. If Barba.js presents complexity concerns use Webflow native page transitions.

**Lottie** — use for the logo spark animation if the GSAP SVG approach presents implementation difficulty. Both produce identical visual results. Use whichever achieves the specification most reliably.

---

## **SECTION 2 — BUILD PRIORITY ORDER**

Build in this exact sequence. Do not begin a later phase before the earlier phase is confirmed complete and reviewed.

**Phase 1 — Foundation** Global CSS custom properties and design tokens. Typography system. Color system. Webflow class library. Navigation global component. Footer global component. Cookie consent banner.

**Phase 2 — Core Animations** Logo SVG import and class naming confirmation. Logo spark GSAP timeline. Hero orchestration system — rings, glyphs, signal paths. Hero initialization sequence. Particle atmosphere system.

**Phase 3 — Homepage** Hero section complete with dashboard. Infrastructure gap section. Category distinction section including GI-OS illustration. GI-OS introduction section. Operational visibility layer. Vertical systems section. Proof environment section. Resources section. Strategic CTA section.

**Phase 4 — CMS Configuration** All four CMS collections configured. All option lists populated. All switch fields defaulted correctly. Sample content entered in each collection.

**Phase 5 — Inner Pages** How It Works. GI-OS Methodology — the most complex inner page, highest orchestration density. All six vertical pages. Services Index. All three offer pages. Proof page. Insights Index and post template. Resources Index and resource template. About page — pending Founder questionnaire responses. Contact page. Legal pages. 404 page.

**Phase 6 — Integrations** GoHighLevel webhooks and calendar. GTM container. GA4 custom events. Meta Pixel. LinkedIn Insight Tag. Cookie consent integration with GTM consent mode. Softr client portal link — inactive state at launch.

**Phase 7 — QA and Performance** Full responsive QA per Document 6 Section 14\. Performance testing. Animation testing. Integration testing. Staging review. Production publish.

---

## **SECTION 3 — PERFORMANCE STANDARDS**

Performance is the non-negotiable foundation of the entire build. A visually impressive ecosystem that performs poorly on mobile is a failed ecosystem. Every performance standard defined here is a minimum — exceeding it is the goal.

### **Core Performance Targets**

| Metric | Target |
| ----- | ----- |
| Google PageSpeed Mobile | 85 or above on all core pages |
| Google PageSpeed Desktop | 90 or above on all core pages |
| Lighthouse Performance Score | 85 or above |
| Animation FPS Desktop | 60fps minimum at all times |
| Animation FPS Tablet | 60fps minimum at all times |
| Animation FPS Mobile Foreground | 60fps minimum — hover states, reveals, CTAs |
| Animation FPS Mobile Ambient | 30fps acceptable — ring rotation, particle drift |
| Page Load Time | Under 2.5 seconds on 4G mobile connection |
| First Contentful Paint | Under 1.5 seconds |
| Largest Contentful Paint | Under 2.5 seconds |

### **Animation Performance Rules**

**GPU-friendly animations only.** All animations use transform and opacity properties — never animate width, height, margin, padding, top, left, or any property that triggers layout recalculation. GSAP handles this correctly by default. Webflow Interactions use transform and opacity by default. CSS animations must be audited to confirm only transform and opacity are animated.

**Backdrop filter isolation.** The backdrop-filter blur property on glass surfaces is the primary GPU load in this ecosystem. Never apply backdrop-filter to more than eight elements simultaneously visible in the viewport. Elements below the fold do not have backdrop-filter applied until they enter the viewport — use Webflow Interactions to apply the backdrop-filter class on scroll into view.

**GSAP performance.** Use GSAP's will-change management — GSAP handles this automatically for tweened elements. Do not manually apply will-change to elements not being animated by GSAP. Excessive will-change declarations consume GPU memory.

**Particle system performance.** The particle system uses the lightest possible implementation — CSS animation on absolutely-positioned elements is preferred over canvas. If canvas is used it renders at 30fps using requestAnimationFrame with a frame skip — not at 60fps. See Document 2 Section 4 for complete particle implementation options.

**Mobile performance priority.** On mobile viewports below 768px the following reductions apply automatically without requiring user interaction. Backdrop filter — reduced from 20px to 10px on all glass surfaces. Removed entirely if any frame rate impact detected. Particle system — static SVG with opacity animation only. No positional drift. If any impact detected — disabled entirely. Outer orchestration ring — hidden. Not rendered. Four of six orchestration glyphs — hidden. Not rendered. Background orchestration nodes — hidden. Not rendered.

### **Image Optimization**

All images served in WebP format. PNG fallback for browsers that do not support WebP — Webflow handles this automatically. Maximum image file size — 200KB for standard images. 400KB for hero-level images. All images compressed before upload. Lazy loading enabled on all images below the fold — Webflow lazy loading enabled globally. Responsive images — Webflow generates srcset automatically. Designer specifies maximum display size for each image at each breakpoint. SVG files — used for all illustrations, glyphs, logos, and orchestration system elements. SVG files do not require srcset — they scale without quality loss.

### **Font Loading**

Inter loaded from Google Fonts with display=swap parameter. Four weights — 400, 500, 600, 700\. Maximum two font weights loaded per page if performance requires — 400 and 600 as the minimum set. No custom font files uploaded to Webflow — Google Fonts CDN only. Font preload link tag added to the Webflow site settings head for the primary Inter weights.

---

## **SECTION 4 — CSS CUSTOM PROPERTIES AND DESIGN TOKENS**

All design system values are defined as CSS custom properties on the :root element. No color, spacing, or timing value is hardcoded anywhere in the stylesheet — every value references a custom property. This enables global changes through single property updates and ensures absolute consistency across the ecosystem.

### **Color Custom Properties**

:root {  
  /\* Environment Colors \*/  
  \--color-primary-navy: \#050816;  
  \--color-secondary-navy: \#0A1631;  
  \--color-logo-navy: \#0D1B3E;  
  \--color-glass-navy: rgba(13, 27, 62, 0.88);  
  \--color-deep-overlay: rgba(8, 17, 31, 0.92);  
  \--color-strategic-white: \#F8FAFC;

  /\* Gold System \*/  
  \--color-gold-primary: \#C9A84C;  
  \--color-gold-hover: \#E0BC5A;  
  \--color-gold-ambient: rgba(201, 168, 76, 0.20);  
  \--color-gold-signal: rgba(242, 210, 122, 0.90);

  /\* Text System \*/  
  \--color-text-primary: \#F8FAFC;  
  \--color-text-soft: \#D9E1EC;  
  \--color-text-muted: \#94A3B8;  
  \--color-text-deep-muted: \#64748B;

  /\* Border System \*/  
  \--border-glass-standard: rgba(255, 255, 255, 0.08);  
  \--border-elevated: rgba(255, 255, 255, 0.14);  
  \--border-gold-accent: rgba(201, 168, 76, 0.32);  
  \--border-gold-active: rgba(201, 168, 76, 0.72);

  /\* Glow System \*/  
  \--glow-ambient: 0 0 40px rgba(201, 168, 76, 0.06);  
  \--glow-hover: 0 0 30px rgba(201, 168, 76, 0.18);  
  \--glow-hero: 0 0 120px rgba(201, 168, 76, 0.12);  
  \--glow-node-active: 0 0 12px rgba(201, 168, 76, 0.32);  
  \--glow-signal-trail: 0 0 8px rgba(242, 210, 122, 0.40);

  /\* State Colors \*/  
  \--color-state-positive: rgba(34, 197, 94, 0.90);  
  \--color-state-negative: rgba(239, 68, 68, 0.90);  
  \--color-state-error: rgba(239, 68, 68, 0.60);  
}

### **Spacing Custom Properties**

:root {  
  /\* Base spacing unit — 8px \*/  
  \--space-1: 4px;  
  \--space-2: 8px;  
  \--space-3: 12px;  
  \--space-4: 16px;  
  \--space-5: 20px;  
  \--space-6: 24px;  
  \--space-7: 28px;  
  \--space-8: 32px;  
  \--space-10: 40px;  
  \--space-12: 48px;  
  \--space-16: 64px;  
  \--space-20: 80px;  
  \--space-24: 96px;  
  \--space-28: 112px;  
  \--space-32: 128px;  
  \--space-36: 144px;  
  \--space-40: 160px;

  /\* Section spacing \*/  
  \--section-spacing-desktop: 160px;  
  \--section-spacing-tablet: 120px;  
  \--section-spacing-mobile: 80px;  
}

### **Animation Custom Properties**

:root {  
  /\* Easing \*/  
  \--ease-luxury: cubic-bezier(0.22, 1, 0.36, 1);  
  \--ease-out: cubic-bezier(0, 0, 0.2, 1);  
  \--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);

  /\* Timing \*/  
  \--duration-micro: 150ms;  
  \--duration-standard: 300ms;  
  \--duration-luxury: 700ms;  
  \--duration-ambient: 2000ms;

  /\* Ring rotation \*/  
  \--duration-ring-inner: 120s;  
  \--duration-ring-outer: 180s;  
}

### **Typography Custom Properties**

:root {  
  /\* Font \*/  
  \--font-primary: 'Inter', system-ui, sans-serif;

  /\* Hero headline \*/  
  \--text-hero-size: clamp(44px, 5vw, 72px);  
  \--text-hero-weight: 600;  
  \--text-hero-tracking: \-0.04em;  
  \--text-hero-leading: 0.96;

  /\* Scale \*/  
  \--text-h1: clamp(36px, 4vw, 56px);  
  \--text-h2: clamp(30px, 3.5vw, 44px);  
  \--text-h3: clamp(24px, 2.5vw, 32px);  
  \--text-h4: clamp(20px, 2vw, 22px);  
  \--text-body-large: clamp(16px, 1.5vw, 18px);  
  \--text-body: clamp(15px, 1.2vw, 16px);  
  \--text-small: 14px;  
  \--text-label: 11px;  
  \--text-dashboard-metric: clamp(32px, 3vw, 40px);  
}

Note on clamp values — the clamp function handles responsive typography scaling between breakpoints without breakpoint-specific overrides. The designer confirms the minimum and maximum values match the type scale defined in Document 1 Section 4\.

---

## **SECTION 5 — NAVIGATION — GLOBAL COMPONENT**

The navigation is a global component applied to every page. Built once in Webflow as a Symbol — updates propagate to every page automatically.

### **Desktop Navigation Structure**

Position — fixed. Top of viewport. Full viewport width. Z-index 1000 — above all page content.

**Initial transparent state** Background — transparent. Backdrop filter — none. Border bottom — none. The hero background shows through the navigation completely.

**Scrolled state — triggers at 80px from top** Background — var(--color-glass-navy) — rgba(13, 27, 62, 0.88). Backdrop filter — blur(20px). Border bottom — 1px solid rgba(255, 255, 255, 0.06). Transition — 400ms var(--ease-in-out). Implementation — Webflow Interaction triggered by scroll position. When scroll position exceeds 80px the scrolled class is applied. When scroll position returns below 80px the class is removed.

**Navigation height** Desktop — 72px. Mobile — 64px.

**Left element — Art of Tekk logo** The logo SVG transparent interior version. Positioned within the \#0D1B3E background circle. The background circle is a separate div behind the SVG — not part of the SVG file itself. Logo background circle — 52px diameter on desktop, 44px on mobile in the navigation. Solid fill var(--color-logo-navy). Border-radius 50%. Position — centered behind the logo SVG. Logo container — flex row, align-items center, gap 12px. Logo circle div and wordmark SVG group side by side. On hover — logo spark animation fires via GSAP. See Section 7 for complete GSAP implementation.

**Center elements — navigation items** Flex row. Gap 32px on large desktop. Gap 24px on standard desktop. Services — dropdown trigger. Verticals — dropdown trigger. Proof. Insights. About. Contact. Typography — 15px 500 var(--color-text-soft). Letter spacing 0\. Hover — gold underline pseudo-element. scaleX(0) to scaleX(1) on hover. scaleX(1) to scaleX(0) on mouse-out. Transform-origin left on hover, right on mouse-out. Duration 200ms var(--ease-luxury). Active page — persistent gold underline. Applied via Webflow page-specific class.

**Right elements** Sign In — 15px 400 var(--color-text-muted). Hover — var(--color-text-soft) transition 150ms. Book a Revenue Systems Assessment — ghost gold button. See Section 9 for complete button specification.

### **Dropdown System**

**Trigger behavior** Desktop — hover trigger. Dropdown appears on hover over the trigger item. Mobile — tap trigger. Dropdown expands inline within the mobile menu overlay.

**Dropdown surface** Background — rgba(13, 27, 62, 0.92). Backdrop filter — blur(20px). Border — 1px solid var(--border-glass-standard). Border radius — 16px. Padding — 8px. Box shadow — var(--glow-ambient). Position — absolute, below the trigger item. Top — 100% plus 8px gap.

**Dropdown appearance animation** Opacity — 0 to 1\. Transform — translateY(-6px) to translateY(0). Duration — 200ms var(--ease-luxury). Pointer events — none when hidden, auto when visible.

**Dropdown item styling** Padding — 10px 16px. Border radius — 8px. Typography — 15px 400 var(--color-text-soft). Hover background — rgba(201, 168, 76, 0.06). Hover — gold left border 2px animates in. Left border uses a pseudo-element that scales from scaleY(0) to scaleY(1) on hover. Duration 150ms.

**Services dropdown items** Revenue Systems Assessment → artoftekk.com/services/revenue-systems-assessment Growth Marketing Management → artoftekk.com/services/growth-marketing-management Growth Infrastructure Partner → artoftekk.com/services/growth-infrastructure-partner

**Verticals dropdown items** Home Services → artoftekk.com/verticals/home-services Industrial B2B and Construction → artoftekk.com/verticals/industrial-b2b-construction Lifestyle and Cultural Brands → artoftekk.com/verticals/lifestyle-cultural Clinics and Medspas → artoftekk.com/verticals/clinics-medspas Law Firms → artoftekk.com/verticals/law-firms Mid-Market B2B SaaS → artoftekk.com/verticals/b2b-saas

### **Anchor Navigation — Specific Pages Only**

The anchor navigation appears on the following pages only — How It Works, GI-OS Methodology, and all six vertical pages. It does not appear on the homepage, offer pages, proof page, about page, or contact page.

**Trigger** — appears when the visitor scrolls 300px from the top of the page. Disappears when the visitor scrolls back above 300px.

**Position** — fixed. Sits directly below the primary navigation bar. Full viewport width. Z-index 999 — below the primary navigation but above all page content.

**Visual treatment** Background — var(--color-glass-navy). Backdrop filter — blur(16px). Border bottom — 1px solid rgba(255, 255, 255, 0.06). Height — 44px.

**Section names per page** How It Works — Diagnose, Install, Optimize, Engagement Options, Timeline. GI-OS Methodology — What It Is, The Five Layers, How It Compounds, The Standards, FAQ. All vertical pages — The Problem, The Solution, The Data, Insights, Get Started.

**Active state** — the active section link has a 2px gold bottom border. The active state updates automatically using Webflow Interactions — each section has a scroll-into-view trigger that applies the active class to the corresponding anchor link and removes it from all other links.

**Click behavior** — clicking any anchor link smooth-scrolls to the corresponding section. Webflow's native smooth scroll handles this using section IDs. Scroll duration 500ms var(--ease-in-out).

**Mobile anchor navigation** — collapses to a dropdown selector on viewports below 768px. A single line shows the current section name with a gold chevron right. Tapping opens a dropdown of all section names. Selection triggers smooth scroll and closes the dropdown automatically. Dropdown uses the same surface treatment as navigation dropdowns.

---

## **SECTION 6 — COMPLETE SITEMAP AND URL STRUCTURE**

| Page | URL | Type |
| ----- | ----- | ----- |
| Homepage | artoftekk.com | Static |
| How It Works | artoftekk.com/how-it-works | Static |
| GI-OS Methodology | artoftekk.com/gi-os | Static |
| Verticals Index | artoftekk.com/verticals | Static |
| Home Services | artoftekk.com/verticals/home-services | Static |
| Industrial B2B and Construction | artoftekk.com/verticals/industrial-b2b-construction | Static |
| Lifestyle and Cultural Brands | artoftekk.com/verticals/lifestyle-cultural | Static |
| Clinics and Medspas | artoftekk.com/verticals/clinics-medspas | Static |
| Law Firms | artoftekk.com/verticals/law-firms | Static |
| Mid-Market B2B SaaS | artoftekk.com/verticals/b2b-saas | Static |
| Services Index | artoftekk.com/services | Static |
| Revenue Systems Assessment | artoftekk.com/services/revenue-systems-assessment | Static |
| Growth Marketing Management | artoftekk.com/services/growth-marketing-management | Static |
| Growth Infrastructure Partner | artoftekk.com/services/growth-infrastructure-partner | Static |
| Proof | artoftekk.com/proof | Static plus CMS |
| Individual Case Study | artoftekk.com/proof/\[case-study-slug\] | CMS Template |
| Insights Index | artoftekk.com/insights | CMS Index |
| Individual Insight Post | artoftekk.com/insights/\[post-slug\] | CMS Template |
| Resources Index | artoftekk.com/resources | Static plus CMS |
| Individual Resource | artoftekk.com/resources/\[resource-slug\] | CMS Template |
| About | artoftekk.com/about | Static |
| Contact | artoftekk.com/contact | Static |
| Privacy Policy | artoftekk.com/privacy-policy | Static |
| Terms of Service | artoftekk.com/terms | Static |
| 404 | artoftekk.com/404 | Static |

---

## **SECTION 7 — GSAP IMPLEMENTATION GUIDE**

GSAP is the primary animation tool for complex sequential animations. This section defines how GSAP is loaded, initialized, and used throughout the ecosystem.

### **GSAP Loading**

GSAP is loaded via CDN in the Webflow site settings head code section. Load order — GSAP core first, then plugins.

\<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"\>\</script\>  
\<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/MotionPathPlugin.min.js"\>\</script\>

GSAP is registered with its plugins immediately after loading.

gsap.registerPlugin(MotionPathPlugin);

### **Logo Spark Animation — Complete GSAP Implementation**

The logo spark is a GSAP timeline that fires on page load after an 800ms delay and fires again on hover over the logo in the navigation. The SVG must be structured with the named element classes defined in Document 1 Section 5 and the Logo Color Reference Document.

function createSparkTimeline(speed \= 1\) {  
  const tl \= gsap.timeline({ paused: true });  
    
  // Step 2 — Top apex node illuminates  
  tl.to('.il-node-top', {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 8px rgba(242, 210, 122, 0.60))',  
    duration: 0.15 \* speed,  
    ease: 'power2.out'  
  });  
    
  // Step 3 — Spark travels down il-circuit-left  
  tl.to('.il-spark-dot', {  
    motionPath: {  
      path: '.il-circuit-left',  
      align: '.il-circuit-left',  
      autoRotate: false,  
      start: 0,  
      end: 1  
    },  
    duration: 0.4 \* speed,  
    ease: 'power1.inOut',  
    opacity: 1  
  }, '\<');  
    
  // Path illumination follows the dot  
  tl.to('.il-circuit-left', {  
    stroke: '\#F2D27A',  
    duration: 0.1 \* speed  
  }, '\<0.1');  
  tl.to('.il-circuit-left', {  
    stroke: '\#C9A84C',  
    duration: 0.2 \* speed  
  }, '\>');  
    
  // Step 4 — Base left node illuminates  
  tl.to('.il-node-base-left', {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 8px rgba(242, 210, 122, 0.60))',  
    duration: 0.15 \* speed  
  });  
    
  // Steps 5 and 6 — Spark to mid left  
  tl.to('.il-spark-dot', {  
    motionPath: {  
      path: '.il-circuit-left',  
      start: 1,  
      end: 0.5  
    },  
    duration: 0.25 \* speed,  
    ease: 'power1.inOut'  
  });  
  tl.to('.il-node-mid-left', {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 8px rgba(242, 210, 122, 0.60))',  
    duration: 0.15 \* speed  
  });  
    
  // Steps 7 and 8 — Spark across center  
  tl.to('.il-spark-dot', {  
    motionPath: { path: '.il-circuit-center', start: 0, end: 1 },  
    duration: 0.2 \* speed,  
    ease: 'power1.inOut'  
  });  
  tl.to('.il-node-mid-right', {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 8px rgba(242, 210, 122, 0.60))',  
    duration: 0.15 \* speed  
  });  
    
  // Steps 9 and 10 — Spark down right  
  tl.to('.il-spark-dot', {  
    motionPath: { path: '.il-circuit-right', start: 0, end: 1 },  
    duration: 0.25 \* speed,  
    ease: 'power1.inOut'  
  });  
  tl.to('.il-node-base-right', {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 8px rgba(242, 210, 122, 0.60))',  
    duration: 0.15 \* speed  
  });  
    
  // Step 11 — Final spark returns to apex  
  tl.to('.il-spark-dot', {  
    motionPath: { path: '.il-circuit-right', start: 1, end: 0 },  
    duration: 0.4 \* speed,  
    ease: 'power1.inOut'  
  });  
    
  // Step 12 — System synchronization — all nodes pulse simultaneously  
  tl.to(\['.il-node-top', '.il-node-mid-left', '.il-node-mid-right',   
          '.il-node-base-left', '.il-node-base-right'\], {  
    fill: '\#F2D27A',  
    filter: 'drop-shadow(0 0 10px rgba(242, 210, 122, 0.70))',  
    duration: 0.3 \* speed,  
    stagger: 0  
  });  
    
  // All nodes fade back to primary gold  
  tl.to(\['.il-node-top', '.il-node-mid-left', '.il-node-mid-right',  
          '.il-node-base-left', '.il-node-base-right'\], {  
    fill: '\#C9A84C',  
    filter: 'drop-shadow(0 0 6px rgba(201, 168, 76, 0.24))',  
    duration: 0.4 \* speed,  
    stagger: 0  
  });  
    
  return tl;  
}

// Page load — fires after 800ms delay  
window.addEventListener('load', () \=\> {  
  setTimeout(() \=\> {  
    const sparkTL \= createSparkTimeline(1);  
    sparkTL.play();  
  }, 800);  
});

// Navigation logo hover — fires at 60% timing  
document.querySelector('.nav-logo').addEventListener('mouseenter', () \=\> {  
  const sparkTL \= createSparkTimeline(0.6);  
  sparkTL.play();  
});

### **Hero Orchestration Signal System — GSAP MotionPath**

Signal dots travel along the SVG path elements connecting the central logo to each of the six glyph containers.

function fireSignal() {  
  const glyphPaths \= \[  
    '.signal-path-1', '.signal-path-2', '.signal-path-3',  
    '.signal-path-4', '.signal-path-5', '.signal-path-6'  
  \];  
  const glyphContainers \= \[  
    '.glyph-1', '.glyph-2', '.glyph-3',  
    '.glyph-4', '.glyph-5', '.glyph-6'  
  \];  
    
  // Random glyph selection  
  const targetIndex \= Math.floor(Math.random() \* 6);  
  const isOutbound \= Math.random() \< 0.7; // 70% outbound, 30% inbound  
    
  const dot \= document.createElement('div');  
  dot.className \= 'signal-dot';  
  document.querySelector('.orchestration-system').appendChild(dot);  
    
  gsap.set(dot, { opacity: 0, width: 3, height: 3, borderRadius: '50%',  
    background: '\#F2D27A', boxShadow: '0 0 8px rgba(242, 210, 122, 0.40)',  
    position: 'absolute' });  
    
  const duration \= 1.5 \+ Math.random();  
    
  gsap.to(dot, {  
    motionPath: {  
      path: glyphPaths\[targetIndex\],  
      align: glyphPaths\[targetIndex\],  
      start: isOutbound ? 0 : 1,  
      end: isOutbound ? 1 : 0  
    },  
    opacity: 1,  
    duration: duration,  
    ease: 'power1.inOut',  
    onComplete: () \=\> {  
      // Illuminate destination on arrival  
      const destination \= isOutbound   
        ? glyphContainers\[targetIndex\]   
        : '.logo-node';  
        
      gsap.to(destination, {  
        borderColor: 'rgba(201, 168, 76, 0.72)',  
        boxShadow: '0 0 20px rgba(201, 168, 76, 0.24)',  
        duration: 0.2,  
        yoyo: true,  
        repeat: 1  
      });  
        
      dot.remove();  
        
      // Schedule next signal — random interval 3 to 8 seconds  
      const nextDelay \= 3000 \+ Math.random() \* 5000;  
      setTimeout(fireSignal, nextDelay);  
    }  
  });  
}

// Start signal system after hero initialization completes  
setTimeout(fireSignal, 4800);

### **Node Breathing — GSAP Staggered Pulse**

function initNodeBreathing() {  
  const nodes \= document.querySelectorAll('.orchestration-node');  
    
  nodes.forEach((node, index) \=\> {  
    const pulseDelay \= 4000 \+ Math.random() \* 10000;  
      
    function pulse() {  
      const pulseRing \= document.createElement('div');  
      pulseRing.className \= 'node-pulse-ring';  
      node.appendChild(pulseRing);  
        
      gsap.fromTo(pulseRing,   
        { scale: 1, opacity: 0.32 },  
        {   
          scale: 2.14, // Expands from node diameter to node diameter \+ 16px  
          opacity: 0,  
          duration: 2.5,  
          ease: 'power2.out',  
          onComplete: () \=\> {  
            pulseRing.remove();  
            // Random interval before next pulse — 4 to 14 seconds  
            setTimeout(pulse, 4000 \+ Math.random() \* 10000);  
          }  
        }  
      );  
    }  
      
    setTimeout(pulse, pulseDelay);  
  });  
}

### **Stat Counter Animation — JavaScript**

function initCounters() {  
  const counters \= document.querySelectorAll('\[data-counter\]');  
    
  const observer \= new IntersectionObserver((entries) \=\> {  
    entries.forEach(entry \=\> {  
      if (entry.isIntersecting && \!entry.target.dataset.counted) {  
        entry.target.dataset.counted \= 'true';  
          
        const target \= parseFloat(entry.target.dataset.target);  
        const suffix \= entry.target.dataset.suffix || '';  
        const prefix \= entry.target.dataset.prefix || '';  
        const duration \= 1500 \+ Math.random() \* 500;  
        const startTime \= performance.now();  
          
        function updateCounter(currentTime) {  
          const elapsed \= currentTime \- startTime;  
          const progress \= Math.min(elapsed / duration, 1);  
            
          // Ease out — fast start, slow finish  
          const eased \= 1 \- Math.pow(1 \- progress, 3);  
          const current \= target \* eased;  
            
          entry.target.textContent \= prefix \+   
            (Number.isInteger(target)   
              ? Math.floor(current).toLocaleString()   
              : current.toFixed(1)) \+   
            suffix;  
            
          if (progress \< 1\) {  
            requestAnimationFrame(updateCounter);  
          } else {  
            entry.target.textContent \= prefix \+   
              target.toLocaleString() \+ suffix;  
          }  
        }  
          
        requestAnimationFrame(updateCounter);  
      }  
    });  
  }, { threshold: 0.2 });  
    
  counters.forEach(counter \=\> observer.observe(counter));  
}

---

## **SECTION 8 — ORCHESTRATION SYSTEM IMPLEMENTATION**

### **CSS Ring Rotation**

The orchestration rings use CSS animation for continuous rotation — CSS is more performance-efficient than GSAP for simple constant-speed rotation.

.orchestration-ring-inner {  
  animation: rotate-clockwise var(--duration-ring-inner) linear infinite;  
  transform-origin: center;  
}

.orchestration-ring-outer {  
  animation: rotate-counter var(--duration-ring-outer) linear infinite;  
  transform-origin: center;  
}

@keyframes rotate-clockwise {  
  from { transform: rotate(0deg); }  
  to { transform: rotate(360deg); }  
}

@keyframes rotate-counter {  
  from { transform: rotate(0deg); }  
  to { transform: rotate(-360deg); }  
}

### **Logo Background Circle**

The logo background circle is a div element — not part of the SVG file. It sits behind the logo SVG in the DOM.

\<div class="logo-node-container"\>  
  \<div class="logo-background-circle"\>\</div\>  
  \<img src="logo.svg" alt="Art of Tekk" class="logo-svg" /\>  
\</div\>

.logo-node-container {  
  position: relative;  
  width: 280px;  
  height: 280px;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
}

.logo-background-circle {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  border-radius: 50%;  
  background: var(--color-logo-navy); /\* solid \#0D1B3E \*/  
  border: 1px solid rgba(201, 168, 76, 0.20);  
  box-shadow: var(--glow-hero);  
}

.logo-svg {  
  position: relative;  
  z-index: 1;  
  width: 180px;  
  height: auto;  
}

### **Particle Atmosphere System**

Implementation Option 1 — CSS animation on absolutely-positioned elements. Preferred for performance.

function initParticleSystem() {  
  // Skip on mobile if static SVG option is used  
  if (window.innerWidth \< 768\) return;  
    
  const heroSection \= document.querySelector('.hero-section');  
  const particleCount \= 25 \+ Math.floor(Math.random() \* 10); // 25 to 35  
    
  for (let i \= 0; i \< particleCount; i++) {  
    const particle \= document.createElement('div');  
    particle.className \= 'ambient-particle';  
      
    // Random position — weighted toward right side where orchestration sits  
    const xPos \= Math.random() \< 0.6   
      ? 50 \+ Math.random() \* 50  // 60% of particles in right half  
      : Math.random() \* 50;       // 40% across left half  
      
    const yPos \= Math.random() \* 100;  
      
    // Random drift direction — single consistent direction per particle  
    const driftX \= (Math.random() \- 0.5) \* 20; // \-10px to \+10px over full cycle  
    const driftY \= (Math.random() \- 0.5) \* 20;  
      
    // Random animation duration — 8 to 20 seconds  
    const driftDuration \= 8000 \+ Math.random() \* 12000;  
    const fadeDuration \= 8000 \+ Math.random() \* 12000;  
    const fadeDelay \= Math.random() \* fadeDuration;  
      
    particle.style.cssText \= \`  
      position: absolute;  
      width: 1px;  
      height: 1px;  
      border-radius: 50%;  
      background: rgba(201, 168, 76, 0.09);  
      left: ${xPos}%;  
      top: ${yPos}%;  
      animation:   
        particle-drift-${i} ${driftDuration}ms linear infinite,  
        particle-fade ${fadeDuration}ms ${fadeDelay}ms ease-in-out infinite alternate;  
      pointer-events: none;  
    \`;  
      
    // Individual drift keyframes — unique per particle  
    const styleSheet \= document.styleSheets\[0\];  
    styleSheet.insertRule(\`  
      @keyframes particle-drift-${i} {  
        from { transform: translate(0, 0); }  
        to { transform: translate(${driftX}px, ${driftY}px); }  
      }  
    \`, styleSheet.cssRules.length);  
      
    heroSection.appendChild(particle);  
  }  
}

// Global fade animation for opacity breathing  
const globalStyle \= document.createElement('style');  
globalStyle.textContent \= \`  
  @keyframes particle-fade {  
    from { opacity: 0.04; }  
    to { opacity: 0.10; }  
  }  
\`;  
document.head.appendChild(globalStyle);

---

## **SECTION 9 — COMPONENT IMPLEMENTATION SPECIFICATIONS**

### **Primary CTA Button — Solid Gold**

.btn-primary {  
  background: var(--color-gold-primary);  
  color: var(--color-primary-navy);  
  font-family: var(--font-primary);  
  font-size: 15px;  
  font-weight: 600;  
  letter-spacing: 0.01em;  
  border-radius: 8px;  
  padding: 14px 28px;  
  border: none;  
  cursor: pointer;  
  display: inline-flex;  
  align-items: center;  
  gap: 8px;  
  transition: background var(--duration-micro) var(--ease-luxury);  
  text-decoration: none;  
}

.btn-primary:hover {  
  background: var(--color-gold-hover);  
}

.btn-primary .arrow-icon {  
  transition: transform var(--duration-micro) var(--ease-luxury);  
}

.btn-primary:hover .arrow-icon {  
  transform: translateX(4px);  
}

### **Ghost Gold Button**

.btn-ghost {  
  background: transparent;  
  color: var(--color-gold-primary);  
  font-family: var(--font-primary);  
  font-size: 15px;  
  font-weight: 500;  
  letter-spacing: 0.01em;  
  border-radius: 8px;  
  padding: 13px 26px;  
  border: 1.5px solid var(--color-gold-primary);  
  cursor: pointer;  
  display: inline-flex;  
  align-items: center;  
  gap: 8px;  
  transition:   
    background var(--duration-standard) var(--ease-luxury),  
    border-color var(--duration-standard) var(--ease-luxury),  
    color var(--duration-standard) var(--ease-luxury);  
  text-decoration: none;  
}

.btn-ghost:hover {  
  background: rgba(201, 168, 76, 0.10);  
  border-color: var(--color-gold-hover);  
  color: var(--color-gold-hover);  
}

### **Dashboard Surface Card**

.dashboard-surface {  
  background: rgba(13, 27, 62, 0.82);  
  backdrop-filter: blur(20px);  
  \-webkit-backdrop-filter: blur(20px);  
  border: 1px solid var(--border-glass-standard);  
  border-radius: 24px;  
  padding: 28px;  
  box-shadow: var(--glow-ambient);  
}

.dashboard-surface:hover {  
  transform: translateY(-4px);  
  border-color: var(--border-gold-accent);  
  box-shadow: var(--glow-hover);  
  transition:   
    transform var(--duration-standard) var(--ease-luxury),  
    border-color var(--duration-standard) var(--ease-luxury),  
    box-shadow var(--duration-standard) var(--ease-luxury);  
}

### **Form Field**

.form-field {  
  background: rgba(10, 22, 49, 0.60);  
  border: 1px solid rgba(255, 255, 255, 0.12);  
  border-radius: 12px;  
  padding: 14px 18px;  
  font-family: var(--font-primary);  
  font-size: 16px;  
  font-weight: 400;  
  color: var(--color-text-primary);  
  width: 100%;  
  outline: none;  
  transition:   
    border-color var(--duration-standard) var(--ease-luxury),  
    box-shadow var(--duration-standard) var(--ease-luxury);  
}

.form-field::placeholder {  
  color: var(--color-text-deep-muted);  
}

.form-field:hover {  
  border-color: rgba(255, 255, 255, 0.20);  
}

.form-field:focus {  
  border-color: rgba(201, 168, 76, 0.60);  
  box-shadow: 0 0 0 3px rgba(201, 168, 76, 0.08);  
}

### **GI-OS Connecting Line Draw Animation**

function initLineDrawAnimations() {  
  const connectingLines \= document.querySelectorAll('.gi-os-connecting-line');  
    
  connectingLines.forEach(line \=\> {  
    const totalLength \= line.getTotalLength();  
      
    // Set initial state  
    gsap.set(line, {  
      strokeDasharray: totalLength,  
      strokeDashoffset: totalLength  
    });  
      
    // Create scroll-triggered animation  
    ScrollTrigger.create({  
      trigger: line.closest('.gi-os-layers-section'),  
      start: 'top 80%',  
      end: 'bottom 20%',  
      scrub: 1, // Ties animation to scroll position  
      onUpdate: (self) \=\> {  
        gsap.set(line, {  
          strokeDashoffset: totalLength \* (1 \- self.progress)  
        });  
      }  
    });  
  });  
}

Note — this implementation requires the GSAP ScrollTrigger plugin in addition to MotionPath. Add to the CDN loading in Section 7\.

\<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"\>\</script\>

And register the plugin.

gsap.registerPlugin(MotionPathPlugin, ScrollTrigger);

---

## **SECTION 10 — CMS COLLECTIONS — COMPLETE FIELD SPECIFICATIONS**

### **Collection 1 — Insights Posts**

| Field Name | Field Type | Required | Notes |
| ----- | ----- | ----- | ----- |
| Title | Plain Text | Yes | Post headline |
| Slug | Slug | Yes | Auto-generated from title |
| Author | Plain Text | Yes | Founder name in Phase 1 |
| Vertical Tag | Option | Yes | Home Services, Industrial B2B, B2B SaaS, Lifestyle Brands, Clinics and Medspas, Law Firms, All Verticals |
| Content Pillar | Option | Yes | Matches five content pillars in Document 40 |
| Publish Date | Date | Yes | Controls sort order |
| Featured Image | Image | Yes | 16:9 ratio minimum 1200x675px |
| Article Body | Rich Text | Yes | Full post content |
| Excerpt | Plain Text | Yes | 2 to 3 sentence summary for index cards |
| SEO Title | Plain Text | Yes | 50 to 60 characters |
| SEO Description | Plain Text | Yes | 150 to 160 characters |
| Lead Magnet Reference | Reference | No | Links to Resources collection |
| Featured Post | Switch | No | Defaults off |

### **Collection 2 — Case Studies**

| Field Name | Field Type | Required | Notes |
| ----- | ----- | ----- | ----- |
| Client Name or Descriptor | Plain Text | Yes | Anonymized at launch |
| Slug | Slug | Yes | Format — vertical-brief-description |
| Vertical | Option | Yes | All six verticals |
| Engagement Type | Option | Yes | Revenue Systems Assessment, Growth Marketing Management, Growth Infrastructure Partner |
| Challenge Headline | Plain Text | Yes | One line — displayed on case study card |
| Primary Result Statistic | Plain Text | Yes | Single most compelling number |
| Result Label | Plain Text | Yes | One sentence explaining the statistic |
| Client Context | Rich Text | Yes | Section 1 of case study |
| The Problem | Rich Text | Yes | Section 2 |
| The Solution | Rich Text | Yes | Section 3 |
| The Timeline | Plain Text | Yes | Section 3.5 — build duration and go-live |
| The Results | Rich Text | Yes | Section 4 |
| Client Quote | Plain Text | No | Section 5 — maximum 200 characters |
| What Happens Next | Rich Text | No | Section 6 |
| Metric 1 Label | Plain Text | No |  |
| Metric 1 Value | Plain Text | No |  |
| Metric 2 Label | Plain Text | No |  |
| Metric 2 Value | Plain Text | No |  |
| Metric 3 Label | Plain Text | No |  |
| Metric 3 Value | Plain Text | No |  |
| Featured Image | Image | No | Phase 2 |
| Approval Level | Option | Yes | Full, Anonymized |
| Publication Date | Date | Yes |  |
| Phase 1 Anonymized | Switch | Yes | Defaults on |
| Featured Case Study | Switch | No | Defaults off |

### **Collection 3 — Resources and Lead Magnets**

| Field Name | Field Type | Required | Notes |
| ----- | ----- | ----- | ----- |
| Title | Plain Text | Yes | Resource name |
| Slug | Slug | Yes | Auto-generated |
| Description | Plain Text | Yes | 2 to 3 sentence description |
| Resource Type | Option | Yes | Checklist, Scorecard, Framework, Guide, Playbook |
| Vertical Tag | Option | Yes | All six verticals plus All Verticals |
| Funnel Stage | Option | Yes | Awareness, Consideration, Decision |
| Thumbnail Image | Image | Yes | Square or 4:3 ratio minimum 600px short side |
| Download File | File | Yes | PDF upload |
| Associated GoHighLevel Sequence | Plain Text | Yes | Sequence name triggered on download |
| Thank You Page URL | Plain Text | Yes | Redirect URL after download |
| Active | Switch | Yes | Defaults off |

### **Collection 4 — Testimonials**

| Field Name | Field Type | Required | Notes |
| ----- | ----- | ----- | ----- |
| Client Name | Plain Text | Yes |  |
| Company Name | Plain Text | Yes |  |
| Vertical | Option | Yes | All six verticals |
| Quote | Plain Text | Yes | Maximum 200 characters |
| Full Quote | Rich Text | No | Extended quote |
| Client Photo | Image | No | Square crop |
| Active | Switch | Yes | Defaults off |

### **CMS Configuration Standards**

All Rich Text fields — pre-styled in Webflow with H2, H3, body, quote, and image styles configured globally. Content editors do not manually style content.

All Option fields — option lists match filter categories used on index pages. Option lists are not editable by content editors — require developer access to change.

All Switch fields — default to most conservative setting. Active defaults off. Phase 1 Anonymized defaults on. Featured defaults off.

The Proof page filter bar — filters the Case Studies CMS collection by the Vertical field. Developer configures Webflow CMS filtering. Six filter buttons plus All. Active filter button shows gold border treatment.

Vertical content feeds on vertical pages — each vertical page has a CMS Collection List filtered by Vertical Tag equals that vertical name. Sort by Publish Date descending. Limit three items.

---

## **SECTION 11 — INTEGRATIONS**

Full integration specifications are defined in the Website Integration Master Reference document. This section provides the developer with the essential integration requirements for build and testing.

### **GoHighLevel**

Every form connects to GoHighLevel via webhook. Webhook endpoints are provided by the CRM and Automation Architect — the developer builds forms and points to the provided endpoints. The developer does not configure GoHighLevel sequences.

GoHighLevel calendar — embedded on the Contact page as an inline embed. Modal version triggered by the primary CTA button on all other pages.

**Contact form field mapping**

| Form Field | GoHighLevel Field |
| ----- | ----- |
| Full Name | First Name and Last Name — split on space |
| Business Name | Company Name |
| Email Address | Email |
| Phone Number | Phone — optional |
| Your Vertical | Custom Field — Vertical |
| Your Primary Challenge | Custom Field — Discovery Notes |
| How Did You Find Art of Tekk | Custom Field — Lead Source |
| Page URL | Custom Field — Lead Source URL — auto-populated |

**Form success behavior** — the form does not refresh on submission. An inline success message replaces the form after confirmed webhook receipt. The success message uses the same container as the form — same width, same position, fade in over 300ms.

**Form spam protection** — Webflow native spam protection enabled on all forms. Honeypot field added to all forms.

### **Google Tag Manager**

GTM container snippet installed in Webflow site settings head and body code sections. All tracking scripts installed through GTM — not directly in Webflow page head.

**Custom GA4 events**

| Event Name | Trigger |
| ----- | ----- |
| booking\_completed | Booking confirmation page loads |
| resource\_downloaded | Thank you page after download loads |
| newsletter\_subscribed | Newsletter form submission confirmed |
| cta\_clicked | Primary CTA button click — page URL and button label as parameters |

**Cookie consent integration** — Analytics and Advertising tags blocked until visitor accepts cookies. GTM consent mode configured. Cookie consent banner fires before any tracking scripts activate.

### **Meta Pixel**

Installed via GTM. PageView on every page load. Lead on every form submission. Schedule on booking completion.

### **LinkedIn Insight Tag**

Installed via GTM. Fires on every page load. Booking and resource download conversions configured.

### **Softr Client Portal — Phase 2**

Client portal link built into the footer Column 4 and the Contact page existing client card at launch in an inactive state. At launch the link displays a subtle coming soon label in 12px Text / Muted or is hidden entirely — Founder confirms preferred treatment before launch. Phase 2 activation requires only a URL update — no page rebuild.

---

## **SECTION 12 — SEO TECHNICAL REQUIREMENTS**

| Requirement | Specification |
| ----- | ----- |
| URL structure | Clean, descriptive, lowercase, hyphenated. No parameters. |
| Meta title | 50 to 60 characters. Unique per page. Format — Primary Keyword — Art of Tekk |
| Meta description | 150 to 160 characters. Unique per page. Contains primary keyword. Ends with CTA. |
| H1 | One H1 per page only. Contains primary keyword. |
| Image alt text | Every image has descriptive alt text. No empty alt attributes. |
| XML sitemap | Auto-generated by Webflow. Submitted to Google Search Console before launch. |
| Robots.txt | Default Webflow robots.txt. Thank you pages and legal pages excluded. |
| Schema markup | Organization schema on homepage. Article schema on Insights posts. FAQ schema on GI-OS Methodology FAQ section. |
| Internal linking | Every page links to at least two other pages. |
| Canonical tags | Auto-generated by Webflow. |
| SSL | Enabled. HTTP redirects to HTTPS. |
| French language compliance | Quebec Bill 101 requirements reviewed with legal counsel before launch. |

---

## **SECTION 13 — SECURITY AND COMPLIANCE**

| Requirement | Specification |
| ----- | ----- |
| SSL | Enabled. All HTTP traffic redirects to HTTPS. |
| Form spam protection | Webflow native spam protection. Honeypot field on all forms. |
| Cookie consent | Required under PIPEDA and Quebec Law 25\. Banner fires before tracking scripts. |
| Privacy Policy | Accessible from footer every page. artoftekk.com/privacy-policy. |
| Terms of Service | Accessible from footer every page. artoftekk.com/terms. |
| Backups | Webflow project versioning enabled. Manual backup before every major update. |
| Staging environment | Webflow staging URL for all testing before production publish. |

---

## **SECTION 14 — DEVELOPER HANDOFF CHECKLIST**

### **Foundation**

* \[ \] CSS custom properties confirmed on :root element — all colors, spacing, timing values  
* \[ \] Typography system confirmed — Inter loaded, all four weights, display=swap  
* \[ \] Webflow class library organized — naming convention consistent with Document 1

### **Global Components**

* \[ \] Navigation — desktop and mobile — built and tested across all breakpoints  
* \[ \] Logo SVG imported — all named element classes confirmed per Logo Color Reference Document  
* \[ \] Logo background circle \#0D1B3E confirmed behind logo SVG at all placements  
* \[ \] Logo spark GSAP timeline confirmed — fires on page load after 800ms delay  
* \[ \] Logo spark confirmed on navigation hover — 60% timing  
* \[ \] Footer built and tested across all breakpoints  
* \[ \] Cookie consent banner implemented and tested — fires before tracking scripts  
* \[ \] 404 page built matching ecosystem visual standards  
* \[ \] Anchor navigation built as Webflow symbol applied to relevant pages

### **Orchestration System**

* \[ \] Hero orchestration system complete — logo circle, both rings, six glyph containers, six signal paths  
* \[ \] Inner ring rotation confirmed — 120 seconds clockwise continuous  
* \[ \] Outer ring rotation confirmed — 180 seconds counter-clockwise continuous  
* \[ \] Signal transmission GSAP confirmed — one signal at a time after initialization  
* \[ \] Node breathing GSAP confirmed — irregular intervals, one node at a time  
* \[ \] Particle atmosphere confirmed — 25 to 35 particles, rgba(201,168,76,0.09), 1px, slow drift  
* \[ \] Mobile orchestration simplification confirmed — outer ring hidden, four glyphs hidden, two visible

### **Hero Initialization**

* \[ \] Complete initialization sequence confirmed — Steps 1 through 8 in correct order  
* \[ \] Environment emergence — Step 1 confirmed  
* \[ \] Logo emergence — Step 2 confirmed with \#0D1B3E circle glow  
* \[ \] Ring activation — Step 3 confirmed  
* \[ \] Glyph activation — Step 4 confirmed with stagger  
* \[ \] Signal paths — Step 5 confirmed  
* \[ \] Logo spark — Step 6 confirmed firing at 2200ms  
* \[ \] Copy emergence — Step 7 confirmed with stagger  
* \[ \] Particle atmosphere fade-in — Step 8 confirmed over 1200ms

### **Dashboard System**

* \[ \] All KPI cards built with counter animation on scroll into view  
* \[ \] Revenue graph SVG or canvas — gold line, area fill, tooltip on hover  
* \[ \] Dashboard sidebar navigation built — desktop only  
* \[ \] Top automations list built  
* \[ \] Activity feed built with update animation — 8 to 15 second intervals  
* \[ \] Intelligence insight cards built with typewriter effect  
* \[ \] Dashboard responsive behavior confirmed at all breakpoints

### **Animations**

* \[ \] Scroll-triggered content reveals confirmed — opacity and translateY, 500ms ease-out  
* \[ \] Card grid stagger confirmed — 80ms between cards  
* \[ \] GI-OS connecting line draw confirmed — scroll-synchronized not timer-based  
* \[ \] Stat counter confirmed — JavaScript counter reading data-target attribute  
* \[ \] All hover states confirmed — cards, buttons, nodes, glyphs, navigation items  
* \[ \] Page transition confirmed — content fade 200ms out, 300ms in, environment persists  
* \[ \] Dashboard graph draw animation confirmed — 1.5 seconds ease-out, stabilizes after draw

### **CMS**

* \[ \] All four collections configured with correct field specifications  
* \[ \] All option lists populated matching filter categories  
* \[ \] All switch fields defaulting to correct states  
* \[ \] Proof page filter bar configured and tested  
* \[ \] Vertical content feeds configured on all six vertical pages  
* \[ \] Sample content entered in each collection for testing  
* \[ \] Rich Text styles pre-configured globally

### **Forms**

* \[ \] Contact form — GoHighLevel webhook confirmed — test submission creates contact  
* \[ \] Contact form — inline success message confirmed — form does not refresh  
* \[ \] Resource download forms — webhook confirmed — sequence triggered  
* \[ \] Newsletter form — webhook confirmed  
* \[ \] Booking calendar embedded on Contact page — modal trigger confirmed on CTA buttons  
* \[ \] Spam protection confirmed on all forms  
* \[ \] Form field focus animation confirmed — border transitions on focus  
* \[ \] Minimum 16px font size confirmed on all mobile form fields

### **Integrations**

* \[ \] GTM container snippet installed in Webflow site settings  
* \[ \] GA4 tracking — all four custom events firing in GA4 Debug View  
* \[ \] Meta Pixel — PageView, Lead, Schedule events confirmed in Pixel Helper  
* \[ \] LinkedIn Insight Tag confirmed firing on all pages  
* \[ \] GoHighLevel webhooks confirmed on all forms  
* \[ \] GoHighLevel calendar booking confirmed — creates appointment correctly  
* \[ \] Cookie consent — Analytics and Advertising tags blocked before consent confirmed

### **SEO**

* \[ \] All meta titles populated — unique per page — 50 to 60 characters  
* \[ \] All meta descriptions populated — unique per page — 150 to 160 characters  
* \[ \] One H1 per page confirmed  
* \[ \] All image alt texts populated  
* \[ \] XML sitemap submitted to Google Search Console  
* \[ \] Organization schema validated on homepage  
* \[ \] Article schema validated on sample Insights post  
* \[ \] FAQ schema validated on GI-OS Methodology page  
* \[ \] Internal linking reviewed — every page links to at least two others

### **Performance**

* \[ \] PageSpeed Mobile 85+ confirmed on all core pages  
* \[ \] PageSpeed Desktop 90+ confirmed on all core pages  
* \[ \] 60fps confirmed on all desktop and tablet animations  
* \[ \] Mobile frame rate confirmed — no drops during orchestration initialization  
* \[ \] All images in WebP format  
* \[ \] Lazy loading confirmed on all below-fold images  
* \[ \] Font loading confirmed non-blocking with display=swap  
* \[ \] Backdrop filter reduced on mobile — confirmed at 10px or removed if impact detected  
* \[ \] Particle system mobile behavior confirmed — static or disabled if performance requires

### **Security**

* \[ \] SSL confirmed — HTTP redirects to HTTPS  
* \[ \] Cookie consent fires before tracking scripts — confirmed in GTM Preview  
* \[ \] Privacy Policy and Terms accessible from footer — confirmed  
* \[ \] Staging environment tested before production publish  
* \[ \] Manual backup created before production publish

---

## **SECTION 15 — PROHIBITED IMPLEMENTATION BEHAVIORS**

The following behaviors are never implemented regardless of instructions from any source other than the Founder.

Any color not defined in Document 1 Section 2\. Any animation not defined in Document 2\. Any dashboard component not grounded in a real operational metric as defined in Document 3\. Any responsive behavior not defined in Document 6\. Any design decision made independently without a Figma reference. Any tracking script installed directly in Webflow page head outside of GTM. Any form that submits without GoHighLevel webhook confirmation. Any go-live without passing every item on the checklist in Section 14\. Particle opacity above rgba(201,168,76,0.10) at any time. More than one signal transmission is active simultaneously after the hero initialization sequence completes. Any animation on width, height, margin, padding, top, or left properties.

---

