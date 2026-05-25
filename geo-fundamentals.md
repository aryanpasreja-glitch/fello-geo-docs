# GEO Fundamentals

## How AI Answer Engines Work (vs. Google)

**Google SEO:** Crawler indexes pages → PageRank algorithm → ranked blue links → user clicks.

**GEO:** AI crawler indexes pages → LLM synthesizes an answer → AI cites sources → user never clicks.

The implication: to be cited, your content must be **extractable** (LLM can pull a direct answer) and **trustworthy** (LLM has external signals it can verify). Rankings don't matter — citations do.

---

## The Five AI Platforms and What Each Needs

### 1. Google AI Overviews (AIO)
- Triggered by question-format queries ("how does X work", "what is the best Y")
- Strongly weights: FAQPage schema, question-based headings (H2/H3 as questions), structured answers directly below headings
- Google AIO pulls from top-10 ranked pages — traditional SEO still required as a baseline
- **Key signal:** FAQ schema + direct-answer paragraph at top of each section

### 2. Perplexity AI
- Cites the most community-sourced content of all platforms
- Reddit is its #1 cited source (46.7% of Perplexity citations come from Reddit)
- Weights: Reddit threads, Quora answers, industry forums, user-generated content
- Also weights: statistics, citations within content, named authors
- **Key signal:** Reddit presence + stats-dense content

### 3. ChatGPT Web Search
- Heavily dependent on Wikipedia/Wikidata for entity resolution
- If your company has no Wikipedia article or Wikidata entity, ChatGPT may confuse you with another entity of the same name (entity disambiguation)
- Weights: Wikipedia, established media mentions, clear definitional statements ("X is a...")
- **Key signal:** Wikidata entity + Wikipedia article + definitional content patterns

### 4. Google Gemini
- Preferentially surfaces YouTube content
- Weights: Google Knowledge Panel, Google Business Profile, YouTube videos, structured data
- **Key signal:** YouTube content strategy + Knowledge Panel claim

### 5. Bing Copilot
- Weights: LinkedIn company page, Bing Webmaster Tools, IndexNow protocol
- IndexNow = real-time content indexing signal to Bing
- LinkedIn data is pulled heavily for company/person facts
- **Key signal:** LinkedIn activity + Bing Webmaster Tools registration

---

## AI Citability: What Makes Content Extractable

AI models prefer content that answers questions directly. The patterns that trigger citations:

**Pattern 1: Direct definition**
```
"[Product] is a [category] that [does X] for [audience]."
```
Bad: "We help real estate agents succeed."
Good: "Fello is an AI-powered consumer engagement platform that converts real estate databases into automated lead pipelines using predictive analytics."

**Pattern 2: Statistic + source**
```
"[X]% of [group] [outcome], according to [source]."
```
LLMs love citing specific numbers. Vague superlatives ("industry-leading", "best-in-class") are ignored.

**Pattern 3: Question heading + answer paragraph**
```
## How does [product] score leads?

Fello scores leads using a machine learning model trained on [X] data points...
```
Google AIO specifically extracts H2/H3 questions + the paragraph immediately following.

**Pattern 4: Structured lists**
Named feature lists, numbered steps, comparison tables — all increase extraction probability.

**What reduces citability:**
- CTA-heavy language ("Book a demo today", "Get started free")
- Vague benefit statements without specifics
- No statistics or quantified claims
- Content under 800 words on informational pages
- Marketing copy tone (promotional) vs. informational tone (encyclopedic)

---

## Brand Authority: The Entity Graph

AI models build an "entity graph" — a web of facts about companies, people, and products from trusted sources. The more places your entity appears consistently (same name, same description, same facts), the more confidently an AI will cite you.

**Tier 1 sources (highest weight):**
- Wikipedia
- Wikidata
- Crunchbase
- LinkedIn (company page)

**Tier 2 sources:**
- G2, Capterra, Trustpilot (review aggregators)
- Industry press (TechCrunch, Inman, HousingWire for real estate)
- Inc. 5000, Forbes, Business Insider mentions

**Tier 3 sources:**
- Reddit threads
- Quora answers
- Podcast mentions
- YouTube videos

**Entity consistency rule:** Your company name, description, founding date, and website must be identical across all sources. Inconsistency breaks entity resolution.

---

## Technical GEO Requirements

**AI crawler access (robots.txt):**
All AI crawlers must be allowed. Never block: GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, Bingbot. Blocking any of these removes you from that platform's citation pool.

**Server-side rendering (SSR):**
Content must be in the HTML response, not injected by JavaScript. AI crawlers often don't execute JS. Use SSR frameworks (Next.js, Nuxt, HubSpot CMS) to ensure content is crawlable.

**Page speed:**
Slow pages = fewer crawl budget allocations = less indexed content. Target LCP < 2.5s, INP < 200ms.

**Canonical tags:**
Every page needs `<link rel="canonical" href="...">` to prevent duplicate content signals.

---

## Scoring Methodology

GEO scores are computed using a weighted average across 6 categories:

```
Score = (Citability × 0.25) + (Authority × 0.20) + (E-E-A-T × 0.20) + 
        (Technical × 0.15) + (Schema × 0.10) + (Platform × 0.10)
```

Score ranges:
- 90-100: Excellent — consistently cited by all major AI platforms
- 75-89: Good — cited on most queries relevant to your category
- 60-74: Fair — cited selectively, missing key authority signals
- 40-59: Poor — rarely cited, significant structural gaps
- 0-39: Critical — essentially invisible to AI search

---

## GEO vs. SEO: Key Differences

| Dimension | Traditional SEO | GEO |
|---|---|---|
| Goal | Rank in blue links | Get cited in AI answers |
| Content format | Keyword-optimized paragraphs | Direct-answer, encyclopedic |
| Author signal | Ignored | Critical (named humans with credentials) |
| Structured data | Nice to have | Essential |
| Community presence | Minor factor | Major factor (Reddit = citations) |
| Wikipedia | Irrelevant | Critical for entity resolution |
| Success metric | Organic traffic | AI citation rate |

GEO does not replace SEO — Google AIO still pulls from ranked pages. But GEO adds the layer that determines whether a well-ranked page gets cited.
