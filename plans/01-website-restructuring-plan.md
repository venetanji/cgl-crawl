# Website Restructuring Plan

> Audience: Claude Design (and the founder).
> Premise: keep all of CGL's brand equity (whole-voice approach, Progress Plan, badges, chops, DDMHW, multilingual testimonials), strip the Weebly-era cruft, and re-platform around a clear conversion funnel.

---

## 1. Diagnosis of the current site

### What works (preserve)
- A genuinely differentiated curriculum (Progress Plan, 200+ skills, badge system).
- Strong testimonials in 4 languages.
- A serious research backbone (Vygotsky, NAEP, Reading Wars history).
- The TV Show Guide is a real content moat.
- The "DDMHW / Dog" voice is charming and ownable.
- Multiple proof-of-impact stories (Student H, Calvin, Katie, etc.).

### What hurts (fix)
- **No clear homepage call-to-action.** Visitor reads the whole page and still has to email to know if they can sign up.
- **Confused information architecture.** Pages mix "about us," "research," "curriculum," and "marketing copy" with no clear separation.
- **Inconsistent product naming** (Basic vs. General; Intermediate & Advanced vs. Literacy Growth).
- **Mission and About are missing as standalone pages** — they live inside one blog post.
- **No conversion infrastructure.** No newsletter, no lead magnet, no sample lesson, no pricing, no booking.
- **Mobile-hostile Weebly templates.** Long static walls of text. Heavy decorative images at low resolution.
- **Stale signal:** blog dormant since 2021; "In Development" everywhere; "Page is currently being renovated" notice.
- **The DDMHW blog brand bleeds into the institutional brand** at the expense of credibility.
- **The TV Show Guide is one giant scroll** rather than a browsable, filterable, link-shareable resource.

---

## 2. New Information Architecture (IA)

```
/                                  → Home
/about                             → About + Mission + Vision (NEW)
/about/founder                     → Teacher Mike's story (lifted from "Who Are We?")
/about/method                      → The Whole-Voice Approach (NEW – consolidates research)

/programs                          → Programs index (the 5 classes)
/programs/pre-literacy             → Ages 2–6
/programs/foundations              → Ages 4–10  (renamed Basic/General → Foundations)
/programs/catch-up                 → Ages 8–16
/programs/voice-growth             → Ages 12+ adults  (renamed Intermediate & Advanced → Voice Growth)
/programs/custom                   → Bespoke

/progress-plan                     → The curriculum overview (interactive map)
/progress-plan/stage-1             → Socialization
/progress-plan/stage-2             → CGL Reading Method
/progress-plan/stage-3             → Depth, Perspective, Character & Setting
/progress-plan/stage-4             → Voice, Tone, Style & Narratology  (clearly labelled "Coming 2026")
/progress-plan/badges              → All 8 Learning Badges
/progress-plan/assessment          → Literacy Assessment Report explainer + sample download

/research                          → Whole-voice Research Library (rebuilt CGL Research)
/research/why-cultivative          → Performative vs. Cultivative
/research/reading-wars             → Whole-language vs. Phonics vs. Balanced
/research/data                     → NAEP & BIS literacy gaps
/research/whole-voice              → CGL's proposed solution

/resources                         → Public resources hub  (NEW)
/resources/tv-guide                → Searchable TV Show database
/resources/eric-carle              → Curated A–Z Videos (start of a series)
/resources/parents-faq             → 19 questions + CGL answers
/resources/free-starter-pack       → Lead-gen download (NEW)

/blog                              → DDMHW – kept, brand-separated
/blog/[post-slug]

/enroll                            → Booking flow / contact (NEW – primary CTA destination)
/educators                         → For schools / partners (NEW)
/contact                           → Email + Facebook + form

/legal/privacy
/legal/terms
```

---

## 3. Page-by-page rewrite specification

### 3.1 Home (`/`)

**Purpose:** capture parents/educators in 5 seconds; route to *Enroll* or *Programs*.

