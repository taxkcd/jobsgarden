---
title: "Clarum"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "clarum"
generator: "job-garden: managed"
---

# Clarum

## At a glance

- **Website:** [https://clarum.ai/](https://clarum.ai/)

## Overview

- **What it does:** Clarum is an intelligence layer for private capital firms. It structures a firm's internal data (deal memos, diligence, partner notes, returns) into a single model of how the firm operates, so questions that took days return complete, consistent answers in seconds, and every AI tool or agent the firm uses draws on the same model. Its YC profile describes AI agents that automate diligence, monitoring and reporting, individualized per firm (checklists, templates, scoring models).
- **The problem:** Private capital firms hold decades of proprietary data that cannot be queried: questions such as which software deals were passed on and why, what diligence missed on underperforming deals, or which companies share a concentration risk cannot be answered. Diligence itself is manual work across large, disorganized data rooms under tight deadlines.
- **Customers:** Private capital firms: GPs and LPs, private equity (including lower-middle-market firms) and family offices. The website says Clarum has partnered with a founding cohort of GPs and LPs.
- **Industry:** Fintech / B2B SaaS for private markets (private equity, investment management)
- **Location:** San Francisco (YC profile)
- **Size:** Not published on the YC profile.
- **Funding:** Y Combinator Winter 2024 batch; founded 2023. No round size was found.
- **Hiring:** No open roles are listed on the YC profile and the website has no careers page.
- **Products:**
  - Clarum intelligence layer: a single queryable model of a firm's internal data that its AI tools and agents share
  - AI agents for private-market diligence, monitoring and reporting, tailored to each firm's checklists, templates and scoring models
  - Earlier AI associate for PE due diligence working inside Excel, Word and PowerPoint: screening memos, returns analyses, CIM and legal summaries, cross-file inconsistency flags, data-room categorization

## Important links

- **Website:** [https://clarum.ai/](https://clarum.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/clarum](https://www.ycombinator.com/companies/clarum)
- **LinkedIn:** [https://www.linkedin.com/company/clarum-ai](https://www.linkedin.com/company/clarum-ai)
- **Demo:** [https://youtu.be/absLLXBYswc](https://youtu.be/absLLXBYswc)

## People

- [Anton Otaner](people/anton-otaner) — Co-founder & CEO: Met his co-founder at McGill University, where they won first place in the university hackathon. Before Clarum he was a blockchain engineer at Mint, working on blockchain infrastructure for securing gated content, and led augmented reality product development at EPHAS, an Ericsson One startup. Runs marathons.
- [Tommy He](people/tommy-he) — Co-founder (named in the YC launch posts): Met Anton at McGill University. Worked on low-latency market connections and trade execution at Tower Research Capital, and before that on the private intersection of knowledge graphs at Optable, an ad-tech startup.

## Engineering and product

### What the company documents

- Clarum structures a firm's internal data into a single model of how it operates; every AI tool or agent the firm uses draws on the same model, built once. ([source](https://clarum.ai/))
- Its agents learn how each firm works and individualize checklists, templates and scoring models; Clarum also acts as a self-updating knowledge base across every document the firm has seen. ([source](https://www.ycombinator.com/companies/clarum))
- Data is imported from virtual data rooms (VDRs), shared drives or local files; a due-diligence questionnaire is uploaded and answered, with every number or sentence linked back to its source document; follow-up questions and RFIs are generated from missing information; search finds charts in PDFs, tables in spreadsheets and numbers in presentations. ([source](https://www.ycombinator.com/launches/KdZ-clarum-ai-powered-due-diligence))
- The product works directly in Excel, Word and PowerPoint to structure financials, extract deal terms, reconcile income statements, summarize CIMs and legal documents and flag inconsistencies across files. ([source](https://www.ycombinator.com/launches/NIt-clarum-your-ai-associate-for-private-equity-due-diligence))

### Concepts behind the product

- **Entity resolution:** The same company, deal or person appears under different names across memos, spreadsheets and notes.
- **Knowledge graphs / structured data models:** Clarum turns unstructured firm records into one queryable model.
- **Document extraction from PDFs, spreadsheets and decks:** Data-room contents and financials arrive in mixed formats.
- **Retrieval with source citation:** Every answer is linked back to the document it came from.
- **Private equity diligence workflow (CIM, IC memo, DDQ, VDR):** The vocabulary and process Clarum automates.

### Hard problems worth understanding

- Turning decades of inconsistent, unstructured records into one consistent model without losing nuance.
- Giving complete answers (every relevant deal) rather than the top few search hits.
- Keeping the model current as new deals and notes arrive.
- Handling the confidentiality and access controls private capital data demands.
- Adapting to each firm's own process rather than a single generic workflow.

### Engineering assumptions (inferred, not confirmed by the company)

- The 'single model of how a firm operates' is probably an entity-centric schema or knowledge graph (deals, companies, people, decisions, outcomes) built by extracting from unstructured documents.
- Answering questions like 'why did we pass' likely needs linking partner notes and IC memos to deal records over time, so entity resolution across documents is probably a core problem.
- Exposing the model to 'every AI tool or agent' suggests an API or MCP-style interface on top of it.

## Learning resources

- [YC Launch: Clarum - AI-powered due diligence](https://www.ycombinator.com/launches/KdZ-clarum-ai-powered-due-diligence) (article): Describes the traceable-answer approach and the diligence workflow.
- [YC Launch: Clarum - Your AI Associate for Private Equity Due Diligence](https://www.ycombinator.com/launches/NIt-clarum-your-ai-associate-for-private-equity-due-diligence) (article): Lists the concrete diligence tasks the product automates.
- [Clarum demo video](https://youtu.be/absLLXBYswc) (video): Short demo linked from the second YC launch.
- [Clarum website](https://clarum.ai/) (article): The current positioning: one model of a firm's data that all its AI tools share.

## Practical projects

### Beginner: Cited Q&A over a mock data room

- **Build:** Put a few public company filings and a short questionnaire in a folder; answer each question with retrieval and quote the exact source passage and page for every answer.
- **You would learn:** Chunking mixed documents, retrieval and verifiable citation.
- **Why it relates:** Clarum links every number or sentence back to its source document.

### Intermediate: Deal register from unstructured memos

- **Build:** Write a dozen fictitious deal memos and partner notes; extract a structured table (company, sector, stage, decision, reasons) and answer 'which software deals did we pass on and why' from the table, not from free-text search.
- **You would learn:** Schema design, structured extraction and why complete answers need structure.
- **Why it relates:** Clarum's example questions are answered from a structured model of the firm's data.

### Advanced: Entity resolution across firm documents

- **Build:** Create documents that refer to the same companies and people with variant names, abbreviations and typos; build a resolver that merges them into a small knowledge graph and measure precision and recall against a hand-made truth set.
- **You would learn:** Entity resolution, graph modelling and evaluation.
- **Why it relates:** Questions like shared concentration risk require linking the same entities across many records.

## Questions worth discussing

- What does the 'single model of how a firm operates' look like: a fixed schema, a per-firm schema or a graph?
- How do you make answers complete, so 'which deals did we pass on' returns every deal and not only the most similar ones?
- How do partner notes and IC discussions get linked to the deal they belong to?
- How do other AI tools at a firm consume the model: an API, MCP or exports?
- How do you handle access control when different teams at a firm may see different deals?

## Not verified

- Tommy He is named as co-founder in both YC launch posts but is not listed among active founders on the current YC profile; his current role was not confirmed.
- The founding cohort of GPs and LPs is not named on the website.
- Team size and funding amount were not found.

## Sources

- [https://clarum.ai/](https://clarum.ai/)
- [https://www.ycombinator.com/companies/clarum](https://www.ycombinator.com/companies/clarum)
- [https://www.ycombinator.com/launches/KdZ-clarum-ai-powered-due-diligence](https://www.ycombinator.com/launches/KdZ-clarum-ai-powered-due-diligence)
- [https://www.ycombinator.com/launches/NIt-clarum-your-ai-associate-for-private-equity-due-diligence](https://www.ycombinator.com/launches/NIt-clarum-your-ai-associate-for-private-equity-due-diligence)
