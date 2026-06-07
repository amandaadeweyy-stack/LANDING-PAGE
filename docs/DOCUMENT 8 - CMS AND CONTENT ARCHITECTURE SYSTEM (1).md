

# **DOCUMENT 8 — CMS AND CONTENT ARCHITECTURE SYSTEM**

*Art of Tekk | Website Build Document Set | Version 1.0*

**For: Webflow Developer and Art of Tekk Internal Team**

---

## **SECTION 1 — DASHBOARD ARCHITECTURE AND UPDATE METHODS**

Before defining individual metrics the developer and Founder need to understand how dashboard content is updated across the three technical layers of the dashboard system.

### **The Three Technical Layers**

**Layer 1 — Hardcoded design elements.** These elements are built directly into the Webflow design. Changing them requires developer access to the Webflow designer. They are used for structural elements that change infrequently — graph shape, sidebar navigation labels, automation names. At launch several metric values are hardcoded because no CMS or automation connection exists yet.

**Layer 2 — CMS-driven elements.** These elements pull their content from the Webflow CMS. The Founder updates them without developer involvement by editing the corresponding CMS entry. Changing a CMS-driven metric value takes less than two minutes — open Webflow CMS, find the Dashboard Metrics collection, update the value, publish. No developer required.

**Layer 3 — Automation-connected elements.** These elements receive their values from a Make automation that runs on a defined schedule — daily, weekly, or real-time. The automation pulls data from GoHighLevel, GA4, or Make itself and pushes the updated value to the Webflow CMS via the Webflow API. The Founder never manually updates these — the automation handles it. This is the Phase 2 and Phase 3 state for most metrics.

### **The Dashboard Metrics CMS Collection**

The developer creates a dedicated CMS collection — Dashboard Metrics — in addition to the four primary collections defined in Section 3\. This collection stores every updateable metric value. The Founder updates values through this collection. The Make automation pushes updates to this collection via the Webflow API in Phase 2 and Phase 3\.

---

## **SECTION 2 — CMS ARCHITECTURE PHILOSOPHY**

### **The Scalability Principle**

Every major content type exists as a scalable CMS system — not as individually designed static pages. Adding a new case study means creating a new CMS entry — not building a new page. Adding a new Insights post means entering content into the CMS — not designing a new layout. Adding a new vertical happens through a defined protocol — not a custom build.

This architecture means the ecosystem scales structurally and intelligently without requiring developer involvement for standard content operations. The Founder or designated content operator publishes all standard content — posts, case studies, resources, testimonials — without any developer assistance after handoff.

### **CMS Scalability Goals**

The CMS architecture supports the following future expansions without requiring structural rebuild.

New vertical declarations — the vertical tag option field is updated to include the new vertical. All CMS collection filters automatically include the new vertical. The Website Vertical Expansion Protocol governs the complete process.

New content types — additional CMS collections can be added within the existing architecture. The current four collections provide the foundation. Future collections for operational reports, client portal content, and intelligence summaries can be added as phases progress.

Dashboard evolution — dashboard components are designed as modular reusable elements. As Phase 2 and Phase 3 introduce live data connections the visual components do not require redesign — only the data source changes.

Client portal expansion — the CMS structure anticipates the Phase 2 client portal. The case study collection, the resources collection, and future client-specific collections all feed into the Softr client portal architecture without requiring restructuring.

---

## **SECTION 3 — PRIMARY CMS COLLECTIONS**

Four CMS collections govern all dynamic content in the ecosystem. Complete field specifications are defined in Document 7 Section 10\. This section defines the purpose, the publishing standards, and the operational behavior of each collection.

### **Collection 1 — Insights Posts**

**Purpose.** The Insights collection is the primary content engine of the ecosystem. It drives organic search traffic, builds AI search visibility, establishes Art of Tekk as the authority voice of the Growth Infrastructure category, and converts content readers into assessment bookings.

**Content standards.** Every Insights post meets the following standards before publication.

Minimum length — 1,500 words for standard posts. 2,500 words for vertical intelligence pieces. 3,000 words for methodology documentation pieces. No exceptions. Short posts do not rank and do not establish authority.

Proof density — minimum three proof references from the Document 138 proof asset hierarchy per every 1,000 words. A 1,500-word post has a minimum of four proof references.

**Vertical tag field.** Every Insights post is tagged to one or more verticals using the Vertical Tag option field. This field powers the vertical content feeds on each vertical page — the three most recent posts tagged to that vertical appear automatically in Section 5 of the vertical page. The option field values must exactly match the vertical names used across all other CMS collections.

**Publishing workflow.** Content is produced by the Founder or designated content operator. The Founder reviews and approves all content before the Active switch is set to on. No post is published without Founder approval.

