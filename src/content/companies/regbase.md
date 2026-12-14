---
title: "Regbase"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "regbase"
generator: "job-garden: managed"
---

# Regbase

## At a glance

- **Website:** [https://regbase.com/](https://regbase.com/)

## Overview

- **What it does:** Regbase is an AI research platform that builds regulatory databases for legal and compliance teams: agents search many providers for new and proposed laws, consultations, enforcement moves and grants across countries, languages and local jurisdictions, match each result to the official legal text, answer questions with citations to specific sections, and send email alerts as the database updates.
- **The problem:** Teams that track new laws still rely on manual research, and the updates that matter often sit on obscure local sites, draft bill portals, consultation pages, regulators' social media posts, non-English pages and documents behind QR codes or registration, which search engines and LLMs never see.
- **Customers:** Lawyers, researchers, compliance officers and government vendors; practice areas include employment, AI governance, healthcare, privacy, climate and sustainability, private equity and regulated industries. The site says Fortune 500 companies, global consultancies and law firms use it.
- **Industry:** Legal tech / regulatory intelligence
- **Location:** New York City, NY
- **Size:** Team size: 3 (YC company page).
- **Funding:** Y Combinator Spring 2026; also backed by Long Journey. No round size published.
- **Hiring:** No open roles on the YC jobs tab; the site has no careers page.
- **Products:**
  - Regulatory trackers: databases of rules, bills and agency updates built in minutes from a natural-language request
  - Analysis: natural-language questions over the database (deadlines, penalties) answered from the official text with section citations
  - Tracking: background updates and configurable email alerts
  - Regulatory opportunities: grants and government funding (e.g. expiring school safety grants)
  - Public living trackers (state food additive law, FDA GRAS reform, PFAS, California SB 253/261) with change logs and verification dates
  - The Data Center Legal Patchwork: an interactive map of data center incentives, restrictions and bans across US states and local jurisdictions

## Important links

- **Website:** [https://regbase.com/](https://regbase.com/)
- **YC profile:** [https://www.ycombinator.com/companies/regbase](https://www.ycombinator.com/companies/regbase)
- **Product:** [https://regbase.com/trackers](https://regbase.com/trackers)
- **Blog:** [https://regbase.com/analysis](https://regbase.com/analysis)
- **Demo:** [https://www.youtube.com/watch?v=lY1La0A4iaw](https://www.youtube.com/watch?v=lY1La0A4iaw)
- **LinkedIn:** [https://www.linkedin.com/company/regbase](https://www.linkedin.com/company/regbase)

## People

- [Natalie Aresta-Katz](people/natalie-aresta-katz) — Co-founder & CEO: Spent three years as a regulatory researcher at the law firm Paul, Weiss, supporting a client that needed new legislation tracked across 45 countries at once; that is where the idea for Regbase came from. Earlier founded Saponify and sold over $1M of soap base on Amazon between 16 and 22. First sustainable business major at NYU Stern; MBA from Columbia. Writes Regbase's public analysis and trackers.
- [Ethan Shea](people/ethan-shea) — Co-founder & CTO: Built the agentic search platform Regbase uses to create regulatory databases. Previously a staff engineer at Vercel, where he built the observability backend and the first Vercel Agent and led security observability; before that at Citadel, where his team maintained the firm's master list of everything that can be traded, and at Microsoft. Grew up in Seattle; University of Washington.

## Engineering and product

### What the company documents

- Three steps: agents search the web with many search providers to build a complete database; each result is matched to the official legal text and filtered by natural-language relevance; questions are answered from the official text with citations to specific sections; the database updates in the background with email alerts configured in natural language. ([source](https://regbase.com/))
- Sources covered include local and niche government portals, non-English laws (Japanese, Arabic, Portuguese, Korean), regulators' posts on LinkedIn, X and Facebook, and documents behind access gates such as PDFs behind QR codes and registration-only consultation portals. ([source](https://regbase.com/))
- Reported results: $400M in expiring US school safety grants found for a client, 80 greenhouse gas disclosure requirements identified in 45 countries for a manufacturer, regulations found behind QR codes and on a site that required watching an ad. ([source](https://www.ycombinator.com/launches/Pxj-regbase-al-native-legal-research))
- Public trackers carry per-row status dates, a dated change log of what was re-verified or corrected, links to primary sources (bill texts, Federal Register, court dockets), and a last-verified date with a named human author. ([source](https://regbase.com/state-food-additive-tracker))
- The Data Center Legal Patchwork maps incentives, restrictions and bans across all 50 states and thousands of local jurisdictions, offers the research dataset as gzipped JSON, and notes that it uses AI and may make mistakes. ([source](https://regbase.com/datacenters))

### Concepts behind the product

- **Agentic web research:** The core of finding documents that ordinary search and LLMs miss.
- **Retrieval with citations (grounded QA):** Answers must cite specific sections of the official text.
- **Multilingual information retrieval:** Many rules exist only in the jurisdiction's language.
- **Entity resolution and deduplication:** The same bill appears in news, social posts and official portals.
- **Change detection and alerting:** Trackers update in the background and email what changed.
- **Legislative process basics:** Status (proposed, delivered, vetoed, enacted, enjoined) drives what a tracker shows.

### Hard problems worth understanding

- Finding sources that are not indexed: gated PDFs, QR codes, social posts.
- Linking a news item or post to the authoritative legal text.
- Keeping status current across many jurisdictions without re-checking everything.
- Avoiding false answers in a domain where a missed or wrong rule is costly.
- Covering many languages with consistent quality.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely runs an agent loop per jurisdiction and topic that fans out queries across search providers and languages, then deduplicates and classifies results.
- Matching a result to the official text probably needs per-jurisdiction knowledge of where official gazettes and bill portals live.
- Human review is probably part of the published trackers, given named authors and verification dates; how much of the customer product is reviewed by people is not stated.

## Learning resources

- [YC Launch: Regbase, AI-native legal research](https://www.ycombinator.com/launches/Pxj-regbase-al-native-legal-research) (article): The founders' framing of the problem and the cases they cite.
- [Regbase demo video](https://www.youtube.com/watch?v=lY1La0A4iaw) (video): Shows building a tracker and asking questions of it.
- [State Food Additive & Dye Law Tracker](https://regbase.com/state-food-additive-tracker) (article): A real tracker: its tables, change log and primary sources show what the product outputs.
- [The Data Center Legal Patchwork](https://regbase.com/datacenters) (docs): A large multi-jurisdiction dataset built with their system, with downloadable data.
- [Introducing Vercel Agent](https://vercel.com/blog/introducing-vercel-agent) (article): Background on the agent product the CTO worked on before Regbase.

## Practical projects

### Beginner: Bill status tracker for one state

- **Build:** Pick one state legislature's public bill pages, scrape a handful of bills on one topic, store their status history and print what changed since the last run.
- **You would learn:** Scraping official sources, storing history and change detection.
- **Why it relates:** Regbase's trackers keep dated status and a change log per bill.

### Intermediate: Cited question answering over laws

- **Build:** Load the text of a few laws, split them by section, and answer questions such as deadlines and penalties with an LLM that must cite the section ids it used; reject answers whose citations do not contain the claim.
- **You would learn:** Grounded retrieval, section-level citations and citation checking.
- **Why it relates:** Regbase answers questions from the official text with citations to specific sections.

### Advanced: Multilingual regulation finder

- **Build:** Write an agent that searches in two non-English languages for new rules on one topic, translates and classifies results, deduplicates them and links each to its official gazette or bill page.
- **You would learn:** Multilingual search, deduplication and linking secondary mentions to primary sources.
- **Why it relates:** Mirrors Regbase's non-English sources and matching to official text.

## Questions worth discussing

- How does the agent find sources that are not indexed, such as gated PDFs or a rule shared only on social media?
- How do you match a news item or a post to the official legal text, and what happens when no official text exists yet?
- How do you measure recall: how do you know what the system missed?
- Where in the product does a person verify results, and where does the system run unattended?
- What did building the Vercel Agent teach about agent infrastructure that carried over to Regbase?

## Not verified

- A START pod episode (April 2026) interviews Natalie Aresta-Katz; the page found was a podcast aggregator, not the show's own site, so it is not linked.
- Investors beyond Y Combinator and Long Journey, and any round size, are not published.
- The site says Fortune 500 companies and leading law firms use Regbase; no customer is named.

## Sources

- [https://regbase.com/](https://regbase.com/)
- [https://regbase.com/trackers](https://regbase.com/trackers)
- [https://regbase.com/analysis](https://regbase.com/analysis)
- [https://regbase.com/analysis/new-york-food-bill-veto](https://regbase.com/analysis/new-york-food-bill-veto)
- [https://regbase.com/state-food-additive-tracker](https://regbase.com/state-food-additive-tracker)
- [https://regbase.com/datacenters](https://regbase.com/datacenters)
- [https://www.ycombinator.com/companies/regbase](https://www.ycombinator.com/companies/regbase)
- [https://www.ycombinator.com/launches/Pxj-regbase-al-native-legal-research](https://www.ycombinator.com/launches/Pxj-regbase-al-native-legal-research)
