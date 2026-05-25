# JSON-LD Schemas — Complete Guide

## What is JSON-LD?

JSON-LD (JavaScript Object Notation for Linked Data) is a way to embed structured, machine-readable data into web pages. It tells AI crawlers, Google, and other bots exactly what a page is about — not by analyzing prose, but by reading explicit key-value facts.

**How it's added to a page:** Inside a `<script>` tag in the HTML `<head>`:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Fello"
}
</script>
```

**Why it matters for GEO:** AI models use schema as a trust anchor. When prose says "we have great reviews" but AggregateRating schema says "4.9 stars, 107 reviews," the AI cites the schema. Schema is unambiguous; prose is not.

**The vocabulary:** All schema types come from [schema.org](https://schema.org) — a collaborative vocabulary maintained by Google, Microsoft, Yahoo, and Yandex.

---

## Schema Types: What Each Does and When to Use It

### 1. Organization
**Use on:** Homepage (every site needs this)  
**What it does:** Defines your company as an entity with verifiable facts. This is the foundation for entity resolution across AI platforms.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://fello.ai/#org",
  "name": "Fello",
  "legalName": "Fello, Inc.",
  "url": "https://fello.ai",
  "logo": "https://fello.ai/logo.png",
  "foundingDate": "2021",
  "description": "AI-powered consumer engagement platform for real estate and mortgage professionals.",
  "founder": {
    "@type": "Person",
    "name": "Ryan Young",
    "jobTitle": "CEO",
    "url": "https://fello.ai/about-us"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "customer support",
    "email": "support@fello.ai"
  },
  "sameAs": [
    "https://www.linkedin.com/company/felloai",
    "https://twitter.com/fello_ai",
    "https://www.g2.com/products/fello",
    "https://www.crunchbase.com/organization/fello"
  ],
  "areaServed": "US",
  "knowsAbout": ["Real Estate CRM", "Lead Generation", "Predictive Analytics", "Mortgage Technology"]
}
```

**Critical fields:** `sameAs` (links your entity to all known profiles — this is how AI resolves your entity), `foundingDate`, `founder`, `knowsAbout`.

---

### 2. SoftwareApplication
**Use on:** Homepage, product pages  
**What it does:** Tells AI that you are a software product — not a service, not a blog. Enables AI to respond to "best [category] software" queries with your product.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "@id": "https://fello.ai/#software",
  "name": "Fello",
  "url": "https://fello.ai",
  "description": "AI-powered consumer engagement platform that transforms real estate and mortgage databases into sales engines using predictive analytics, automated marketing, and revenue intelligence.",
  "applicationCategory": "BusinessApplication",
  "applicationSubCategory": "Real Estate CRM",
  "operatingSystem": "Web",
  "offers": {
    "@type": "AggregateOffer",
    "lowPrice": "165",
    "highPrice": "799",
    "priceCurrency": "USD",
    "offerCount": "4"
  },
  "featureList": [
    "AI-Powered Lead Scoring",
    "Home Equity Insights",
    "Predictive Analytics",
    "Automated Multi-Channel Marketing",
    "CRM Integration",
    "Revenue Intelligence Dashboard"
  ],
  "author": {
    "@type": "Organization",
    "@id": "https://fello.ai/#org"
  }
}
```

**Key insight:** `applicationCategory` and `applicationSubCategory` are what AI uses to slot you into comparison queries. Be specific.

---

### 3. FAQPage
**Use on:** Pricing page, feature pages, any page with Q&A content  
**What it does:** Directly enables Google AI Overviews rich results. FAQ schema is the highest-ROI schema for AIO citations — AIO literally extracts question+answer pairs from FAQPage schema.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is Fello?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fello is an AI-powered consumer engagement platform that helps real estate agents and mortgage professionals convert their existing database into a continuous source of listings, referrals, and loans using predictive analytics and automated marketing."
      }
    },
    {
      "@type": "Question",
      "name": "How much does Fello cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fello plans start at $165/month for up to 500 contacts and go up to $799/month for up to 5,000 contacts. All plans include AI lead scoring, automated marketing, and CRM integrations."
      }
    },
    {
      "@type": "Question",
      "name": "What CRMs does Fello integrate with?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fello integrates with Follow Up Boss, Salesforce, HubSpot, and other major real estate CRMs."
      }
    }
  ]
}
```

**Rule:** The `text` in `acceptedAnswer` must be a complete, standalone answer — no references to "see above" or "click here." AI extracts these verbatim.

---

### 4. BreadcrumbList
**Use on:** Every page except homepage  
**What it does:** Establishes navigation hierarchy. Used by AI to understand site structure and page relationships. Also enables breadcrumb display in search results.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://fello.ai/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Pricing",
      "item": "https://fello.ai/pricing"
    }
  ]
}
```

---

### 5. AggregateRating
**Use on:** Homepage, product pages — anywhere you reference reviews  
**What it does:** Gives AI engines a machine-readable review summary. Critical for queries like "is [product] good?" Without this, AI cannot cite your G2/Capterra ratings.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Fello",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "5.0",
    "reviewCount": "107",
    "bestRating": "5",
    "worstRating": "1",
    "ratingCount": "107"
  }
}
```

