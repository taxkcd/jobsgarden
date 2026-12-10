---
title: "End Close"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "end-close"
generator: "job-garden: managed"
---

# End Close

## At a glance

- **Website:** [https://www.endclose.com/](https://www.endclose.com/)

## Overview

- **What it does:** End Close reconciles payments continuously for high-volume payments companies. A deterministic, rules-based engine does the matching, and AI agents investigate the exceptions and propose a fix for a person to approve.
- **The problem:** Payment data from banks, processors, card networks and internal ledgers rarely lines up: batched payouts, fees, FX, returns and truncated metadata leave a backlog of exceptions that ops teams investigate by hand, often relying on knowledge held by one or two people.
- **Customers:** Fintechs, marketplaces, banks and payroll companies with high payment volume; Sunbound is named on the homepage.
- **Industry:** Fintech / payment reconciliation
- **Location:** San Francisco, CA (headquarters); Irish-founded
- **Size:** YC company page lists team size 2 (two founders)
- **Funding:** $3.5M seed announced 2026-11-17; Foundation Capital largest institutional investor, with Y Combinator, Liquid 2 Ventures, Sunflower Capital and Angel Invest. Y Combinator Winter 2026 batch.
- **Hiring:** Seed announcement says they are hiring for engineering and enterprise sales roles; no careers page or YC job listing found (YC page shows 0 jobs).
- **Products:**
  - Reconciliation engine: continuous ingestion and rules-based matching (one-to-one and many-to-one), with rules back-tested against historical matches
  - Exception agents: an AI agent searches candidate matches across data streams and proposes a resolution in a case-based inbox
  - Reporting and query: SQL workspace, custom reports, ERP journal entry exports, audit packs
  - API and MCP server: push data streams and records over a REST API; query records, rules and exceptions from MCP-aware tools

## Important links

- **Website:** [https://www.endclose.com/](https://www.endclose.com/)
- **YC profile:** [https://www.ycombinator.com/companies/end-close](https://www.ycombinator.com/companies/end-close)
- **Documentation:** [https://www.endclose.com/docs](https://www.endclose.com/docs)
- **Blog:** [https://www.endclose.com/blog](https://www.endclose.com/blog)
- **LinkedIn:** [https://www.linkedin.com/company/endclose](https://www.linkedin.com/company/endclose)
- **GitHub:** [https://github.com/End-Close](https://github.com/End-Close)
- **Demo:** [https://youtu.be/5xral3GHBVs](https://youtu.be/5xral3GHBVs)

## People

- [Sean Bolton](people/sean-bolton) — Co-founder & CEO: Early hire at Modern Treasury (YC S18), where he spent six years as tech lead of payments engineering and then built and ran the reconciliation organization. YC says he helped scale it to $350B annual payments volume and $1T annual reconciliation volume at 99.995% automation. Built ACH and wire origination systems and was a primary maintainer of the LedgerSync Ruby library.
- [David Newell](people/david-newell) — Co-founder & CTO: Led the error tracking product team at PostHog (YC W20). Previously founded Unflow (YC S19) and worked as a product engineer at Intercom and Basecamp. Graduate of the National University of Ireland, Galway.

## Engineering and product

### What the company documents

- Matching uses a deterministic, rules-based engine so each match can be audited; AI agents work on exceptions, resolve routine ones and send the rest to finance with a suggested fix. ([source](https://www.endclose.com/blog/end-close-announces-3.5-million-seed-round))
- Core API objects are data streams and records; reconciliations pair sets of streams; rules match one-to-one or many-to-one; unmatched records past their overdue date become exceptions. ([source](https://www.endclose.com/docs))
- Ingestion from SFTP bank feeds, processor reports (including PDFs), card networks, warehouse exports, APIs, and browser agents that export files where no API exists. ([source](https://www.endclose.com/))
- Matching rules are AI-managed and back-tested against historical matches before use. ([source](https://www.endclose.com/))
- Shipped an MCP server (Apr 2026) and an ad-hoc SQL workspace where records expose a data_stream virtual column for cross-source joins (May 2026). ([source](https://www.endclose.com/changelog))
- The founder argues rules-based matching with an audit trail beats LLM-based matching, and that clean data pipelines are the hard engineering problem. ([source](https://www.endclose.com/blog/falsehoods-engineers-believe-about-payment-reconciliation))
- SOC 2 Type 1 and Type 2 reports issued; controls monitored via Vanta. ([source](https://www.endclose.com/security))

### Concepts behind the product

- **Double-entry accounting:** Reconciliation outputs are ERP journal entries; debits and credits must balance.
- **Many-to-one matching / subset sum:** Batched payouts combine hundreds of payments into one deposit that must be split back.
- **Payment rails and finality (ACH returns, card disputes):** A 'succeeded' payment can reverse up to 60 days (ACH) or longer (disputes) later.
- **Human-in-the-loop agents:** Agents propose fixes on exceptions; people approve, with every decision logged.
- **Back-testing rules:** A new matching rule is checked against historical matches before it changes live results.

### Hard problems worth understanding

- Matching without a shared ID across systems, when bank descriptions change and ACH metadata is truncated.
- Splitting batched deposits into component payments when fees, FX and refunds make amounts differ.
- Keeping an auditable trail when an AI agent proposes a resolution.
- Maintaining connectors as banks and processors change file formats.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely normalises each source into a common record schema before matching, since rules span banks, processors and ledgers with different formats.
- Likely needs idempotent, replayable ingestion because webhooks can arrive duplicated or out of order and bank files are re-sent.
- Many-to-one matching of batched payouts probably needs bounded subset-sum search with heuristics, since the general problem is combinatorial.

## Learning resources

- [Falsehoods engineers believe about payment reconciliation](https://www.endclose.com/blog/falsehoods-engineers-believe-about-payment-reconciliation) (article): The CEO's catalogue of the data problems the product exists to handle.
- [The hidden risk of manual reconciliation](https://www.endclose.com/blog/hidden-risk-of-manual-reconciliation) (article): Explains why recon judgment must be documented and turned into rules.
- [End Close Launch (demo video)](https://youtu.be/5xral3GHBVs) (video): Short product demo from the YC launch.
- [End Close API documentation](https://www.endclose.com/docs) (docs): Shows the data model: streams, records, reconciliations, rules, exceptions.
- [LedgerSync (archived Ruby library)](https://github.com/LedgerSync/ledger_sync) (code): ERP sync library the CEO maintained at Modern Treasury; shows the integration problem.
- [Accounting for Developers, Part I](https://www.moderntreasury.com/journal/accounting-for-developers-part-i) (article): Double-entry primer for engineers building money systems.

## Practical projects

### Beginner: Bank-to-ledger matcher

- **Build:** Load a bank CSV and an internal ledger CSV and match them with deterministic rules (amount, date window, reference). Output matched pairs and a list of exceptions with reasons.
- **You would learn:** Rule ordering, date tolerances, false matches on identical amounts.
- **Why it relates:** The rules-based core of End Close's matching.

### Intermediate: Batched payout splitter

- **Build:** Given payouts and individual charges minus fees, find which charges make up each deposit using bounded subset-sum search. Report ambiguous cases instead of guessing.
- **You would learn:** Combinatorial matching, pruning, handling multiple valid answers.
- **Why it relates:** Many-to-one matching of processor payouts to bank deposits.

### Advanced: Exception agent with approval log

- **Build:** For each unmatched record, have an LLM agent search candidates via tools and propose a match with an explanation; a person approves or rejects, and every step is logged. Measure precision on a labelled set.
- **You would learn:** Tool-using agents, audit trails, evaluating agent proposals.
- **Why it relates:** End Close's agents on exceptions with human approval.

## Questions worth discussing

- How do the agents decide when a proposed fix is confident enough to apply without review, and how is that threshold audited?
- When rules are back-tested against historical matches, how do you handle history that was itself matched wrongly?
- How do you bound the search when splitting a batched deposit with many candidate payments?
- What does a browser agent that exports bank files need in order to be reliable enough for daily runs?
- How do you turn a recon lead's written process, like the ten-page document, into rules versus agent instructions?

## Not verified

- No careers page found (endclose.com/careers returns 404); specific engineering role titles not found.
- Team size beyond the YC listing of 2 not stated.
- No podcast or talk by either founder found.
- David Newell GitHub or personal site not found.

## Sources

- [https://www.endclose.com/](https://www.endclose.com/)
- [https://www.endclose.com/about-us](https://www.endclose.com/about-us)
- [https://www.endclose.com/docs](https://www.endclose.com/docs)
- [https://www.endclose.com/changelog](https://www.endclose.com/changelog)
- [https://www.endclose.com/security](https://www.endclose.com/security)
- [https://www.endclose.com/blog/end-close-announces-3.5-million-seed-round](https://www.endclose.com/blog/end-close-announces-3.5-million-seed-round)
- [https://www.endclose.com/blog/hidden-risk-of-manual-reconciliation](https://www.endclose.com/blog/hidden-risk-of-manual-reconciliation)
- [https://www.endclose.com/blog/falsehoods-engineers-believe-about-payment-reconciliation](https://www.endclose.com/blog/falsehoods-engineers-believe-about-payment-reconciliation)
- [https://www.ycombinator.com/companies/end-close](https://www.ycombinator.com/companies/end-close)
- [https://www.ycombinator.com/launches/PYm-end-close-solving-payments-reconciliation-with-ai-agents](https://www.ycombinator.com/launches/PYm-end-close-solving-payments-reconciliation-with-ai-agents)
- [https://www.ycombinator.com/founders/348419-sean-bolton](https://www.ycombinator.com/founders/348419-sean-bolton)
- [https://www.ycombinator.com/founders/85503-david-newell](https://www.ycombinator.com/founders/85503-david-newell)
- [https://www.irishtimes.com/business/2026/11/17/irish-founded-end-close-raises-35m-in-seed-capital/](https://www.irishtimes.com/business/2026/11/17/irish-founded-end-close-raises-35m-in-seed-capital/)
- [https://github.com/SeanBolt](https://github.com/SeanBolt)
- [https://github.com/LedgerSync/ledger_sync](https://github.com/LedgerSync/ledger_sync)
- [https://www.moderntreasury.com/journal/accounting-for-developers-part-i](https://www.moderntreasury.com/journal/accounting-for-developers-part-i)
- [https://youtu.be/5xral3GHBVs](https://youtu.be/5xral3GHBVs)
