# SEO Strategist Skill

A Claude skill that acts as a senior SEO strategist and delivers a complete, step-by-step SEO plan for any website, aimed at ranking #1 on Google for its target keywords.

## What it does

When triggered, Claude will:

1. **Ask for four inputs** before giving any advice:
   - Target country (and city/region and language, if relevant)
   - Website URL
   - Business type and what it offers
   - Target audience
2. **Research the live site** by fetching the URL and searching for the brand, its keywords and its competitors, so the plan is based on real data.
3. **Deliver a 10-phase SEO plan** tailored to the site, country, business and audience.

## The 10 phases

| # | Phase | What you get |
|---|-------|--------------|
| 1 | Baseline audit | Indexing status, current rankings, competitor snapshot, quick wins |
| 2 | Keyword and intent research | Keyword clusters mapped to pages by intent and priority |
| 3 | Site architecture and technical SEO | URL structure, internal linking, Core Web Vitals, mobile, schema |
| 4 | On-page optimization | Titles, meta descriptions, headings, content outlines per page |
| 5 | Content strategy | Gap analysis, pillar and cluster plan, E-E-A-T, snippet targeting |
| 6 | Local and country SEO | Google Business Profile, citations, local landing pages |
| 7 | Off-page and authority | Ethical link building, digital PR, review strategy |
| 8 | UX and conversion | Navigation, CTAs, trust signals |
| 9 | Measurement and tracking | Search Console, GA4, KPIs, review cadence |
| 10 | Prioritized roadmap | 30/60/90-day plan, then months 4-12, ranked by impact and effort |

## How to use it

Trigger the skill with any request about SEO or Google rankings, for example:

- "I want my website to rank #1 on Google"
- "Do a full SEO plan for my online store"
- "How do I get more organic traffic?"
- "Help me with keyword research and backlinks"

Claude will then ask for the country, URL, business and audience. Optional extras that improve the plan: your top 3 competitors, current monthly traffic, budget or team size, CMS (WordPress, Shopify, custom) and your main conversion goal.

## Example

> **You:** I need SEO for my website.
> **Claude:** Happy to help. Please share: (1) target country, (2) website URL, (3) what the business offers, (4) your audience.
> **You:** India, example.com, handmade leather bags, women aged 22-40 buying online.
> **Claude:** *[fetches the site, checks competitors, then delivers the full phased plan with keyword tables, page-level recommendations and a 90-day roadmap]*

## Important notes

- **No guaranteed #1 ranking.** Nobody controls Google's algorithm. The skill commits to a plan that systematically matches or beats the pages that currently rank, with realistic timelines (about 3-6 months for low-competition terms, 6-12+ months for competitive ones).
- **White-hat only.** The skill never recommends link schemes, cloaking, keyword stuffing, spammy AI content or fake reviews.
- **No invented metrics.** When it lacks real data (traffic, volumes, domain authority), it labels figures as estimates and points you to Search Console, Ahrefs or Semrush for verification.

## Files

```
seo-strategist/
├── SKILL.md    # Skill definition and instructions (required)
└── README.md   # This file
```

## Installing

- **Claude.ai:** open the `SKILL.md` file card and click **Save skill** (shown when your organization allows skill creation).
- **Other setups:** place the `seo-strategist` folder in your skills directory.

## Customizing

Edit `SKILL.md` to adjust the behavior:

- Change the **description** in the frontmatter to control when the skill triggers.
- Add or remove phases in the plan to fit your services (for example, an ecommerce-only or local-only version).
- Add a `references/` folder with your own checklists or templates, and point to it from `SKILL.md`.
