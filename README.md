# cgl-crawl

Comprehensive content crawl, extraction, and strategic analysis of **Common Ground Literacy** (https://www.commongroundliteracy.com/) — packaged for handoff to Claude Design for a full website restyle.

> **Crawled:** 2026-05-04 · **Source:** https://www.commongroundliteracy.com/ · **Pages mirrored:** 35 · **Files captured:** 188

---

## Repo map

| Folder | What's in it |
|---|---|
| `raw_html/` | Full `wget --mirror` of the live site. Untouched HTML, JS, CSS, and original asset paths. Use as source-of-truth for any text not already extracted. |
| `images/` | Curated, renamed, design-ready image set, organised by purpose (logos, content, curriculum, assessment, prizes, students, blog, icons). |
| `resources/` | The 3 PDFs published on the live site (assessment rubric + sample report ×2). |
| `content/` | Structured Markdown extraction of every main page and key blog post — verbatim copy where it matters, plus image/PDF references. |
| `analysis/` | Strategic synthesis: brand/vision/mission, teaching materials catalog, full site inventory. |
| `plans/` | Two action plans: website restructuring + marketing strategy. |

---

## Key documents — read in this order

### 1. Understand the brand
- **`analysis/01-vision-mission-brand.md`** — Mission, Vision, Values, Brand voice, vocabulary to protect, visual-identity notes, tagline candidates.

### 2. Understand the product
- **`analysis/02-teaching-materials-catalog.md`** — The full Progress Plan (4 stages × 8 levels × 200+ skills), badge system, reward economy, programs, sources cited, materials library scale.

### 3. Understand the existing site
- **`analysis/03-site-inventory.md`** — Page list, asset list, gaps and known issues.
- **`content/01-homepage.md`** through **`content/06-ddmhw-blog.md`** — page-by-page verbatim copy.

### 4. Plan the rebuild
- **`plans/01-website-restructuring-plan.md`** — New IA, page-by-page rewrite spec, content cleanup checklist, technical recommendations, phased rollout.
- **`plans/02-marketing-strategy-plan.md`** — Positioning, messaging, channels, SEO roadmap, conversion funnel, pricing, KPIs, 90-day execution checklist.

---

## TL;DR for Claude Design

### The product in one sentence
> Common Ground Literacy (CGL) is a structured, compassion-first English-language literacy program teaching ages 2 through adult, built around a proprietary "whole-voice" curriculum (the **Progress Plan**) that maps **208 skills across 4 stages and 5 active levels**, founded and taught by **Teacher Mike** in Hong Kong since **2012**.

### Mission (proposed)
> To give every learner — regardless of age, ability, or background — a self-sustaining and self-improving English-language voice, through a structured, compassionate, whole-voice literacy program.

### Vision (proposed)
> A world in which literacy is not performative but cultivative — where every student carries a unique, growing, confident voice into their personal, academic, social, and professional lives.

### Brand vocabulary to keep
**Practice Good Language** · **Whole-voice approach** · **The Progress Plan** · **Literacy Assessment Report** (Portrait + Report) · **Cultivative, not performative** · **Chops · Small Prize · Big Prize** · **The Participator / Performer / Practicer / Planner / Perceiver / Narrator / Appreciation / Self-Expression** · **DDMHW (Dog Did My Homework)**

### The five programs (canonical names recommended)
| Program | Ages | Stages |
|---|---|---|
| **Pre-Literacy** | 2–6 | 1–2 |
| **Foundations** *(currently "Basic" / "General")* | 4–10 | 1–3 |
| **Catch-Up** | 8–16 | 1–3 |
| **Voice Growth** *(currently "Intermediate & Advanced" / "Literacy Growth")* | 12+ incl. adults | 1–3 |
| **Custom** | All ages | Bespoke |

### What the site is missing (top 5 fixes)
1. No standalone **About / Mission / Vision** page.
2. **Inconsistent program names** across pages.
3. **No conversion path** — no pricing, no booking, no email capture.
4. **No mobile-first layout** — Weebly templates with walls of text.
5. **Stale signal** — blog dormant since 2021, multiple "In Development" / "Renovating" notices.

### What the site has that's exceptional (preserve)
1. The **Progress Plan** — the most defensible curriculum asset.
2. **Multilingual testimonials** (English / Mandarin / French / Korean).
3. The **whole-voice / cultivative-not-performative** thesis.
4. The **TV Show Guide** — a real content moat.
5. The **DDMHW / "Dog" mascot** — endearing, ownable.

### Visual direction (brief)
- Mobile-first; one CTA per fold.
- Develop a **single illustrated style** for the four Stage Portraits.
- Lean into the existing **street-sign / badge metaphor** for journey/progression.
- Treat **CGL** (institutional) and **DDMHW** (blog) as related but visually distinct.
- Make the **Progress Plan interactive** — it is the product demo.

---

## Quick-reference inventory

- **6** primary nav pages (Home, Research, Why CGL, Progress Plan, TV Guide, DDMHW)
- **11** blog posts under DDMHW (last published Oct 2021)
- **3** PDFs (sample assessment ×2, Stage 1 rubric)
- **44** curated images organised in `images/`
- **140+** raw images preserved in `raw_html/uploads/`
- **2** email contacts: `commongroundliteracy@gmail.com` (parents), `commongroundliteracyteacher@gmail.com` (educators)
- **1** social channel: Facebook (no Instagram, X, LinkedIn, YouTube currently)