**Sections (top → bottom):**
1. **Hero**
   - H1: *"Practice Good Language."* (kept)
   - Subhead: *"A structured, compassion-first English literacy program. Ages 2 to adult."*
   - CTA primary: **Find your child's class →** (`/programs`)
   - CTA secondary: **Take the literacy assessment** (`/enroll`)
   - Hero visual: stage-portraits illustration system (extended).
2. **Proof bar** (logo strip + numbers): *Since 2012 · 6 countries · 200+ mapped skills · 8 levels*
3. **The five classes** (card grid, one per program with one-line value prop, age range, status).
4. **The Progress Plan** (animated/interactive teaser → links to `/progress-plan`).
5. **Why CGL is different** (3 pillars: Whole-Voice / Cultivative / Compassion-first).
6. **Multilingual testimonials wall** (English / Mandarin / French / Korean — show original languages, with toggle for translation).
7. **Founder spotlight** (small block, links to `/about/founder`).
8. **Free starter pack** (email capture).
9. **Footer**: contact, social, calendar, schools we serve.

### 3.2 About (`/about`)
- Mission, Vision, Values from `analysis/01-vision-mission-brand.md`.
- "Since 2012" timeline.
- "What we don't do" section (no test-prep grind, no rote drills, no shame).
- Link out to founder page and method page.

### 3.3 The Whole-Voice Method (`/about/method`)
A short explainer page that **summarises** what's currently buried in CGL Research. Three cards:
- **Cultivative, not performative**
- **Voice = Listen + Speak + Read + Write**
- **Metacognition: how to think, not what**
Each links to the full research article.

### 3.4 Programs (`/programs`)
Each program page follows the same template:
- Headline + age range + duration + format
- "What students learn" — pulled from the relevant Stage(s)
- Sample week
- Progression milestones
- Photos (real students with permission, or illustrated)
- Pricing band (from / to) — even if "contact for quote"
- Term schedule for the next academic term
- Inline testimonial filtered to that program
- CTA: **Enroll for [Term] →**

### 3.5 Progress Plan (`/progress-plan`)
**This is the hero feature of the new site.** Make it interactive:
- Master diagram (interactive: click a stage to drill in).
- Skills counter live-updating: 208 / 200+ active.
- Each stage page has its own URL (`/progress-plan/stage-1`) with skills list, badges, materials, sample worksheets.
- A persistent "Where am I?" sidebar shows the journey from Level 1 → 8.
- Stage 4 is shown but tagged **"Coming 2026"** (not "In Development").
- Downloadable Stage 1 rubric (already have it: `resources/assessment_rubric_stage_1_only.pdf`).

### 3.6 Research (`/research`)
Rebuilt as a **library** of articles instead of a 13-chapter scroll. Each chapter becomes its own URL with:
- TL;DR at top
- Sources cited (academic-style)
- "Read related" links
This converts an unfinished long-form essay into an evergreen resource library that can grow.

