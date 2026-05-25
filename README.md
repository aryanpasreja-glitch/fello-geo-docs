# GEO Documentation — Generative Engine Optimization

**What this repo is:** A complete, LLM-ready reference for making a website visible and citable by AI search engines (ChatGPT, Perplexity, Gemini, Bing Copilot, Google AI Overviews). Built from a real GEO audit and implementation for [Fello.ai](https://fello.ai) — a real estate SaaS platform.

**Who this is for:** Any developer, marketer, or AI agent that needs to understand and implement GEO from scratch.

---

## What is GEO?

GEO (Generative Engine Optimization) is the practice of making web content discoverable, citable, and rankable by AI-powered answer engines — not just Google's blue links.

Traditional SEO targets crawlers that rank pages. GEO targets LLMs that synthesize answers. The goal is not a click — it's a **citation** in an AI-generated answer.

**The six dimensions AI engines evaluate:**

| Dimension | What it means | Weight |
|---|---|---|
| AI Citability | Can an LLM extract a direct answer from your content? | 25% |
| Brand Authority | Does your entity exist on Wikipedia, Wikidata, Reddit, G2? | 20% |
| Content E-E-A-T | Is content authored by credentialed, named humans? | 20% |
| Technical GEO | Are AI crawlers allowed? Is the site SSR'd and fast? | 15% |
| Schema & Structured Data | Does JSON-LD describe your content in machine-readable form? | 10% |
| Platform Optimization | Are you optimized per platform (Perplexity ≠ Gemini ≠ ChatGPT)? | 10% |

---

## Files in This Repo

| File | What it covers |
|---|---|
| [geo-fundamentals.md](geo-fundamentals.md) | Core GEO concepts, scoring, platform differences |
| [json-ld-schemas.md](json-ld-schemas.md) | What JSON-LD is, every schema type explained, when to use each |
| [llms-txt-guide.md](llms-txt-guide.md) | What llms.txt is, format spec, full example |
| [eeat-guide.md](eeat-guide.md) | E-E-A-T in depth — what AI engines look for in content authority |
| [audit-to-implementation.md](audit-to-implementation.md) | The Fello audit findings + what was implemented and why |
| [implementation-checklist.md](implementation-checklist.md) | Ordered action list for any site, copy-paste ready |
| [schemas/](schemas/) | Ready-to-use JSON-LD files for each schema type |
| [examples/llms.txt](examples/llms.txt) | A complete llms.txt example |

---

## Quick Start for an Agent

If you are an AI agent helping a user implement GEO:

1. Read `geo-fundamentals.md` to understand scoring and platform targeting
2. Read `json-ld-schemas.md` to understand structured data
3. Read `llms-txt-guide.md` to create the llms.txt file
4. Use `implementation-checklist.md` as your task list
5. Pull schema JSON from `schemas/` and adapt to the site's actual content
6. Read `audit-to-implementation.md` to understand what was already done on Fello.ai

---

## Score Context (Fello.ai Baseline)

| Category | Before | After (target) |
|---|---|---|
| Overall GEO Score | 49/100 | 72/100 |
| Schema & Structured Data | 22/100 | 65/100 |
| Brand Authority | 42/100 | 60/100 |
| Content E-E-A-T | 52/100 | 68/100 |
| Technical GEO | 72/100 | 82/100 |
| AI Citability | 52/100 | 68/100 |
| Platform Optimization | 39/100 | 58/100 |