**Note:** AggregateRating is always nested inside the thing being rated (SoftwareApplication, Product, etc.) — not standalone.

---

### 6. Product + Offer
**Use on:** Pricing page  
**What it does:** Defines each pricing tier as a machine-readable product with a price. Enables "how much does X cost?" to be answered with structured data.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Fello Starter Plan",
  "description": "AI lead scoring and automated marketing for up to 500 contacts.",
  "brand": {
    "@type": "Organization",
    "@id": "https://fello.ai/#org"
  },
  "offers": {
    "@type": "Offer",
    "price": "165",
    "priceCurrency": "USD",
    "priceValidUntil": "2027-01-01",
    "availability": "https://schema.org/InStock",
    "url": "https://fello.ai/pricing"
  }
}
```

---

### 7. Person
**Use on:** About page, author profile pages, blog posts  
**What it does:** Establishes individual experts as named entities. Critical for E-E-A-T — AI models weight content higher when a named, credentialed Person entity is attached.

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://fello.ai/about-us#ryan-young",
  "name": "Ryan Young",
  "jobTitle": "CEO & Co-Founder",
  "worksFor": {
    "@type": "Organization",
    "@id": "https://fello.ai/#org"
  },
  "url": "https://fello.ai/about-us",
  "sameAs": [
    "https://www.linkedin.com/in/ryanyoung",
    "https://twitter.com/ryanyoung"
  ],
  "knowsAbout": ["Real Estate Technology", "Lead Generation", "Predictive Analytics"]
}
```

---

### 8. BlogPosting / Article
**Use on:** Every blog post and article  
**What it does:** Tells AI what the article is, who wrote it, and when. The `author` field pointing to a real Person entity is what makes AI attribute expertise.

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "Why Your Real Estate Database Isn't Driving Repeat Business",
  "description": "Most agents sit on 500+ contacts and generate fewer than 5 referrals per year. Here's why, and how AI changes that.",
  "author": {
    "@type": "Person",
    "@id": "https://fello.ai/about-us#ryan-young",
    "name": "Ryan Young"
  },
  "publisher": {
    "@type": "Organization",
    "@id": "https://fello.ai/#org"
  },
  "datePublished": "2026-02-23",
  "dateModified": "2026-04-01",
  "url": "https://fello.ai/blogs/why-your-real-estate-database-isnt-driving-repeat-business",
  "image": "https://fello.ai/blog-image.jpg",
  "articleBody": "First 200 characters of the article..."
}
```

**The "Admin" problem:** If `author.name` is "Admin" or "Fello", AI treats the content as unattributed and reduces citation weight. Always use a real human name.

---

### 9. WebSite + SearchAction
**Use on:** Homepage only  
**What it does:** Registers your site as a named entity and enables Sitelinks Search Box in Google results.

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "@id": "https://fello.ai/#website",
  "name": "Fello",
  "url": "https://fello.ai",
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://fello.ai/search?q={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  }
}
```

---

### 10. VideoObject
**Use on:** Any page with an embedded video  
**What it does:** Tells AI the video's content, enabling video citations in Gemini (which heavily weights YouTube).

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How Fello Works — 2 Minute Overview",
  "description": "See how Fello transforms your real estate database into a 24/7 lead engine using AI predictive scoring and automated outreach.",
  "thumbnailUrl": "https://fello.ai/video-thumb.jpg",
  "uploadDate": "2025-01-15",
  "duration": "PT2M30S",
  "contentUrl": "https://www.youtube.com/watch?v=XXXXX",
  "embedUrl": "https://www.youtube.com/embed/XXXXX"
}
```

---

## Implementation Rules

**1. Use `@id` anchors for entity linking**  
When Organization appears in both your homepage schema and your BlogPosting author schema, use the same `@id` (`https://fello.ai/#org`) so AI engines understand they are the same entity.

**2. Never use generic values**  
`"author": {"name": "Admin"}` — useless. `"author": {"@id": "...", "name": "Ryan Young"}` — valuable.

**3. Test every schema before deploying**  
Use [Google's Rich Results Test](https://search.google.com/test/rich-results) and [Schema.org Validator](https://validator.schema.org/). Invalid schema is ignored silently.

**4. Stack schemas on one page**  
A homepage should have: WebSite + Organization + SoftwareApplication + VideoObject (if video exists) + AggregateRating (if reviews exist). Multiple `<script type="application/ld+json">` blocks are valid.

**5. Keep `description` fields factual and complete**  
AI uses `description` for entity summaries. Write it as a Wikipedia-style sentence, not a marketing tagline.

---

## Schema Priority Matrix for a SaaS Site

| Schema | Priority | Pages |
|---|---|---|
| Organization | Critical | Homepage |
| SoftwareApplication | Critical | Homepage, product pages |
| FAQPage | Critical | Pricing, feature pages |
| BreadcrumbList | High | All non-homepage pages |
| BlogPosting/Article | High | All blog posts |
| Person | High | About, author profiles |
| AggregateRating | High | Homepage (if 10+ reviews) |
| Product + Offer | Medium | Pricing page |
| VideoObject | Medium | Pages with video |
| HowTo | Medium | Tutorial/guide pages |
| WebSite | Low (one-time) | Homepage |
