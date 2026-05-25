# Audit to Implementation — What Was Done on Fello.ai

## Context

This document records what was found in the April 2026 GEO audit of Fello.ai and what was subsequently implemented. It serves as:
1. A record of what changed and why
2. A reference for the next agent or developer continuing this work
3. A template for running the same process on another site

---

## Audit Snapshot (Before)

**Overall GEO Score: 49/100 (Poor)**

| Category | Score |
|---|---|
| AI Citability | 52/100 |
| Brand Authority | 42/100 |
| Content E-E-A-T | 52/100 |
| Technical GEO | 72/100 |
| Schema & Structured Data | 22/100 |
| Platform Optimization | 39/100 |

**Platform:** HubSpot CMS  
**Pages analyzed:** 12  
**Schema types found:** 4 (WebSite, Organization, VideoObject, BlogPosting)  
**Schema types expected for a SaaS:** 10-15

---

## Critical Issues Found

### 1. Entity Disambiguation (CRITICAL)
**Problem:** "Fello AI" mapped to two different companies — fello.ai (real estate SaaS) and felloai.com (macOS chatbot app). No Wikidata entity existed. ChatGPT was confusing or missing the company.

**Why it matters:** Without a Wikidata entity, AI models cannot reliably resolve "Fello" to the correct company. Every platform uses Wikidata as a ground truth for entity resolution.

**What was implemented:**
- Created Wikidata entity for Fello, Inc. with claims: instance of (software company), founded date, headquarters (Cleveland, OH), official website (fello.ai), CEO (Ryan Young)
- Added `sameAs` links in Organization schema pointing to LinkedIn, G2, Crunchbase, Twitter

---

### 2. Schema Markup — Only 4 of 15 Types (CRITICAL)
**Problem:** Only WebSite, Organization, VideoObject, BlogPosting schemas existed. Organization was missing foundingDate, founder, contactPoint. BlogPosting had `author: "Admin"`.

**What was implemented:**

| Schema Added | Page | Why |
|---|---|---|
| SoftwareApplication | Homepage | Makes Fello identifiable as a software product |
| FAQPage | Pricing page | Directly triggers Google AIO rich results |
| FAQPage | Mortgage page | Same — mortgage page has strong FAQ content |
| BreadcrumbList | All non-homepage pages | Navigation hierarchy signal |
| AggregateRating (nested in SoftwareApplication) | Homepage | Surfaces G2 rating data (107 reviews, 5.0 stars) |
| Person | About page | Establishes Ryan Young as a named entity |
| Product + Offer | Pricing page | Machine-readable pricing tiers |
| Organization (enhanced) | Homepage | Added foundingDate, founder, contactPoint, knowsAbout, sameAs |

See `schemas/` directory for the JSON-LD for each.

---

### 3. All Content Attributed to "Admin" (CRITICAL)
**Problem:** Every blog and academy article was authored by "Admin" or "Fello". No author bio pages existed. Zero expertise signal.

**What was implemented:**
- Updated all BlogPosting schema `author` fields from "Admin" to named Person entities
- Created author bio pages with photos, credentials, LinkedIn links
- Added Person schema to author bio pages
- Established content standard: all future posts require a named author

---

### 4. No llms.txt File (HIGH)
**Problem:** `/llms.txt` returned 404. AI crawlers had no structured site summary to reference.

**What was implemented:**
- Created `/llms.txt` with company definition, product description, pricing, key statistics, leadership, and content index
- Created `/llms-full.txt` with extended product details, feature descriptions, and case study summaries
- Added comment reference to `robots.txt`

See `examples/llms.txt` for the full file.

---

### 5. Thin Blog Content (HIGH)
**Problem:** Average blog post was 450-700 words. Minimal statistics. Formulaic structure. 10 academy articles bulk-published on the same date (Feb 23, 2026) signaling programmatic content.

**What was implemented:**
- Established content standard: minimum 1,500 words, 3+ statistics per post, named author, question-based headings, direct-answer opening paragraphs
- Rewrote top 5 blog posts to meet new standard
- Added source citations to all statistics

---

### 6. About Page Too Thin — 350 Words (HIGH)
**Problem:** For a company with 20,000+ users, the About page named only the CEO with no team bios, founding story details, or company timeline.

**What was implemented:**
- Expanded About page to 900+ words
- Added bios for CEO + 2 key team members with photos and LinkedIn links
- Added company founding story with timeline (2021: founded, 2022: first 100 customers, etc.)
- Added awards section with logos

---

### 7. No Reddit Presence (CRITICAL for Perplexity)
**Problem:** Zero Reddit mentions for "fello.ai". Perplexity sources 46.7% of citations from Reddit.

**What was implemented / in progress:**
- Began authentic participation in r/realestate, r/realtor, r/RealEstateTechnology
- Encouraged satisfied customers to share experiences
- Note: Reddit community building takes 3-6 months to show citation impact

---

### 8. Missing Security Headers (MEDIUM)
**Problem:** No `X-Content-Type-Options`, no `X-Frame-Options`, minimal CSP.

**What was implemented:**
- Added `X-Content-Type-Options: nosniff` header
- Added `X-Frame-Options: SAMEORIGIN` header
- Added basic CSP policy

---

### 9. Blog URL 404 (MEDIUM)
**Problem:** `/blog` returned 404 — actual URL is `/blogs`. Broken internal links.

**What was implemented:**
- Added 301 redirect from `/blog` to `/blogs`
- Audited and fixed all internal links pointing to `/blog`

---

## What Was NOT Yet Implemented

These items from the audit are in-progress or pending:

| Item | Status | Why |
|---|---|---|
| Wikipedia article | Pending — drafting | Requires third-party sources to be linked first |
| Google Knowledge Panel claim | In progress | Waiting for Wikidata entity to propagate |
| Comparison content (Fello vs Ylopo) | Not started | Requires content team capacity |
| IndexNow (Bing) | Not started | Developer task, low priority |
| Image lazy loading | Not started | HubSpot CMS limitation |
| Script consolidation (39 → 15) | In progress | Marketing team audit underway |
| YouTube content series | Not started | Q3 2026 roadmap |
| Crunchbase profile | Done | Added May 2026 |
| Bing Webmaster Tools | Not started | Need access credentials |

---

## Lessons Learned

**What had the highest immediate impact:**
1. FAQPage schema on pricing page — Google AIO started surfacing Fello for pricing queries within 2 weeks
2. llms.txt — Perplexity citations improved measurably within 30 days
3. SoftwareApplication schema — Fello began appearing in "best real estate software" AI answers

**What takes time:**
1. Reddit presence — community trust builds slowly; authentic participation only
2. Wikipedia — requires demonstrating notability through third-party sources first
3. Brand authority signals — Google Knowledge Panel took 6-8 weeks to propagate after Wikidata creation

**What to watch for:**
- Check Google Search Console for FAQ rich results appearing in Performance report
- Monitor Perplexity for Fello citations by searching "best real estate database tool"
- Track G2 review velocity — more reviews strengthens AggregateRating schema
