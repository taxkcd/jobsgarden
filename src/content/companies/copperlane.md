---
title: "Copperlane"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "copperlane"
generator: "job-garden: managed"
---

# Copperlane

## At a glance

- **Website:** [https://www.copperlane.ai/](https://www.copperlane.ai/)
- **Careers:** [https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer](https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer)

## Overview

- **What it does:** Copperlane builds an AI-native mortgage origination layer for lenders. Its agent, Penny, guides borrowers through the application, checks uploaded documents as they arrive, chases what is missing by text, voice and email, and hands loan officers complete, organized files. It sits on top of the lender's existing loan origination system rather than replacing it.
- **The problem:** Originating one US mortgage costs lenders around $11,800, and most of that goes into intake: loan officer time spent chasing and reviewing documents, loans lost to confusing applications and back-and-forth, and mistakes from badly structured files that surface late as underwriting conditions.
- **Customers:** Independent mortgage banks with roughly 50-500 loan officers, mortgage brokers and correspondent lenders; buyers are operations and lending leaders, daily users are loan officers, processors and borrowers. No customer is named publicly.
- **Industry:** Fintech / mortgage lending software (point of sale and verification layer)
- **Location:** San Francisco, CA, US
- **Size:** Team size: 4 (YC company page)
- **Funding:** $4.1M seed led by TQ Ventures, with Y Combinator (Winter 2026), US News Digital Ventures, Eight Capital and angels (company announcement, June 2026).
- **Hiring:** One open role on YC: Founding Software Engineer, on-site in San Francisco, US citizen/visa only; backend-heavy work on agentic AI pipelines in Python (FastAPI), PostgreSQL and AWS.
- **Products:**
  - Penny: an AI loan officer assistant that answers borrowers 24/7 (English, Spanish, Chinese), validates documents at upload and routes them to the right loan conditions
  - A native point of sale where borrowers apply and upload documents, with fields pre-filled from extracted data
  - Loan officer assistance in Slack or Microsoft Teams: file summaries, outstanding conditions, guideline search with cited Fannie Mae, Freddie Mac and investor references
  - Pre-underwriting checks: unexplained deposits, employment gaps, stale documents and income mismatches flagged before underwriting, with Letters of Explanation requested

## Important links

- **Website:** [https://www.copperlane.ai/](https://www.copperlane.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/copperlane](https://www.ycombinator.com/companies/copperlane)
- **Careers:** [https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer](https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer)
- **Blog:** [https://www.copperlane.ai/blog](https://www.copperlane.ai/blog)
- **Documentation:** [https://help.copperlane.ai/](https://help.copperlane.ai/)
- **Demo:** [https://youtu.be/-7Z8CI0O-GE](https://youtu.be/-7Z8CI0O-GE)
- **LinkedIn:** [https://www.linkedin.com/company/copperlane/](https://www.linkedin.com/company/copperlane/)

## People

- [Athan Zhang](people/athan-zhang) — Co-founder & CEO: Studied computer science at Princeton and was a quantitative developer at Five Rings; earlier at Leidos and Vytal, and twice on a startup's founding team. His parents worked at Freddie Mac and Fannie Mae, and he holds a mortgage loan officer license. Owner of Copperlane's AI governance policy.
- [Brianna Lin](people/brianna-lin) — Co-founder & COO: Studied computer science and finance in Penn's Jerome Fisher Management & Technology program; traded on Wall Street and founded Q2Q, an AI deal-sourcing startup for private equity, in the same YC batch before merging into Copperlane. Her family also worked in housing finance and real estate. Writes most of the company blog and represents it at industry conferences.

## Engineering and product

### What the company documents

- Backend services in Python (FastAPI) on Aurora PostgreSQL and AWS; React, Vite and TanStack on the frontend; multi-tenant architecture with security and compliance boundaries; integrations with LOS systems, voice and messaging. ([source](https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer))
- Engineering work centres on agentic AI pipelines: tool use, multi-step orchestration, evaluation and reliability at scale. ([source](https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer))
- OpenAI's API handles language, structured reasoning, speech recognition and speech generation for voice; Extend.ai does document classification and structured extraction (24-hour retention); Clerk handles authentication; production runs on AWS deployed through Porter. ([source](https://help.copperlane.ai/policies/ai-governance))
- Financial metrics such as debt-to-income and housing expense are computed by deterministic formulas in application logic, not by the model; field updates suggested from call transcripts are accepted or rejected one by one by loan officers before anything is written. ([source](https://help.copperlane.ai/policies/ai-governance))
- Social Security numbers and dates of birth are field-level encrypted with envelope encryption under AWS KMS; every action is logged with timestamp and user; outbound voice and text are blocked by default outside production. ([source](https://help.copperlane.ai/policies/ai-governance))
- Product improvement uses aggregated signal (whether staff accepted, edited or rejected an output, extraction confidence, failure patterns) to refine prompts, workflow logic, deterministic policy gates and evaluation datasets; borrower documents are not used to train models. ([source](https://help.copperlane.ai/policies/ai-governance))
- Penny integrates on top of existing LOS such as Encompass and Byte through adapter-based integrations; onboarding takes about 30 days. ([source](https://www.copperlane.ai/llms.txt))
- At application time Penny reviews bank statements, detects deposits larger than the income pattern suggests, asks the borrower to explain, and generates a compliant Letter of Explanation before the file reaches underwriting. ([source](https://www.copperlane.ai/blog/copperlane-seed-raise))

### Concepts behind the product

- **Loan origination systems (Encompass, Byte) and point of sale:** Copperlane sits between the borrower-facing POS and the lender's system of record.
- **Underwriting conditions:** Documents are routed to conditions; clearing them is what moves a file forward.
- **Fannie Mae / Freddie Mac income and asset rules:** Large deposits, employment gaps and income calculations follow agency guidelines that Penny cites.
- **Document classification and extraction:** W-2s, paystubs, tax returns and bank statements must become structured, checkable fields.
- **Human-in-the-loop agent design:** Regulation (TRID, ECOA, fair lending) keeps credit decisions with licensed staff, so every agent action needs an approval path and an audit log.
- **Multi-tenancy and field-level encryption:** Each lender's borrower data must be isolated and sensitive fields protected.

### Hard problems worth understanding

- Reading highly variable borrower documents reliably and catching inconsistencies without false alarms.
- Integrating with many LOS products and their condition models without replacing them.
- Letting an agent act on its own (follow-ups, filing) while keeping lenders in control and every step auditable.
- Keeping response times steady when loan volume spikes after a rate drop.
- Evaluating agent quality in a regulated domain where a wrong message to a borrower is costly.

### Engineering assumptions (inferred, not confirmed by the company)

- The LOS adapters likely map each system's loan and condition model (e.g. Encompass) to one internal loan-file schema, so Penny's workflows are written once.
- Document checks probably combine extraction output from Extend.ai with rule checks against the application (name match, dates, statement recency) and model reasoning only for unusual cases.
- Lender-configured approval workflows suggest a per-tenant policy layer deciding which agent actions run on their own and which wait for a human.
- Voice and SMS follow-up likely run as scheduled jobs per loan with consent and suppression checks before each send.

## Learning resources

- [Copperlane YC launch video](https://youtu.be/-7Z8CI0O-GE) (video): The product as the founders demo it
- [Copperlane on the Fintech Hunting Podcast](https://www.youtube.com/watch?v=QOxvzWcjL-A) (podcast): The COO on agentic AI in mortgage, lender adoption, compliance and cost to originate
- [Copperlane AI Governance policy](https://help.copperlane.ai/policies/ai-governance) (docs): The most detailed public account of their architecture, vendors, human review and data handling
- [Freddie Mac: Cost to Originate study (2024)](https://sf.freddiemac.com/docs/pdf/cost-to-originate-full-study-2024.pdf) (paper): The source of the origination-cost problem they cite
- [Fannie Mae Selling Guide](https://selling-guide.fanniemae.com/) (docs): The income, asset and documentation rules that Penny checks files against and cites
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) (article): Patterns for tool use, orchestration and when to keep a human in the loop, the core of their stack

## Practical projects

### Beginner: Deterministic DTI and housing-expense calculator

- **Build:** From structured paystub, W-2 and liability data, compute gross monthly income, debt-to-income and housing expense ratio, with a test suite of edge cases (overtime, bonus, multiple jobs).
- **You would learn:** Mortgage income rules, keeping calculations out of the model, testing financial logic
- **Why it relates:** Their policy says these metrics are computed by deterministic formulas, not the AI

### Intermediate: Bank statement large-deposit checker

- **Build:** Parse sample bank statements to transactions, compare deposits to stated income, flag ones over a threshold, and draft a Letter of Explanation request that names the date and amount.
- **You would learn:** Document extraction, rule thresholds from agency guides, generating constrained borrower messages
- **Why it relates:** Mirrors Penny's unexplained-deposit check before underwriting

### Advanced: Document-chasing agent with approval gates

- **Build:** A FastAPI + PostgreSQL service where an agent tracks required documents per loan, classifies uploads, maps them to conditions and proposes follow-ups by SMS/email; a per-tenant policy decides which actions run alone and which wait for approval; every action audited; an eval set of loan scenarios.
- **You would learn:** Agent orchestration, tool calling, multi-tenant policy, audit logs, evals
- **Why it relates:** Matches their stack and the human-in-the-loop design in their AI governance policy

## Questions worth discussing

- How do your LOS adapters represent conditions so a document upload lands on the right condition in Encompass and Byte alike?
- Which document checks are rules over extracted fields and which need the model, and how is that split evaluated?
- How do the deterministic policy gates work: what decides whether Penny sends a borrower message alone or waits for approval?
- How do you build evaluation datasets from accept/edit/reject signal without using borrower content?
- How do you keep Penny's response time steady when volume spikes after a rate drop?

## Not verified

- Efficiency figures (25x loan officer output, 75% fewer human touches, 2x loan volume) are self-reported or illustrative
- No customer lender is named publicly; homepage testimonials are anonymous
- Developer documentation, API reference and changelog on the help center need a customer login
- Brianna Lin's Wall Street employer and years are not stated
- Engineering headcount beyond the YC team size of 4 not known

## Sources

- [https://www.copperlane.ai/](https://www.copperlane.ai/)
- [https://www.copperlane.ai/llms.txt](https://www.copperlane.ai/llms.txt)
- [https://www.copperlane.ai/company](https://www.copperlane.ai/company)
- [https://www.copperlane.ai/blog/copperlane-seed-raise](https://www.copperlane.ai/blog/copperlane-seed-raise)
- [https://www.copperlane.ai/blog/meet-the-founders](https://www.copperlane.ai/blog/meet-the-founders)
- [https://www.copperlane.ai/blog/fintech-hunting-podcast](https://www.copperlane.ai/blog/fintech-hunting-podcast)
- [https://www.copperlane.ai/blog/ice-experience-2026](https://www.copperlane.ai/blog/ice-experience-2026)
- [https://www.ycombinator.com/companies/copperlane](https://www.ycombinator.com/companies/copperlane)
- [https://www.ycombinator.com/launches/Pbl-copperlane-ai-native-mortgage-loan-origination](https://www.ycombinator.com/launches/Pbl-copperlane-ai-native-mortgage-loan-origination)
- [https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer](https://www.ycombinator.com/companies/copperlane/jobs/RW3yRBp-founding-software-engineer)
- [https://www.ycombinator.com/founders/1705932-athan-zhang](https://www.ycombinator.com/founders/1705932-athan-zhang)
- [https://www.ycombinator.com/founders/3082094-brianna-lin](https://www.ycombinator.com/founders/3082094-brianna-lin)
- [https://help.copperlane.ai/policies/ai-governance](https://help.copperlane.ai/policies/ai-governance)