### 3.7 Resources (`/resources`)
**Genuine SEO and lead-gen play.**
- TV Show Guide rebuilt as a **searchable, filterable database**: filter by age, country, decade, platform, episode length. Each show gets its own page.
- Eric Carle videos / future "A-Z Videos" — gallery format.
- "Hacks to Trick Your Kid to Read More" — rewrite as an actual list (currently it's a stub linking to Bored Panda).
- Parents' FAQ — answer the 19 Edutopia questions in CGL's voice instead of just citing them.
- Free Starter Pack lead magnet (email gated): Stage-1 starter set (5 phonics cards + 1 storybook + Stage-1 rubric + parent guide).

### 3.8 Blog (`/blog` — DDMHW)
- Keep "DDMHW" as the publication name and the dog mascot as the editorial illustration.
- Visually separate it from the institutional brand (different header/treatment, but consistent footer).
- Reactivate with a posting cadence (see Marketing Plan).

### 3.9 Enroll (`/enroll`)
**The conversion page that doesn't exist today.**
- Step 1: child's age → auto-suggests program
- Step 2: term selector (current + next)
- Step 3: short diagnostic questionnaire (or "Book a free assessment")
- Step 4: contact form / WhatsApp / email
- Optional payment / deposit later.

### 3.10 Educators (`/educators`)
- For schools and learning centres wanting to host CGL programs.
- Separate value prop, separate CTA (`[email protected]`).
- Case studies / partner schools.

---

## 4. Content cleanup checklist (before / during redesign)

- [ ] Pick canonical names for the 5 programs (recommended: **Pre-Literacy / Foundations / Catch-Up / Voice Growth / Custom**) and use them everywhere.
- [ ] Write a one-line value prop per program.
- [ ] Lift Mission + Vision from blog post into a real About page.
- [ ] Rewrite "the highest-quality… ever" superlatives into measurable proof points.
- [ ] Remove "Page is currently being renovated" notices.
- [ ] Replace "In Development" labels with concrete dates ("Stage 4 — Coming 2026").
- [ ] Decode all `[email protected]` Cloudflare obfuscations to plain mailtos in source.
- [ ] Add structured data: Organization, LocalBusiness (if HK office), Course (per program), Article (per blog post).
- [ ] Add Open Graph + Twitter Card metadata.
- [ ] Add favicons + apple-touch-icon set.
- [ ] Generate sitemap.xml and submit to Google.
- [ ] Add cookie / privacy notice.
- [ ] Move from Weebly to a stack the design team can actually customise — recommendation: **Astro + Tailwind + MDX** (static, fast, mobile-first, SEO-friendly, easy to template the Progress Plan as interactive components).

---

## 5. Visual / UX direction (for Claude Design)

### Layout principles
- **Mobile first.** Most parents browse on phones.
- **One CTA per screen.** Either *See programs* or *Enroll*. Never both at the same fold.
- **Cards over walls of text.** The current site is 80% body copy.
- **The Progress Plan is the product demo.** Build it as the showpiece interactive component.
- **Multilingual is a feature.** Don't hide the Mandarin/French/Korean — feature them.

### Visual system
- Keep + extend the **street-sign / badge metaphor** for navigation and milestones.
- Develop a **single illustrated style** for the Stage Portraits (currently they're abstract photos). Recommend: hand-drawn, growth-themed, warm palette.
- Treat **CGL** and **DDMHW** as related-but-distinct brands.
- **Keep the dog.** It's an asset, not a liability — but contain it to the blog.

### Accessibility
- WCAG AA minimum: contrast, keyboard nav, focus states, alt text on all images.
- Provide language toggles and proper `lang` attributes for the multilingual testimonials.
- Honour reduced-motion preferences for the interactive Progress Plan.

---

## 6. Technical recommendations

| Area | Current | Recommended |
|---|---|---|
| Platform | Weebly | Astro (static-first) or Next.js |
| Styling | Weebly default | Tailwind + custom design tokens |
| Hosting | Weebly | Cloudflare Pages / Vercel |
| Forms | Weebly contact form | Formspree / Resend / Plausible-friendly form |
| Analytics | None visible | Plausible (privacy-respecting) |
| Email capture | None | ConvertKit / Buttondown |
| Booking | None | Cal.com (assessment slots) |
| Payments (later) | None | Stripe Checkout |
| Search (TV Guide & Resources) | None | Pagefind (works statically) |

---

## 7. Phased rollout

**Phase 1 — Foundation (weeks 1–4)**
- New IA + design system
- Home, About, Programs (×5), Contact, Enroll
- Migrate Progress Plan as static
- Migrate testimonials & reward economy

**Phase 2 — Depth (weeks 5–8)**
- Interactive Progress Plan
- Research library re-publication
- Resources hub + lead magnet (free starter pack)
- Blog migration with new template

**Phase 3 — Acquisition (weeks 9–12)**
- Searchable TV Show database
- Educator portal
- SEO/structured data, sitemap, OG/cards
- Newsletter onboarding flow + first campaign

**Phase 4 — Ongoing**
- Reactivate DDMHW with a real cadence
- Build out Stage 4 content
- A/B test enrollment funnel
- Add parent dashboard (later, if demand)
