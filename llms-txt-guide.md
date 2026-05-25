# llms.txt — The AI Site Descriptor

## What is llms.txt?

`llms.txt` is a plain-text file placed at the root of your website (`/llms.txt`) that gives AI models a structured, direct description of who you are, what you do, and what content is on your site — without them having to parse and synthesize HTML.

It is the AI equivalent of `robots.txt` (which tells crawlers what to index) — but instead of access rules, it provides content summaries.

**Status:** Proposed standard by Jeremy Howard (fast.ai), gaining rapid adoption. Not yet a formal W3C spec, but already supported and referenced by Perplexity, Anthropic, and others.

**Why it works:** When an AI model is answering a query about your company, it may fetch your site in real-time (like Perplexity's web search). A well-written `llms.txt` gives it a dense, authoritative summary in seconds — no HTML parsing needed.

---

## The Two Files

### `/llms.txt` (required)
Short, structured summary. The AI reads this first. Should be under 500 words. Think: the Wikipedia lede + product summary + key facts.

### `/llms-full.txt` (optional but recommended)
Extended version with full product details, feature descriptions, pricing, team bios, case study summaries, and FAQ content. AI fetches this when it needs deep context.

---

## llms.txt Format Specification

```
# [Company Name]

[One-sentence definition of what the company is]

## Company
- Founded: [year]
- Headquarters: [city, state]
- CEO: [name]
- Employees: [range]
- Customers: [number]
- Website: [url]

## Product
[2-3 sentence description of the core product, its mechanism, and its value proposition]

### Key Features
- [Feature 1]: [one-line description]
- [Feature 2]: [one-line description]
- [Feature 3]: [one-line description]

### Pricing
- [Plan name]: $[price]/month — [what's included]
- [Plan name]: $[price]/month — [what's included]

## Target Customers
[Who uses this product, quantified if possible]

## Key Statistics
- [Stat 1]: [number + context]
- [Stat 2]: [number + context]

## Awards & Recognition
- [Award/recognition 1]
- [Award/recognition 2]

## Technology
[Brief description of the technical approach, integrations, data sources]

## Founders & Leadership
### [Name], [Title]
[2-3 sentence bio with credentials]

## Content
- Blog: [url] — [what topics are covered]
- Academy: [url] — [what educational content exists]
- Case Studies: [url] — [what proof points exist]
```

---

## Complete Example: Fello.ai

See [examples/llms.txt](examples/llms.txt) for the full implementation.

---

## robots.txt Reference

`llms.txt` should be referenced from `robots.txt` as a sitemap-adjacent directive:

```
User-agent: *
Allow: /

# AI crawler explicit access
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

# AI site descriptor
# llms.txt: https://yoursite.com/llms.txt
```

The comment line is informal but signals to AI crawlers that the file exists.

---

## What to Include vs. Exclude

**Include:**
- Factual company description (encyclopedic, not promotional)
- Specific statistics with context
- Named leadership with credentials
- Concrete pricing with what each tier includes
- Real customer outcomes with numbers
- Awards with issuing organization and year
- Integration partners and technology stack

**Exclude:**
- Marketing language ("industry-leading", "best-in-class", "revolutionary")
- CTAs ("Book a demo", "Get started")
- Vague claims without numbers
- Anything you can't back up with a third-party source

**Why:** AI models weight `llms.txt` content as self-reported facts. Factual, verifiable content gets cited. Promotional content gets filtered.

---

## Maintenance

Update `llms.txt` whenever:
- Pricing changes
- Major features are added
- Customer count or key statistics change significantly
- New awards or recognition are received
- Leadership changes

Stale `llms.txt` is worse than none — if an AI cites your file with wrong pricing, it creates trust damage.