**Phase 1 content.** Five Phase 1 Insights posts are produced and published before website launch. Post 1 — What Is Growth Infrastructure. Post 2 — Marketing Agency vs Growth Infrastructure Firm. Post 3 — The GI-OS Complete Guide. Post 4 — Home Services Missed Call Revenue Calculation. Post 5 — Home Services Revenue System.

### **Collection 2 — Case Studies**

**Purpose.** The Case Studies collection powers the Proof page case study registry and the case study cards displayed across the site. It is the primary proof architecture of the ecosystem.

**Phase 1 placeholder standard.** At launch no client case studies are live yet. Six placeholder case study entries are created — one per declared vertical. Each placeholder entry has the Phase 1 Anonymized switch set to on. The placeholder card displays in the Proof page case study registry under the correct vertical filter immediately. As real case studies are approved and published the placeholder entry is replaced with the live case study entry.

**Proof page filter bar.** The filter bar above the case study grid on the Proof page filters case studies by the Vertical field in the Case Studies CMS collection. Six filter buttons — Home Services, Industrial B2B, Lifestyle Brands, Clinics and Medspas, Law Firms, B2B SaaS — plus an All button. The filter bar is present at launch with placeholder cards for each vertical. As case studies are published the filter routes to live case study cards. No rebuild required — only CMS content updates.

**Case study approval standard.** Every case study follows the Document 62 case study framework and approval process. No case study is published without written client approval on file per Document 62\. The Phase 1 Anonymized switch is used for any case study where the client prefers anonymized presentation during Phase 1 of the relationship.

### **Collection 3 — Resources and Lead Magnets**

**Purpose.** The Resources collection powers the Resources index page and the lead magnet download flows across the site. Resources are gated behind an email capture form — downloading a resource creates a GoHighLevel contact record with the correct source attribution.

**Phase 1 resources.** Three lead magnet resources are completed as PDF files before website launch. Resource 1 — Revenue Leak Checklist. Resource 2 — Growth Systems Scorecard. Resource 3 — 7 Revenue Gaps Costing You Leads. Each resource has a corresponding CMS entry with the Active switch set to on.

**Vertical tag field.** Every resource is tagged to one or more verticals. Resources appear on the Resources index page filtered by vertical. The Vertical Tag option field values must exactly match the vertical names used across all other CMS collections.

**Download flow.** When a visitor downloads a resource — they complete a form with name, email, and vertical. The form submission creates a GoHighLevel contact record with the source tag Resource-Download-\[Resource Name\]. The contact enters the New Lead pipeline stage. The speed-to-lead automation fires within 60 seconds.

### **Collection 4 — Testimonials**

**Purpose.** The Testimonials collection powers all testimonial displays across the site — the homepage social proof section, vertical page testimonial sections, and the Proof page testimonial section.

**Vertical field.** Every testimonial is tagged to the client's vertical. This allows vertical-specific testimonial filtering — each vertical page displays testimonials from clients in that vertical where available.

**Phase 1 testimonial standard.** At launch the Founder's existing testimonials and any testimonials from current client relationships that have been approved per the Document 138 approval process are entered. The Active switch is set to on only for testimonials with written approval on file.

---

## **SECTION 4 — CMS COLLECTION FIELD SPECIFICATIONS SUMMARY**

Complete field-level specifications are defined in Document 7 Section 10\. The following is the operational summary for each collection.

**Insights Posts collection fields.** Title, Slug (auto-generated from title — confirm before publishing, never change after publishing), Rich Text body, Author, Publish Date, Category (option field — Methodology, Vertical Intelligence, Case Intelligence, Industry Research, Growth Infrastructure), Vertical Tag (option field — multi-select — Home Services, Industrial B2B, Lifestyle Brands, Clinics and Medspas, Law Firms, B2B SaaS), Meta Title, Meta Description, Featured Image, Active (switch — defaults off), Featured (switch — defaults off — controls homepage and index featured placement), Read Time (number field — calculated at publishing — minutes).

**Case Studies collection fields.** Title, Slug, Client Industry Description, Vertical (option field — Home Services, Industrial B2B, Lifestyle Brands, Clinics and Medspas, Law Firms, B2B SaaS), Engagement Type (option field — Sprint, Installation, Growth Infrastructure Partner), Challenge Summary (plain text), Solution Summary (plain text), Result 1 Metric, Result 1 Label, Result 2 Metric, Result 2 Label, Result 3 Metric, Result 3 Label, Testimonial Quote, Testimonial Attribution, Featured Image, Active (switch — defaults off), Phase 1 Anonymized (switch — defaults on), Featured (switch — defaults off).

**Resources and Lead Magnets collection fields.** Title, Slug, Description (plain text — two sentences maximum), Vertical Tag (option field — multi-select), Resource Type (option field — Checklist, Scorecard, Guide, Calculator, Template), PDF File (file upload field), Cover Image, Active (switch — defaults off), Featured (switch — defaults off), GoHighLevel Source Tag (plain text — used to configure the form source attribution for this resource — format Resource-Download-\[Resource Name\]).

