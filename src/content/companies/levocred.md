---
title: "Levocred"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "levocred"
generator: "job-garden: managed"
---

# Levocred

## At a glance

- **Website:** [https://levocred.com/](https://levocred.com/)

## Overview

- **What it does:** Levocred builds AI agents ('an AI workforce') for lenders. They draft investment memos from loan tapes and credit agreements, answer portfolio questions in Slack with sources, and recompute borrowing bases and compliance certificates.
- **The problem:** Credit teams keep data across 5-6 tools plus many spreadsheets; analysts spend their time copying data and rebuilding models, and compliance work such as borrowing-base certificates takes hours of Excel, so facilities are drawn less often than they could be.
- **Customers:** Credit funds, fintech lenders, credit unions and banks; named customer: Pier Asset Management (private credit).
- **Industry:** Fintech / private credit operations and lending software
- **Location:** San Francisco Bay Area
- **Size:** Team size: 2 (YC company page)
- **Funding:** Backed by Y Combinator (Summer 2026 batch). No round amount is published.
- **Hiring:** No open roles listed on the YC page; no careers page found.
- **Products:**
  - Underwrite: drafts investment committee memos from a loan tape and credit agreement, every figure cited
  - Monitor: answers questions about the loan book in Slack with sources, updates valuations
  - Report: recomputes and tests compliance certificates and borrowing bases; covenant and LP reporting
  - Levo: a 'forward-deployed AI engineer' that builds customer-requested features

## Important links

- **Website:** [https://levocred.com/](https://levocred.com/)
- **YC profile:** [https://www.ycombinator.com/companies/levocred-ai](https://www.ycombinator.com/companies/levocred-ai)
- **Product:** [https://app.levocred.com/trynow](https://app.levocred.com/trynow)
- **Demo:** [https://youtu.be/OU_G096YPzo](https://youtu.be/OU_G096YPzo)
- **LinkedIn:** [https://www.linkedin.com/company/levocred-ai/](https://www.linkedin.com/company/levocred-ai/)

## People

- [Mohit Gupta](people/mohit-gupta) — Co-founder & CEO: Was employee #1 at a credit fund that grew from $10M to $1B AUM, where he managed a $200M book from age 23. Earlier worked at Morgan Stanley and Microsoft. Studied Computer Science at IIT Bombay and Finance at UC Berkeley (Haas).
- [Saksham Gupta](people/saksham-gupta) — Co-founder & CTO: Was a founding engineer at a credit fund, where he built and scaled its trading and data infrastructure as AUM grew from $150M to over $1B. Earlier at Samsung R&D Institute India. Studied Electrical Engineering at IIT Kanpur.

## Engineering and product

### What the company documents

- Answers and memos cite the source file and line; agents read customer data but never write to it; people review outputs before reporting; each client's data is isolated. ([source](https://levocred.com/case-studies/pieram))
- Borrowers email reporting packages to a Levocred address; the system matches them to the facility, reads attachments, re-derives eligibility rules and covenants from the raw tape, asks clarifying questions on conflicts and replies with a verified borrowing base. ([source](https://levocred.com/case-studies/pieram))
- The inbox has processed 411 spreadsheets and 161 PDFs across 302 formats; new tapes are screened against the firm's history (e.g. overlap with delinquent accounts). ([source](https://levocred.com/case-studies/pieram))
- Works through Slack, email and a web app; connects to loan tapes, credit agreements, servicer reports and bank feeds, and reasons over documents rather than hand-coded rules. ([source](https://www.ycombinator.com/launches/SZ8-levocred-ai-platform-for-credit-funds-fintechs-and-banks))
- Borrowing-base demo: a 4,182-row tape, 12 eligibility tests, a 10% obligor concentration cap and an 85% advance rate checked against a cited agreement section. ([source](https://levocred.com/))

### Concepts behind the product

- **Borrowing base and eligibility:** The core calculation behind warehouse facility draws and compliance certificates.
- **Loan tapes:** Row-per-loan spreadsheets are the main input and vary wildly by originator.
- **Covenants in credit agreements:** Rules (concentration caps, advance rates) live in legal text and must be turned into tests.
- **Retrieval with citations:** Slack answers and memos must point to the exact file and line.
- **Data lineage and audit trails:** Lenders and auditors must trace every reported figure back to its source.

### Hard problems worth understanding

- Parsing inconsistent spreadsheets and PDFs into a reliable schema without silent errors.
- Turning credit-agreement language into executable eligibility and covenant tests, and catching amendments and waivers.
- Guaranteeing numeric exactness when LLMs are involved.
- Keeping client data isolated while letting one engine serve consumer, fintech, litigation finance and MCA workflows.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely computes figures deterministically (code or SQL over the parsed tape) and uses the LLM for reading agreements and planning, since every number must tie exactly to the tape.
- Likely normalizes many tape layouts into one internal loan schema, given 302 formats seen at one customer.
- Likely keeps a per-customer store of past tapes and exceptions to support history screening and Slack questions.

## Learning resources

- [Introducing Levocred AI (YC S26)](https://youtu.be/OU_G096YPzo) (video): The company's own product demo
- [Levocred launch post on YC](https://www.ycombinator.com/launches/SZ8-levocred-ai-platform-for-credit-funds-fintechs-and-banks) (interview): Founders' account of the problem and how the product works
- [Pier Asset Management case study](https://levocred.com/case-studies/pieram) (article): Most concrete public detail: inbox flow, citations, controls, metrics
- [Asset-Based Lending, OCC Comptroller's Handbook](https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/asset-based-lending/index-asset-based-lending.html) (docs): Regulator's guide to asset-based lending risks and controls, the domain behind borrowing bases
- [Introducing Contextual Retrieval (Anthropic)](https://www.anthropic.com/news/contextual-retrieval) (article): A measured technique for retrieval over long documents like credit agreements

## Practical projects

### Intermediate: Borrowing-base calculator from a loan tape

- **Build:** Generate a synthetic loan tape, write eligibility rules (days past due, concentration cap, advance rate) as config, and output a certificate where every excluded dollar links to the rows and rule that removed it.
- **You would learn:** Rule engines, data lineage, exact arithmetic over messy data
- **Why it relates:** Mirrors their Report workflow and borrowing-base demo

### Advanced: Cited Q&A bot over a loan book

- **Build:** A Slack bot that answers questions about a tape plus a credit agreement, computing numbers with SQL and quoting the agreement section it relied on. Add an eval set of questions with known answers.
- **You would learn:** Tool-using agents, text-to-SQL, citation and eval design
- **Why it relates:** Matches their Monitor workflow in Slack with sources

## Questions worth discussing

- When a new originator sends a tape in an unseen layout, how is the column mapping decided and verified?
- Which parts of a borrowing base are computed by code and which by the model, and how do you test the split?
- How do you represent credit-agreement terms so amendments and waivers update the eligibility tests?
- How does citation to file and line work for figures derived from many rows?
- What does Levo, the forward-deployed AI engineer, change on its own, and what needs review before it ships?

## Not verified

- Funding amount beyond YC backing not found
- '$1Bn+ runs through Levocred' and case-study metrics are self-reported
- Logos on the homepage (Morgan Stanley, Microsoft, Samsung Research, Edge Focus) describe team experience, not confirmed customers
- Credit fund named in founder bios is inferred as Edge Focus from YC 'prior companies'; bios do not name it
- No careers page, engineering blog, GitHub or personal sites found
- Mohit Gupta's Morgan Stanley role and years not stated

## Sources

- [https://levocred.com/](https://levocred.com/)
- [https://levocred.com/case-studies/pieram](https://levocred.com/case-studies/pieram)
- [https://www.ycombinator.com/companies/levocred-ai](https://www.ycombinator.com/companies/levocred-ai)
- [https://www.ycombinator.com/launches/SZ8-levocred-ai-platform-for-credit-funds-fintechs-and-banks](https://www.ycombinator.com/launches/SZ8-levocred-ai-platform-for-credit-funds-fintechs-and-banks)
- [https://www.ycombinator.com/founders/3179062-mohit-gupta](https://www.ycombinator.com/founders/3179062-mohit-gupta)
- [https://www.ycombinator.com/founders/1978755-saksham-gupta](https://www.ycombinator.com/founders/1978755-saksham-gupta)
- [https://youtu.be/OU_G096YPzo](https://youtu.be/OU_G096YPzo)
- [https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/asset-based-lending/index-asset-based-lending.html](https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/asset-based-lending/index-asset-based-lending.html)
- [https://www.anthropic.com/news/contextual-retrieval](https://www.anthropic.com/news/contextual-retrieval)
