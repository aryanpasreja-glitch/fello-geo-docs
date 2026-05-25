# GEO Implementation Checklist

A universal, ordered action list for implementing GEO on any SaaS website. Items are ordered by ROI — highest impact, lowest effort first.

**For agents:** Work through this list top-to-bottom. Each item has enough context to act on without additional research.

---

## Phase 1: Foundation (Hours 1-8, Highest ROI)

### 1.1 Create /llms.txt
- [ ] Write `/llms.txt` with: company definition, product description, pricing, key stats, leadership bios, content index
- [ ] Write `/llms-full.txt` with extended detail
- [ ] Add comment reference in `robots.txt`
- [ ] Verify both files return 200 at `/llms.txt` and `/llms-full.txt`
- **Format:** See `llms-txt-guide.md` and `examples/llms.txt`

### 1.2 Fix Schema — Organization
- [ ] Check what Organization schema currently exists on homepage
- [ ] Add missing fields: `foundingDate`, `founder` (Person), `contactPoint`, `knowsAbout`, `sameAs`
- [ ] `sameAs` array must include: LinkedIn, Twitter, G2, Crunchbase, any Wikipedia/Wikidata URL
- [ ] Validate at [search.google.com/test/rich-results](https://search.google.com/test/rich-results)
- **Template:** `schemas/organization.json`

### 1.3 Add SoftwareApplication Schema
- [ ] Add to homepage `<head>` (alongside Organization, not replacing it)
- [ ] Fill `applicationCategory`, `applicationSubCategory`, `operatingSystem`
- [ ] Include `offers` with actual pricing range
- [ ] Include `featureList` with real feature names
- [ ] Nest `AggregateRating` if you have 10+ reviews on G2/Capterra
- **Template:** `schemas/software-application.json`

### 1.4 Add FAQPage Schema to Pricing Page
- [ ] Identify all Q&A content on pricing page
- [ ] Write `acceptedAnswer.text` as complete standalone answers (no "see above")
- [ ] Add schema to pricing page `<head>`
- [ ] Validate for FAQ rich results
- **Template:** `schemas/faq-page.json`

### 1.5 Fix Blog Author Attribution
- [ ] Audit all blog/article pages for author field
- [ ] Replace "Admin" / company-name with real human names
- [ ] Create author profile page for each author with: photo, bio (3-5 sentences), credentials, LinkedIn URL
- [ ] Update BlogPosting schema `author` field to point to Person entity `@id`
- **Template:** `schemas/person.json`, `schemas/blog-posting.json`

### 1.6 Add BreadcrumbList to All Non-Homepage Pages
- [ ] Generate BreadcrumbList JSON-LD for each page based on URL hierarchy
- [ ] Inject via CMS template (once) rather than page-by-page
- **Template:** `schemas/breadcrumb.json`

---

## Phase 2: Entity & Authority (Week 1-2)

### 2.1 Create Wikidata Entity
- [ ] Go to [wikidata.org](https://www.wikidata.org) and create account
- [ ] Create new item: company name
- [ ] Add claims:
  - P31 (instance of) → Q891723 (software company)
  - P856 (official website) → your URL
  - P571 (inception/founded) → founding year
  - P159 (headquarters location) → city
  - P169 (CEO) → person entity (create if needed)
  - P18 (image) → company logo
- [ ] Copy the Q-number (e.g., Q12345678)
- [ ] Add Q-number to Organization schema `sameAs` array
- **Why:** This is the #1 fix for ChatGPT entity disambiguation

### 2.2 Claim Google Knowledge Panel
- [ ] Search your company name on Google
- [ ] If Knowledge Panel appears: click "Claim this Knowledge Panel"
- [ ] If not: use [google.com/intl/en_us/about/products](https://about.google/products/) to submit entity
- [ ] Use: G2 page, Inc. 5000 listing, HousingWire mention as supporting sources
- **Why:** Required for Gemini citations

### 2.3 Register in Bing Webmaster Tools
- [ ] Go to [bing.com/webmasters](https://www.bing.com/webmasters)
- [ ] Add site and verify ownership
- [ ] Submit sitemap
- [ ] Enable IndexNow (generates API key, install plugin or add header)
- **Why:** Required for Bing Copilot visibility

### 2.4 Create/Complete Crunchbase Profile
- [ ] Claim or create [crunchbase.com](https://www.crunchbase.com) profile
- [ ] Fill: founding date, headquarters, description, funding rounds (if any), team members
- [ ] Ensure company name and description exactly match Organization schema
- **Why:** Tier 1 authority source for AI entity resolution

---

## Phase 3: Content Quality (Week 2-3)

### 3.1 Expand About Page
- [ ] Current About page under 500 words? Expand to 800+
- [ ] Required sections: founding story (dates, motivation), leadership bios (photo + credentials + LinkedIn), company milestones, awards
- [ ] Add Person schema for each named leader
- [ ] Add Organization schema with enhanced fields

### 3.2 Content Standard Enforcement
Apply this standard to all new content:
- [ ] Named human author (with bio page)
- [ ] Minimum 1,500 words for blog posts
- [ ] Minimum 3 statistics with cited sources
- [ ] Question-based H2/H3 headings
- [ ] Direct-answer paragraph immediately below each heading
- [ ] No vague superlatives without evidence

### 3.3 Rewrite Top 5 Blog Posts
- [ ] Identify top 5 posts by traffic or topical importance
- [ ] Apply content standard (above) to each
- [ ] Replace generic opening with definitional sentence
- [ ] Add statistics with sources
- [ ] Update BlogPosting schema with new `dateModified`

### 3.4 Create "What is [Product]?" Page
- [ ] Create a dedicated knowledge hub page answering "What is [Product]?"
- [ ] Format: encyclopedic (Wikipedia-style), not promotional
- [ ] Include: definition, how it works, who uses it, key features, pricing overview, company background
- [ ] Add FAQPage schema with 8-10 common questions
- **Why:** This is the single page AI models cite most for branded queries

---

## Phase 4: Platform-Specific (Week 3-4)

### 4.1 Perplexity — Reddit Presence
- [ ] Create accounts (use real names if possible) on r/realestate, r/realtor, r/RealEstateTechnology
- [ ] Answer 3-5 real questions per week — helpful, non-promotional
- [ ] Do not link to your site in first 30 days (triggers spam filters)
- [ ] Encourage satisfied customers to share experiences naturally
- **Timeline:** 3-6 months to show citation impact

### 4.2 Gemini — YouTube Content
- [ ] Audit existing YouTube channel activity
- [ ] Publish minimum 2 educational videos (not promotional demos)
- [ ] Add VideoObject schema to all pages embedding YouTube videos
- [ ] Add descriptive `description` and `transcript` fields to VideoObject schema

### 4.3 Google AIO — Question Optimization
- [ ] Audit top 10 pages for heading structure
- [ ] Convert generic headings ("Our Features") to question headings ("How does [product] score leads?")
- [ ] Add FAQPage schema to all pages with Q&A content

### 4.4 Bing Copilot — LinkedIn
- [ ] Post minimum 3x per week on LinkedIn company page
- [ ] Share blog posts, stats, customer wins
- [ ] Connect employees to company page
- [ ] Aim for 5,000+ followers (current authority threshold)

---

## Phase 5: Technical Cleanup (Ongoing)

- [ ] Verify robots.txt allows: GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended
- [ ] Confirm all pages have `<link rel="canonical">` tags
- [ ] Add `og:type` meta tag to homepage (`content="website"`)
- [ ] Add descriptive alt text to all images (not empty `alt=""`)
- [ ] Add/fix meta descriptions on all key pages
- [ ] Fix any 404 URLs that should be live (e.g., `/blog` → `/blogs` redirect)
- [ ] Audit tracking scripts — target under 20 third-party scripts
- [ ] Add lazy loading to below-fold images
- [ ] Add missing security headers: `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`

---

## Validation Checklist (Before Marking Complete)

After implementing, verify:

- [ ] [Rich Results Test](https://search.google.com/test/rich-results) — no errors on homepage, pricing, blog posts
- [ ] [Schema Validator](https://validator.schema.org/) — all schema validates
- [ ] `/llms.txt` returns 200 with correct content
- [ ] `/robots.txt` allows all AI crawlers (check for GPTBot, ClaudeBot, PerplexityBot)
- [ ] All blog posts have named human authors
- [ ] About page 800+ words with named leadership
- [ ] Google Search Console — check for FAQ rich result appearances
- [ ] Wikidata entity exists and is linked in `sameAs`
- [ ] Crunchbase profile complete and consistent with Organization schema

---

## Scoring After Implementation

Run a GEO score check after each phase:

| Phase | Expected Score Lift |
|---|---|
| After Phase 1 (Foundation) | +10-15 points |
| After Phase 2 (Entity) | +5-8 points |
| After Phase 3 (Content) | +5-8 points |
| After Phase 4 (Platform) | +3-5 points |
| After Phase 5 (Technical) | +2-3 points |
| **Total potential lift** | **+25-39 points** |

A site starting at 49/100 (Poor) should reach 72-88/100 (Good to Excellent) after all phases.
