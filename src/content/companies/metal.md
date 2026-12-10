---
title: "Metal"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "metal"
generator: "job-garden: managed"
---

# Metal

## At a glance

- **Website:** [https://metal.so/](https://metal.so/)
- **Careers:** [https://jobs.ashbyhq.com/metal.so](https://jobs.ashbyhq.com/metal.so)

## Overview

- **What it does:** Metal builds an AI-driven operating system for founders raising venture rounds. It finds and ranks likely investors, maps warm-introduction paths, runs an investor CRM, and prepares briefs before and after investor meetings.
- **The problem:** Founders spend months pitching investors who were never likely to invest. Metal uses data on past rounds, investor patterns and relationships to point them at the investors most likely to back their company and round.
- **Customers:** Startup founders raising pre-seed to Series A and beyond, often through accelerators. The site names Techstars, Y Combinator founders (100+), ERA, Alchemist, a16z speedrun and Goodwater Capital portfolio companies.
- **Industry:** Fintech / AI for venture fundraising
- **Location:** Lahore, Pakistan (YC profile). The a16z speedrun page lists Los Angeles, California. Remote policy not stated; the two open roles are in Lahore (one on-site, one hybrid).
- **Size:** 21 (YC profile); the a16z speedrun page says 22.
- **Funding:** Seed round of $4.5 million announced 2 September 2026, led by a16z speedrun and Y Combinator, with Pioneer Fund, Rebel Fund, Gaingels, Indus Valley Capital, Team Ignite Ventures and Phaze Ventures (ProPakistani). Rebel Fund had made a strategic investment in June 2026.
- **Hiring:** Ashby job board lists Account Executive (Growth, Lahore, hybrid, full-time) and Data Analyst (Data Ops, Lahore, on-site, full-time). No engineering roles were listed at the time of checking; the YC jobs page shows 0 roles.
- **Products:**
  - Metal Agent: identifies, qualifies and ranks investors from the investor memory layer and drafts intro requests
  - Discovery and Deep Search: AI search over proprietary data for investors that fit a company and round, sector specialists and similar companies' investors
  - Access / Relationship Intelligence: relationship graphs and the user's connections data used to build warm-intro paths
  - Pipeline and Investor CRM: pipeline analysis, recommendations and an embedded CRM
  - Meeting Intelligence: pre-meeting briefs and post-meeting analysis
  - Autopilot: a capital back office with a human in the loop (launched July 2026)
  - Investor Relations platform, data rooms and investor updates (launched August 2026)

## Important links

- **Website:** [https://metal.so/](https://metal.so/)
- **Documentation:** [https://docs.metal.so/introduction](https://docs.metal.so/introduction)
- **Blog:** [https://www.metal.so/resources/blog](https://www.metal.so/resources/blog)
- **Careers:** [https://jobs.ashbyhq.com/metal.so](https://jobs.ashbyhq.com/metal.so)
- **YC profile:** [https://www.ycombinator.com/companies/metal-2](https://www.ycombinator.com/companies/metal-2)
- **Accelerator profile:** [https://speedrun.a16z.com/companies/metal/usman-gul](https://speedrun.a16z.com/companies/metal/usman-gul)
- **LinkedIn:** [https://www.linkedin.com/company/raisewithmetal/](https://www.linkedin.com/company/raisewithmetal/)

## People

- [Usman Gul](people/usman-gul) — Founder & CEO: Founded and led Airlift Technologies, a Lahore mass-transit and later quick-commerce startup that raised about $120M across six venture rounds (2019-22), including an $85M Series B in August 2021, and shut down in July 2022. Before Airlift he was on the early teams at DoorDash and Marqeta. He writes Metal's data-driven fundraising posts (empirical overviews of pre-seed and Series A, sector specialists).

## Engineering and product

### What the company documents

- The product is built on an 'investor memory layer' that draws on data partnerships, public content and user-generated data, and is described as continuously improving from public and off-market sources. ([source](https://www.metal.so/fundraising/investor-memory-layer))
- Relevance Ranks match a company's own memory against thousands of investors to surface the 'most likely' ones; the Metal Agent and Meeting Intelligence use the same memory. ([source](https://www.metal.so/fundraising/investor-memory-layer))
- Warm-intro paths are built from relationship graphs plus the user's connections data; Content Signals surface investors talking about a sector from '1m+ data points' across podcasts, blogs, interviews and social media. ([source](https://metal.so/))
- Discovery filters include sector 'familiarity' (minimum number of investments in a sector) and 'specialisation' (minimum share of a portfolio in a sector). ([source](https://metal.so/blog/identifying-sector-specialists))
- Investor matching draws on historical funding patterns, benchmarks and relationship data from more than 500,000 venture rounds (podcast episode description). ([source](https://www.castfox.net/podcast/tech-finance-with-sasha-orloff-b2b-fintech-ai-finance-tech-6590234/episode/e63-reverse-engineering-venture-capital-with-metals-usman-gul-240832))

### Concepts behind the product

- **Entity resolution:** Merging duplicate records of the same investor or firm is the base of any reliable investor memory.
- **Knowledge graphs and multi-hop path queries:** Warm-intro paths are shortest or strongest paths between a founder and an investor.
- **Learning to rank:** Relevance Ranks order thousands of investors by likelihood to invest in a given round.
- **Retrieval-augmented generation over a domain corpus:** The agent answers questions and drafts outreach grounded in investor memory rather than model recall.
- **Information extraction from unstructured text:** Content Signals turn podcasts, blogs and posts into sector-interest signals per investor.

### Hard problems worth understanding

- Keeping investor data fresh and correct when people move firms and funds change focus.
- Ranking with sparse and biased labels: most outreach never gets a clear yes or no.
- Combining off-market, public and user-provided data while keeping each customer's connection data private.
- Grounding agent output (intro drafts, briefs) so it never invents an investor's portfolio or stated thesis.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely needs entity resolution across many sources, because the same investor, fund and portfolio company appear under different names in round data, podcasts and social posts.
- Likely stores relationships in a graph or graph-like model, since warm-intro paths are multi-hop queries over people, firms and companies.
- Likely combines structured filters (stage, sector share, round size) with embedding or LLM-based ranking for Deep Search and Content Signals.
- Likely runs scheduled ingestion and extraction pipelines (transcripts, articles) that need freshness tracking, since investors change firms and theses.

## Learning resources

- [Democratizing Venture Capital with Usman Gul of Metal (Give First podcast)](https://www.techstars.com/blog/podcasts/democratizing-venture-capital-with-usman-gul-of-metal) (interview): The founder explains why Metal exists and how it changes fundraising.
- [E63: Reverse Engineering Venture Capital with Metal's Usman Gul](https://www.castfox.net/podcast/tech-finance-with-sasha-orloff-b2b-fintech-ai-finance-tech-6590234/episode/e63-reverse-engineering-venture-capital-with-metals-usman-gul-240832) (interview): Covers the data side: 500,000+ rounds, benchmarks and relationship intelligence.
- [Investor Memory Layer](https://www.metal.so/fundraising/investor-memory-layer) (docs): Metal's own description of the data layer behind ranking, the agent and meeting briefs.
- [Metal product documentation](https://docs.metal.so/introduction) (docs): Feature map: discovery, relationship intelligence, CRM, meeting intelligence, data rooms.
- [Identifying Sector Specialists](https://metal.so/blog/identifying-sector-specialists) (article): Shows the concrete portfolio-concentration metrics the product filters on.
- [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) (paper): A well-known method for combining an LLM-built entity graph with retrieval, close to the 'memory layer plus relationship graph' idea.

## Practical projects

### Beginner: Sector specialisation calculator

- **Build:** Take a public dataset of startup rounds and compute, per investor, the count and share of deals in each sector. Add filters like Metal's familiarity and specialisation thresholds.
- **You would learn:** Data cleaning, aggregation and how simple portfolio metrics can rank investors.
- **Why it relates:** Mirrors the sector-specialist filters described on Metal's blog.

### Intermediate: Investor entity resolution and graph

- **Build:** Merge investor and firm names from two or three public sources into one entity table, then load people, firms and companies into a graph and query two-hop intro paths.
- **You would learn:** Fuzzy matching, blocking, graph modelling and path queries.
- **Why it relates:** The base problem behind an investor memory layer and warm-intro paths.

### Advanced: Grounded investor brief agent

- **Build:** Build an agent that, given a company description, retrieves matching investors from your graph and writes a short brief citing each fact's source, refusing to answer when evidence is missing.
- **You would learn:** Retrieval, ranking, tool use and evaluation of grounded generation.
- **Why it relates:** Close to the Metal Agent and pre-meeting briefs.

## Questions worth discussing

- How does the investor memory layer resolve the same investor across round data, podcasts and social posts, and how do you measure its accuracy?
- What signal do you use as ground truth for Relevance Ranks when most outreach never gets a clear answer?
- How are relationship-graph paths scored: by connection strength, recency, or past intro outcomes?
- How do you keep one customer's connections data separate from the shared investor memory while still learning from usage?
- In Autopilot's human-in-the-loop model, which steps are automated end to end and which always need a person to approve?

## Not verified

- No co-founders or engineering leaders are named on metal.so, YC or speedrun; only Usman Gul could be confirmed. The ProPakistani headline says 'Airlift co-founders' but names only him.
- Location conflicts: YC lists Lahore, a16z speedrun lists Los Angeles.
- Team size differs slightly: 21 on YC, 22 on speedrun.
- No engineering blog, tech stack or architecture details are published.
- No public GitHub organisation found.
- Total funding raised beyond the $4.5M seed not found.
- The Tech Finance episode page on Pocket Casts could not be fetched (403); a third-party listing was used.

## Sources

- [https://metal.so/](https://metal.so/)
- [https://www.metal.so/about-us](https://www.metal.so/about-us)
- [https://www.metal.so/fundraising/investor-memory-layer](https://www.metal.so/fundraising/investor-memory-layer)
- [https://www.metal.so/resources/blog](https://www.metal.so/resources/blog)
- [https://metal.so/blog/identifying-sector-specialists](https://metal.so/blog/identifying-sector-specialists)
- [https://docs.metal.so/introduction](https://docs.metal.so/introduction)
- [https://api.ashbyhq.com/posting-api/job-board/metal.so](https://api.ashbyhq.com/posting-api/job-board/metal.so)
- [https://www.ycombinator.com/companies/metal-2](https://www.ycombinator.com/companies/metal-2)
- [https://www.ycombinator.com/founders/1251288-usman-gul](https://www.ycombinator.com/founders/1251288-usman-gul)
- [https://speedrun.a16z.com/companies/metal/usman-gul](https://speedrun.a16z.com/companies/metal/usman-gul)
- [https://propakistani.pk/2026/09/02/airlift-co-founders-ai-startup-metal-raises-4-5-million/](https://propakistani.pk/2026/09/02/airlift-co-founders-ai-startup-metal-raises-4-5-million/)
- [https://techcrunch.com/2021/08/17/pakistans-airlift-raises-85-million-for-its-quick-commerce-startup-eyes-international-expansion](https://techcrunch.com/2021/08/17/pakistans-airlift-raises-85-million-for-its-quick-commerce-startup-eyes-international-expansion)
- [https://www.techstars.com/blog/podcasts/democratizing-venture-capital-with-usman-gul-of-metal](https://www.techstars.com/blog/podcasts/democratizing-venture-capital-with-usman-gul-of-metal)
- [https://www.castfox.net/podcast/tech-finance-with-sasha-orloff-b2b-fintech-ai-finance-tech-6590234/episode/e63-reverse-engineering-venture-capital-with-metals-usman-gul-240832](https://www.castfox.net/podcast/tech-finance-with-sasha-orloff-b2b-fintech-ai-finance-tech-6590234/episode/e63-reverse-engineering-venture-capital-with-metals-usman-gul-240832)
- [https://arxiv.org/abs/2404.16130](https://arxiv.org/abs/2404.16130)
