# Site Inventory & Crawl Manifest

Snapshot of the live site `https://www.commongroundliteracy.com/` mirrored to `raw_html/` on the date of this crawl (2026-05-04).

## 1. Domain & platform
- Domain: **commongroundliteracy.com**
- CMS / hosting: **Weebly** (footer: "Proudly powered by Weebly")
- Robots: `raw_html/robots.txt`
- CDN scripts under `raw_html/cdn-cgi/` (Cloudflare email obfuscation)
- Theme assets under `raw_html/files/theme/`

## 2. Top-level pages (6 in primary nav)

| # | Path | Title | Local file |
|---|---|---|---|
| 1 | `/` | Home — *Practice Good Language* | `raw_html/index.html` |
| 2 | `/cgl-research.html` | CGL Research | `raw_html/cgl-research.html` |
| 3 | `/why-cgl.html` | Why CGL | `raw_html/why-cgl.html` |
| 4 | `/progress-plan.html` | Progress Plan | `raw_html/progress-plan.html` |
| 5 | `/tv-show-guide.html` | TV Show Guide | `raw_html/tv-show-guide.html` |
| 6 | `/ddmhw.html` | DDMHW (blog) | `raw_html/ddmhw.html` |

## 3. Blog / DDMHW pages

| Type | Count | Location |
|---|---|---|
| Blog posts (individual) | 11 | `raw_html/ddmhw/*.html` (excluding category/archive/previous folders) |
| Category index pages | 5 | `raw_html/ddmhw/category/*.html` |
| Monthly archive pages | 7 | `raw_html/ddmhw/archives/*.html` |
| Pagination | 5 | `raw_html/ddmhw/category/all/*.html`, `raw_html/ddmhw/previous/*.html` |

**Total HTML pages mirrored: 35**

## 4. Static assets

| Type | Count | Location |
|---|---|---|
| Images (jpg/jpeg/png/etc.) | ~140 | `raw_html/uploads/1/2/5/5/125511862/` and subfolders |
| PDFs | 3 | (assessment rubric + sample report ×2) |
| Theme JS | 6 | `raw_html/files/theme/` |
| Cloudflare email script | 1 | `raw_html/cdn-cgi/scripts/5c5dd728/` |
| Total files in mirror | **188** | |

## 5. Curated images relocated to `images/`

Cleaned & renamed copies live under `images/` so the design team has a manageable working set.

| Folder | Purpose | Count |
|---|---|---|
| `images/logos/` | Logo + wordmark | 2 |
| `images/content/` | Hero, banners, illustrations, parent/student/teacher photos | 12 |
| `images/curriculum/` | Progress Plan chart, stage portraits, badges, cards, data tables | 16 |
| `images/assessment/` | Assessment process imagery | 2 |
| `images/prizes/` | Reward economy | 1 |
| `images/students/` | Student feature photos | 2 |
| `images/blog/` | Blog post featured images | 2 |
| `images/icons/` | Platform logos & flags for TV guide | 7 |

(See `images/` directory for the full list — 44 curated files.)

## 6. PDFs in `resources/`

| File | Source URL path | Use |
|---|---|---|
| `resources/sample_assessment_report.pdf` | `/uploads/1/2/5/5/125511862/sample_assessment_report.pdf` | Sample of CGL's signature assessment artifact |
| `resources/sample_assessment_report-docx.pdf` | `/uploads/1/2/5/5/125511862/sample_assessment_report.docx.pdf` | Same, as DOCX-export |
| `resources/assessment_rubric_stage_1_only.pdf` | `/uploads/1/2/5/5/125511862/assessment_rubric_202two_stage_1_only.pdf` | The only rubric publicly published |

## 7. External links / endpoints referenced on site

- `mailto:commongroundliteracy@gmail.com` (general)
- `mailto:commongroundliteracyteacher@gmail.com` (educator partnerships)
- Facebook: `https://www.facebook.com/profile.php?id=100084779354654`
- Edutopia FAQ source (Parent Partnership 2013 article)
- thepoke.co.uk — *The Chaos* poem (Stage 2→3 task)
- nationsreportcard.gov — NAEP data
- thoughtcatalog.com — 40 emotion words article
- buzzfeed.com — *Big Bird International Colors* (in TV guide)
- Multiple YouTube playlists for individual TV shows
- Bored Panda — Parent reading hacks article
- CafeMom — 10 Outrageous Homework Assignments

## 8. Known site issues identified during crawl

| Issue | Impact | Where seen |
|---|---|---|
| Naming inconsistency for class types between Home and Why CGL | Confuses prospective parents | Home vs. Why CGL |
| CGL Research page chapters 11–13 marked as **Preview** | Looks unfinished | `/cgl-research.html` |
| Stage 4 content + 3 badges marked **In Development** | Looks unfinished | `/progress-plan.html` |
| Blog dormant since Oct 2021 | Suggests inactive site | `/ddmhw.html` |
| Two blog posts ("Bad Homework #3", "Hacks to Trick…") are pointers to external articles with no original content | Low value | DDMHW |
| Cloudflare email obfuscation around "[email protected]" mailtos | Decoded mailto links partially broken in mirror | Footers |
| Long static TV Show Guide page (single huge scroll) | Discoverability/SEO loss | `/tv-show-guide.html` |
| No labeled "About / Mission / Vision" page | Mission scattered across pages | Site-wide |
| No phone number, address, pricing, or class-schedule transparency | Friction for parents | Site-wide |
| No newsletter / email capture | Misses lead-gen | Site-wide |
| No SSL/security warning issues observed | OK | — |

## 9. Information NOT currently on the site (gaps)
- Founder bio / About page (only inside one blog post).
- Pricing / class fee structure.
- Class schedule (real availability).
- Address / location of physical classes (Hong Kong is mentioned, no specifics).
- Phone / WhatsApp number.
- Privacy policy, terms of service.
- Press / media coverage.
- Public testimonial videos.
- Online demo / sample lesson.
- Booking / payment flow.
- Educator partnership terms.
- Career / hiring info.
- Newsletter signup / lead magnet.