**Testimonials collection fields.** Quote (Rich Text — short — two to four sentences maximum), Attribution Name, Attribution Title, Attribution Company, Vertical (option field — single select), Active (switch — defaults off), Featured (switch — defaults off).

**Dashboard Metrics collection fields.** Metric Name, Metric Value (plain text — displayed exactly as entered — format the value correctly including units — example 847 or 94% or 60 seconds), Metric Label (plain text — the label displayed below the value), Metric Position (number field — controls display order), Last Updated (date field — updated manually or by Make automation), Active (switch — defaults off — turn on when the value is confirmed accurate).

---

## **SECTION 5 — CMS OPERATIONAL STANDARDS**

### **Option Field Governance**

Option fields are not editable by content editors after configuration. Changes to option field values — adding a new vertical, adding a new category — require developer access to the Webflow CMS collection settings. This is intentional — it ensures filter consistency across all four collections and prevents content editors from creating orphaned tags.

When a new vertical is declared per the Website Vertical Expansion Protocol — the developer adds the new vertical name as a new option to the Vertical Tag field in the Insights Posts collection, the Vertical field in the Case Studies collection, the Vertical Tag field in the Resources collection, and the Vertical field in the Testimonials collection. All four option field updates are completed before the new vertical page is built. Confirm all four updates are complete before proceeding to page build.

### **Switch Field Defaults**

All switch fields default to the most conservative setting. Active defaults to off — content is not live until the Founder explicitly sets it to on. Phase 1 Anonymized defaults to on — case study entries are anonymized by default until explicitly deactivated. Featured defaults to off — content is not featured until explicitly promoted.

This default pattern prevents accidental publishing of unreviewed content and ensures the Founder maintains editorial control over all live content at all times.

### **Rich Text Style Standards**

All Rich Text fields use a defined style guide configured in Webflow. H2, H3, body paragraph, blockquote, bold, hyperlink, and image styles are pre-configured in the Webflow Rich Text global styles so content editors do not need to manually apply styles. The developer configures these global styles before the content editor handoff session.

### **Slug Management**

Slugs are auto-generated from the title field in Webflow. The developer confirms every slug before the first publish — slugs cannot be changed after a page is indexed without creating a redirect. The redirect protocol — every changed slug gets a 301 redirect from the old slug to the new slug configured in Webflow's URL redirect manager — is applied immediately if a slug must be changed after indexing.

---

## **SECTION 6 — VERTICAL CONTENT FEED CONFIGURATION**

Each vertical page displays the three most recent Insights posts tagged to that vertical in Section 5 — Insights — of the vertical page. This section is a CMS-driven feed.

**Configuration standard for each vertical page.** Add a Collection List component connected to the Insights Posts collection. Set the filter — Vertical Tag contains \[vertical name\]. Set the sort — Publish Date descending. Set the limit — three items. Apply the Insight Article Card component design to each collection item per the Figma specification.

At launch the feed is empty on most vertical pages — no Insights posts are tagged to most verticals yet. The feed section displays a placeholder state defined in the Figma file until the first tagged post is published for that vertical. The developer configures the placeholder state as the empty state of the Collection List component.

---

## **SECTION 7 — DASHBOARD METRICS CMS CONFIGURATION**

The Dashboard Metrics CMS collection stores every metric value displayed in the dashboard ecosystem on the website. At launch all metrics are representative data — placeholders that communicate the type of intelligence the system produces without displaying actual client data.

**Phase 1 representative values standard.** Every dashboard metric displayed at launch is representative data. Representative data is realistic — it reflects the ranges and formats of real metrics Art of Tekk generates for clients — but it is not from any specific client engagement. The Founder approves all representative values before launch. No metric value that could be confused with a specific client's data is used.

**Phase 2 transition.** In Phase 2 selected dashboard metrics transition from representative data to Art of Tekk's own operational data — active client count, automations deployed, assessments completed. These metrics are updated by the Founder manually through the Dashboard Metrics CMS collection or automatically through the Make automation that pushes data from GoHighLevel to the Webflow CMS via the Webflow API on a weekly schedule.

**Phase 3 transition.** In Phase 3 the live data connection is established for the primary dashboard metrics — the Make automation runs on a daily or real-time schedule pulling data from GoHighLevel and pushing to the Dashboard Metrics CMS collection automatically.

---

## **SECTION 8 — PHASE 1 CONTENT LAUNCH CHECKLIST**

Every content item on this checklist is confirmed complete before the website is published to the production domain.

### **CMS Configuration**

