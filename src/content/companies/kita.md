---
title: "Kita"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "kita"
generator: "job-garden: managed"
---

# Kita

## At a glance

- **Website:** [https://kita.ai/](https://kita.ai/)
- **Careers:** [https://kita.ai/careers](https://kita.ai/careers)

## Overview

- **What it does:** Kita is an AI underwriting platform for lenders. It extracts fraud-checked data from borrower documents (bank statements, payslips, e-wallet screenshots, photographed ledgers), applies the lender's credit policy and drafts a credit memo in which every figure links to its source page; lenders make the final decision.
- **The problem:** In emerging markets borrower financial data sits in unstructured, often degraded documents rather than banking APIs, so lenders either review them by hand or use OCR that fails on real-world inputs; this slows loan decisions and limits lending volume.
- **Customers:** Lenders: microfinance, consumer and SME lenders in Southeast Asia and Latin America, and in the US small business/SBA, equipment finance, commercial real estate lenders, CDFIs, credit unions and community banks, plus loan brokers. Named customers include TRBank (Philippines) and N90.
- **Industry:** Fintech / lending, document AI and underwriting
- **Location:** San Francisco (YC profile); engineering in Silicon Valley with forward-deployed teams in Southeast Asia, Latin America and the US. Live in the Philippines, Indonesia, Mexico and the US.
- **Size:** Team size: 3 (YC company page).
- **Funding:** $4.5M seed led by BoxGroup, announced August 2026, with Y Combinator, Golden Gate Ventures, US News Digital Ventures, BEENEXT, Kaya Founders, Genting Ventures, Apex Star Capital and angels. YC Winter 2026 batch.
- **Hiring:** Founding Engineer (San Francisco), Chief of Staff (San Francisco / Manila), Founding GTM (San Francisco), Senior Underwriting Consultant (Remote, US), per kita.ai/careers. The careers page also invites people to write in if no role fits.
- **Products:**
  - AI Underwriter: reads the full file, spreads financials, tests them against the lender's credit policy and drafts a cited credit memo
  - Kita Capture: extracts structured, fraud-checked JSON from 50+ financial, legal and identity document types, via API
  - AI Credit Officer: messages borrowers on WhatsApp, SMS or email in their language to collect missing documents
  - Intelligent LOS: a loan origination system
  - AI Loan Application and Borrower Portal: intake tools that catch errors at submission

## Important links

- **Website:** [https://kita.ai/](https://kita.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/kita](https://www.ycombinator.com/companies/kita)
- **Careers:** [https://kita.ai/careers](https://kita.ai/careers)
- **Documentation:** [https://kita.ai/docs](https://kita.ai/docs)
- **Blog:** [https://kita.ai/blog](https://kita.ai/blog)
- **Demo:** [https://demo.kita.ai/](https://demo.kita.ai/)
- **LinkedIn:** [https://www.linkedin.com/company/kitafi/](https://www.linkedin.com/company/kitafi/)
- **Contact:** [https://kita.ai/contact](https://kita.ai/contact)

## People

- [Carmel Limcaoco](people/carmel-limcaoco) — Founder & CEO: From Manila. Studied Symbolic Systems and Music at Stanford and was completing a master's in Computer Science there before building Kita full time. Spent three summers in audio and music product at Apple; earlier launched the first Product Fellowship in the Philippines and co-founded DAHA in 2022.
- [Rhea Malhotra](people/rhea-malhotra) — Founder & CTO: Completed bachelor's and master's degrees in Computer Science at Stanford and was an incoming PhD student in computer vision and robotics at Princeton. Received the Stanford CS Department's Firestone Medal in 2025; the YC page says she has authored 7 papers and worked on the COVID-19 vaccine at Pfizer at 17.

## Engineering and product

### What the company documents

- Uses vision-language models instead of traditional OCR for noisy real-world documents, with built-in fraud checks, producing document-level risk signals; plans a learning loop linking signals to each lender's repayment outcomes. ([source](https://www.ycombinator.com/launches/PEj-kita-turn-financial-documents-into-risk-signals-for-lenders))
- Aggregates (average balance, net cash flow, recurring income) are computed in code from extracted rows, not by a language model; debit/credit direction is classified deterministically from statement columns; a table classifier separates sub-tables from the transaction register. ([source](https://kita.ai/blog/bank-statement-extraction-benchmark))
- Credit decisions run through deterministic code with policy enforced there, not in prompts; the model is confined to narrow tasks with a deterministic check after each; model, prompt, parser, schema and policy are versioned together and logged so decisions can be replayed. ([source](https://kita.ai/blog/deterministic-decisioning-llm-research))
- Kita Capture builds on recognition-guided diffusion: text-conditioned super-resolution for degraded financial records, guided by weak OCR, layout cues and priors from similar documents. ([source](https://kita.ai/blog/reconstructing-financial-evidence-from-degraded-documents))
- Capture API: async POST /documents returning 202 with a job id, polling or webhooks, bearer-token keys with document:read/write scopes; bank-statement results in result.extracted_data. ([source](https://kita.ai/docs/capture))
- Checks include document tampering, account matching, balance reconciliation and cross-document flags; every figure in a draft memo links to its source page; customer-specific tenants, customer-controlled keys, in-region data (SEA, LatAm, US), provider allowlisting; ISO 27001 and SOC 2 Type II. ([source](https://kita.ai/))

### Concepts behind the product

- **Vision-language document extraction:** The core of reading crumpled, photographed and screenshot documents that OCR fails on.
- **Deterministic decisioning around LLMs:** Lending decisions must be auditable and repeatable; Kita keeps policy in code.
- **Document fraud and tamper detection:** Edited statements and payslips are a main risk in document-based lending.
- **Financial spreading:** Turning statements into comparable numbers is what the AI Underwriter automates.
- **Gini / AUC for credit models:** Kita measures the value of document signals as Gini lift over bureau scores.
- **Provenance and citation:** Each memo figure links to its source page for auditability.

### Hard problems worth understanding

- Complete transaction capture on long, multi-page statements where models silently drop rows.
- Detecting edited or forged documents when inputs are low-quality photos and screenshots.
- Restoring degraded text without hallucinating plausible but wrong figures.
- Supporting many document formats across countries and languages without one-off parsers.
- Keeping decisions replayable across model upgrades.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely runs per-market document schemas and parsers, since Capture supports PH, MX and ID with local-language and market context.
- Probably combines model extraction with arithmetic reconciliation (opening balance + credits - debits = closing balance) as a confidence signal, given balance reconciliation is named as a check.
- The per-lender learning loop likely needs outcome data joined to document signals over months, so it is probably still early.

## Learning resources

- [Bank Statement Extraction, Benchmarked: 9 AI Systems on Real Lending Documents](https://kita.ai/blog/bank-statement-extraction-benchmark) (article): Their own benchmark; shows which errors matter for underwriting and how they compute signals in code.
- [Deterministic Credit Decisioning with LLMs](https://kita.ai/blog/deterministic-decisioning-llm-research) (article): Explains where they let models act and where policy lives in code.
- [Reconstructing Financial Evidence from Degraded Documents](https://kita.ai/blog/reconstructing-financial-evidence-from-degraded-documents) (article): Their research direction on restoring photographed and compressed documents.
- [FinovateFall 2026 – Kita](https://finovate.com/videos/finovatefall-2026-kita/) (video): CEO and CTO demo the AI Underwriter.
- [Kita Capture API quickstart](https://kita.ai/docs/capture) (docs): Shows the async document API shape customers integrate with.
- [YC Launch: Kita](https://www.ycombinator.com/launches/PEj-kita-turn-financial-documents-into-risk-signals-for-lenders) (interview): The founders' framing of the problem in emerging markets.

## Practical projects

### Intermediate: Bank statement extractor with reconciliation

- **Build:** Extract transactions from a few sample statement PDFs and photos with a vision model, then compute totals in code and check opening + credits - debits = closing.
- **You would learn:** Structured extraction, row completeness and using arithmetic as a correctness check.
- **Why it relates:** Matches Kita's practice of computing aggregates in code from extracted rows.

### Intermediate: Policy-in-code memo drafter

- **Build:** Write a small credit policy as code (limits, required documents), score a borrower from extracted data, and have an LLM draft a memo whose reasons must match the scoring output and cite source pages.
- **You would learn:** Separating model drafting from deterministic decisions, and validating generated text.
- **Why it relates:** Mirrors Kita's deterministic decisioning pattern.

### Advanced: Tamper detection on statement images

- **Build:** Create edited versions of sample statements (changed amounts, pasted digits) and build checks: font and pixel inconsistencies, metadata, and balance mismatches.
- **You would learn:** Image forensics basics and combining weak signals into a fraud flag.
- **Why it relates:** Kita Capture checks documents for edits and forgery.

## Questions worth discussing

- How do you detect dropped transaction rows on long statements before the totals are computed?
- Where does restoration of a degraded image stop and fraud review begin, so restoration does not hide tampering?
- How do you version model, prompt and schema together so an old decision can be replayed after a model upgrade?
- How is a new document type or country added to Capture: new schema, new prompts, labelled samples?
- How will lender repayment outcomes feed back into the document signals?

## Not verified

- No personal LinkedIn, GitHub or website links for the founders are given on the YC or company pages.
- YouTube launch video (https://www.youtube.com/watch?v=_z9lR5p9NMg) is linked from the YC page, but its channel and description could not be confirmed, so it is left out.
- Benchmark results are Kita's own and not independently reproduced.
- Rhea Malhotra's paper titles were not looked up.

## Sources

- [https://kita.ai/](https://kita.ai/)
- [https://kita.ai/careers](https://kita.ai/careers)
- [https://kita.ai/company](https://kita.ai/company)
- [https://kita.ai/docs](https://kita.ai/docs)
- [https://kita.ai/docs/capture](https://kita.ai/docs/capture)
- [https://kita.ai/blog](https://kita.ai/blog)
- [https://kita.ai/blog/kita-seed-round](https://kita.ai/blog/kita-seed-round)
- [https://kita.ai/blog/bank-statement-extraction-benchmark](https://kita.ai/blog/bank-statement-extraction-benchmark)
- [https://kita.ai/blog/deterministic-decisioning-llm-research](https://kita.ai/blog/deterministic-decisioning-llm-research)
- [https://kita.ai/blog/reconstructing-financial-evidence-from-degraded-documents](https://kita.ai/blog/reconstructing-financial-evidence-from-degraded-documents)
- [https://www.ycombinator.com/companies/kita](https://www.ycombinator.com/companies/kita)
- [https://www.ycombinator.com/launches/PEj-kita-turn-financial-documents-into-risk-signals-for-lenders](https://www.ycombinator.com/launches/PEj-kita-turn-financial-documents-into-risk-signals-for-lenders)
- [https://finovate.com/videos/finovatefall-2026-kita/](https://finovate.com/videos/finovatefall-2026-kita/)
