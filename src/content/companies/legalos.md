---
title: "LegalOS"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "legalos"
generator: "job-garden: managed"
---

# LegalOS

## At a glance

- **Website:** [https://www.legalos.ai/](https://www.legalos.ai/)
- **Careers:** [https://www.legalos.ai/career](https://www.legalos.ai/career)

## Overview

- **What it does:** LegalOS prepares U.S. employment-based visa and green card cases for companies and high-skill individuals. AI agents assess the case, compile evidence and draft the petition; an experienced immigration attorney reviews every filing.
- **The problem:** Traditional immigration firms can take 6-8 weeks to prepare a petition and charge $10k-$35k per visa, with little visibility into case progress and uneven quality that leads to Requests for Evidence (RFEs), delays and denials.
- **Customers:** Startups (with a YC-founder focus), growing companies and enterprises hiring international talent, and high-skill self-petitioners.
- **Industry:** Legal tech / AI-assisted immigration services
- **Location:** San Francisco, CA; the founding engineer role is San Francisco or remote
- **Size:** Team size: 3 (YC company page)
- **Funding:** Backed by Y Combinator (Winter 2026 batch). No round amount is published.
- **Hiring:** Founding Engineer (San Francisco or remote, YC jobs page; full-stack TypeScript/React/Next.js with agent systems). The company careers page also lists Design Engineer and Undergraduate Internship (remote).
- **Products:**
  - Employment visas: E-2, E-3, H-1B, L-1A, L-1B, O-1, TN petitions
  - Employment-based green cards: EB-1A, EB-1C, EB-2 NIW
  - Client app (app.legalos.ai): intake, document upload and case tracking for teams with several cases
  - Free tools: USCIS fee calculator and O-1A eligibility checker

## Important links

- **Website:** [https://www.legalos.ai/](https://www.legalos.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/legalos](https://www.ycombinator.com/companies/legalos)
- **Careers:** [https://www.legalos.ai/career](https://www.legalos.ai/career)
- **Blog:** [https://www.legalos.ai/blog](https://www.legalos.ai/blog)
- **Contact:** [https://www.legalos.ai/contact](https://www.legalos.ai/contact)
- **LinkedIn:** [https://www.linkedin.com/company/legalosai/](https://www.linkedin.com/company/legalosai/)
- **Demo:** [https://www.youtube.com/watch?v=KkhN4KHBXCU](https://www.youtube.com/watch?v=KkhN4KHBXCU)

## People

- [Matthew Asir](people/matthew-asir) — Co-founder & CEO: Leads product and AI at LegalOS. Grew up around his family's U.S. immigration law practice. Earlier founded Legal Bullet, an immigration SaaS, for which he was named to Forbes 30 Under 30; studied Astrophysics at the University of Chicago.
- [Claire Jutabha](people/claire-jutabha) — Co-founder & CTO: Leads engineering and AI and built the specialized agents (24, per the launch post) behind petition drafting. Previously built LLM safety pipelines at TikTok, document-classification models at Notarize, and worked on the Mars Exploration team at NASA JPL. MS and BS in Computer Science from USC.
- [Rachel Asir](people/rachel-asir) — Co-founder & COO: Owns operations and customer experience. Grew up around the family immigration law practice. Previously managed 20+ client deals at United Talent Agency; double-majored in Economics and Media Studies at the University of Chicago.

## Engineering and product

### What the company documents

- Application is Next.js/TypeScript with a Supabase/PostgreSQL backend, plus AI workflows, agent systems, document generation and internal review tools. ([source](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer))
- Agent work covers tool use, retrieval, orchestration, state management and file/sandbox execution; listed frameworks of interest include Vercel AI SDK, Mastra and MCP, with RAG, structured outputs and evals. ([source](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer))
- Review tools are built with source attribution, version history and human checkpoints so attorneys can verify and improve AI-generated work; evaluations, tests and observability are built with the legal team. ([source](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer))
- Product features include intake, evidence collection, case dashboards, document uploads, notifications, evidence mapping, case drafting and document generation. ([source](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer))
- Process: client intake and document upload, AI drafting by specialized agents (24, per the launch post) designed from 12,000 successful petitions, attorney review of every filing, filing-ready petition in as little as 48 hours. ([source](https://www.ycombinator.com/launches/PEk-legalos-ai-native-immigration-law-firm))

### Concepts behind the product

- **Source attribution / grounded generation:** Every claim in a petition must trace back to an exhibit an attorney can check.
- **Human-in-the-loop checkpoints:** Attorneys must approve agent output before filing; the interface decides how fast and how safely they can do it.
- **LLM evaluations:** Measuring draft quality against attorney edits and RFE outcomes is how agent changes are judged.
- **Agent orchestration and state:** A petition spans many steps (assessment, evidence, letters, forms) that must resume and stay consistent.
- **Visa evidentiary standards:** O-1 and EB-2 NIW criteria define what the agents must find and argue for.

### Hard problems worth understanding

- Keeping citations exact when documents are long, scanned or in mixed formats.
- Designing review interfaces that make attorney verification faster than writing from scratch, without encouraging rubber-stamping.
- Building evals for legal drafting where the true outcome (approval or RFE) arrives months later.
- Handling sensitive personal documents with strict access control and audit trails.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely maps each uploaded document to the specific regulatory criteria for a visa type (e.g. O-1 or EB-2 NIW prongs), because petitions argue criterion by criterion.
- Likely relies on Supabase row-level security or similar for per-client document permissions, given sensitive immigration files and a multi-case dashboard; not stated.
- Likely stores drafts as versioned structured sections so attorney edits can be compared with agent output and fed back into evals.

## Learning resources

- [Meet LegalOS (launch video)](https://www.youtube.com/watch?v=KkhN4KHBXCU) (video): The company's own introduction to the product
- [LegalOS launch post on YC](https://www.ycombinator.com/launches/PEk-legalos-ai-native-immigration-law-firm) (interview): Founders' description of the problem, process and traction
- [LegalOS Founding Engineer job post](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer) (docs): The most detailed public account of their stack and agent work
- [EB-2 NIW: A Complete Guide (LegalOS blog)](https://www.legalos.ai/blogs/eb-2-niw-a-complete-guide) (article): Shows the evidence structure (Dhanasar prongs) their agents must assemble
- [USCIS: O-1 Visa, Individuals with Extraordinary Ability or Achievement](https://www.uscis.gov/working-in-the-united-states/temporary-workers/o-1-visa-individuals-with-extraordinary-ability-or-achievement) (docs): The official requirements behind their most common petition type
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) (article): Clear patterns for workflows vs agents and human checkpoints

## Practical projects

### Intermediate: Cited evidence mapper

- **Build:** Take a set of PDFs (CV, award letters, press) and map each to O-1 criteria, with every claim linked to the page and passage it came from. Show unsupported claims in red.
- **You would learn:** Document parsing, retrieval with citations, structured outputs
- **Why it relates:** Mirrors their evidence mapping with source attribution

### Advanced: Attorney review interface with versioned drafts

- **Build:** A Next.js + Postgres app where an agent drafts a petition section, a reviewer accepts or edits each paragraph, and every version is stored with a diff. Export reviewer edits as an eval set.
- **You would learn:** Human-in-the-loop UI design, version history, turning edits into evals
- **Why it relates:** Matches their review tools with version history and human checkpoints

## Questions worth discussing

- How do you keep a citation tied to the exact passage when an exhibit is a scanned or reformatted document?
- What signal from attorney edits feeds back into your evals, and how do you weigh it against final USCIS outcomes?
- How are the specialized agents divided: by visa type, by petition section, or by task (evidence, letters, forms)?
- Where do the human checkpoints sit today, and which ones would you like to remove as confidence grows?

## Not verified

- Funding amount beyond YC backing not found
- 100% approval rate and 12,000-petition figure are self-reported
- Wording conflict: YC page and blog call LegalOS an 'AI-native immigration law firm'; the website footer says 'LegalOS Inc. is not a law firm'
- No GitHub, personal site or podcast/interview found for any founder
- Year of Matthew Asir's Forbes 30 Under 30 listing not confirmed

## Sources

- [https://www.ycombinator.com/companies/legalos](https://www.ycombinator.com/companies/legalos)
- [https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer](https://www.ycombinator.com/companies/legalos/jobs/jZy2UFU-founding-engineer)
- [https://www.ycombinator.com/launches/PEk-legalos-ai-native-immigration-law-firm](https://www.ycombinator.com/launches/PEk-legalos-ai-native-immigration-law-firm)
- [https://www.ycombinator.com/founders/2312887-matthew-asir](https://www.ycombinator.com/founders/2312887-matthew-asir)
- [https://www.ycombinator.com/founders/2782778-claire-jutabha](https://www.ycombinator.com/founders/2782778-claire-jutabha)
- [https://www.legalos.ai/](https://www.legalos.ai/)
- [https://www.legalos.ai/career](https://www.legalos.ai/career)
- [https://www.legalos.ai/about-us](https://www.legalos.ai/about-us)
- [https://www.legalos.ai/blogs/legalos-yc-were-in-the-w26-batch](https://www.legalos.ai/blogs/legalos-yc-were-in-the-w26-batch)
- [https://www.legalos.ai/blogs/eb-2-niw-a-complete-guide](https://www.legalos.ai/blogs/eb-2-niw-a-complete-guide)
- [https://www.youtube.com/watch?v=KkhN4KHBXCU](https://www.youtube.com/watch?v=KkhN4KHBXCU)
- [https://www.uscis.gov/working-in-the-united-states/temporary-workers/o-1-visa-individuals-with-extraordinary-ability-or-achievement](https://www.uscis.gov/working-in-the-united-states/temporary-workers/o-1-visa-individuals-with-extraordinary-ability-or-achievement)
- [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