☐ All four primary CMS collections configured with correct field specifications per Document 7 Section 10\. ☐ Dashboard Metrics collection configured with all fields. ☐ All option lists populated — values exactly match filter button labels across all collections. ☐ All switch fields defaulting to correct states — Active off, Phase 1 Anonymized on, Featured off. ☐ Rich Text global styles configured — H2, H3, Paragraph, Blockquote, Bold, Link, Image. ☐ Proof page filter bar configured and tested — each vertical filter shows correct placeholder card. ☐ Vertical content feeds configured on all six vertical pages — filter by vertical tag, sort by date, limit three. ☐ Vertical content feeds empty state placeholder configured on all six vertical pages. ☐ Sample content entered in each collection for CMS template testing — confirmed display correctly before removing samples. ☐ Dashboard Metrics collection populated with Phase 1 representative values — Founder has approved all values. ☐ All Dashboard Metrics Active switches set to on for all Phase 1 values.

### **Phase 1 Content**

☐ Five Phase 1 Insights posts written, reviewed by Founder, and published. ☐ Post 1 — What Is Growth Infrastructure — published. ☐ Post 2 — Marketing Agency vs Growth Infrastructure Firm — published. ☐ Post 3 — The GI-OS Complete Guide — published. ☐ Post 4 — Home Services Missed Call Revenue Calculation — published. ☐ Post 5 — Home Services Revenue System — published. ☐ Three lead magnet resources completed as PDF files. ☐ Resource 1 — Revenue Leak Checklist — PDF complete, CMS entry created, Active switch on. ☐ Resource 2 — Growth Systems Scorecard — PDF complete, CMS entry created, Active switch on. ☐ Resource 3 — 7 Revenue Gaps Costing You Leads — PDF complete, CMS entry created, Active switch on. ☐ Six placeholder case study entries created — one per vertical — Phase 1 Anonymized switch on. ☐ All three thank you pages built — resource download triggers confirmed. ☐ GoHighLevel source attribution confirmed for all three resource download forms — test submission creates contact with correct source tag and pipeline stage.

### **Content Editor Handoff**

☐ Content editor reference document produced and delivered to Founder. ☐ Image upload guidelines confirmed in reference document — maximum 200KB per image, correct dimensions per content type. ☐ CMS walkthrough session completed with Founder. ☐ Founder confirms ability to publish Insights posts without developer assistance. ☐ Founder confirms ability to activate case studies without developer assistance. ☐ Founder confirms ability to activate resources without developer assistance. ☐ Founder confirms ability to update Dashboard Metrics values without developer assistance.

---

## **SECTION 9 — WEBFLOW CMS CONFIGURATION STANDARDS**

The CMS is configured so that the Founder can publish Insights posts, add case studies, update resources, update testimonials, and update dashboard metrics without developer assistance after handoff.

All Rich Text fields use a defined style guide in Webflow. H2, H3, body, quote, and image styles are pre-configured so content editors do not need to manually style content.

All Option fields use a defined option list that matches the filter categories on the Insights index page, the Proof page filter bar, and the Resources index. Option lists are not editable by content editors — changes require developer access.

All Switch fields default to the most conservative setting — Active defaults off, Phase 1 Anonymized defaults on, Featured defaults off.

**Proof page filter bar.** The filter bar above the case study grid on the Proof page filters case studies by the Vertical field in the Case Studies CMS collection. Six filter buttons — Home Services, Industrial B2B, Lifestyle Brands, Clinics and Medspas, Law Firms, B2B SaaS — plus an All button. The filter bar is present at launch with placeholder cards for each vertical. As case studies are published the filter routes to live case study cards. No rebuild required — only CMS content updates.

**Vertical content feeds.** Each vertical page displays the three most recent Insights posts tagged to that vertical. This is a CMS-driven feed filtered by the Vertical Tag field in the Insights Posts collection. The developer configures the filter on each vertical page template during build.

---

## **SECTION 10 — CMS COLLECTION UPDATES WHEN A NEW VERTICAL IS DECLARED**

When a new vertical is declared per Document 82.2 and the Website Vertical Expansion Protocol — all four primary CMS collections must be updated before the new vertical page is built. This is a developer action — option fields cannot be updated by content editors.

**Collection 1 — Insights Posts — Vertical Tag field.** Add new vertical name as a new option. Use the short display name — not the full page title.

**Collection 2 — Case Studies — Vertical field.** Add new vertical name as a new option. Same format as existing options.

**Collection 3 — Resources and Lead Magnets — Vertical Tag field.** Add new vertical name as a new option.

**Collection 4 — Testimonials — Vertical field.** Add new vertical name as a new option.

**Placeholder case study entry.** Add one placeholder Case Study Card entry to the Case Studies collection with the new vertical tag and Phase 1 Anonymized switch on. The placeholder card displays in the Proof page case study registry under the new vertical filter immediately after the vertical is declared.

Confirm all four CMS collection updates plus the placeholder case study entry are complete before proceeding to the vertical page build phase.

---

