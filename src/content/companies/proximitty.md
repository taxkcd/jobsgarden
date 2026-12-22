---
title: "Proximitty"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "proximitty"
generator: "job-garden: managed"
---

# Proximitty

## At a glance

- **Website:** [https://proximitty.ai/](https://proximitty.ai/)

## Overview

- **What it does:** AI agents for commercial lending, from document intake to loan servicing.
- **The problem:** Commercial loans need weeks of collecting, reading and checking borrower documents.
- **Customers:** Banks, credit unions and non-bank lenders in the US
- **Industry:** Commercial lending software
- **Location:** San Francisco, USA
- **Size:** 2 founders listed (YC directory)
- **Funding:** Y Combinator, Winter 2026
- **Hiring:** The company page says it is hiring engineers and lending experts
- **Products:**
  - Document portal
  - Financial spreading
  - Credit memos
  - Covenant monitoring

## Important links

- **Website:** [https://proximitty.ai/](https://proximitty.ai/)
- **Product:** [https://proximitty.ai/product](https://proximitty.ai/product)
- **Blog:** [https://proximitty.ai/blog](https://proximitty.ai/blog)
- **YC profile:** [https://www.ycombinator.com/companies/proximitty](https://www.ycombinator.com/companies/proximitty)

## People

- [Wye Yew Ho](people/wye-yew-ho) — Founder/CEO: Commercial lending background; advised banks on risk strategy.
- [Zi Zhang](people/zi-zhang) — Founder/CTO: Led security infrastructure and engineering teams.

## Engineering and product

### What the company documents

- Each agent is scoped as a separate model with documented inputs, outputs and limits. ([source](https://proximitty.ai/security))
- Browser agents work in bank systems that offer no API. ([source](https://proximitty.ai/company))
- Covenants are extracted with the section and page they came from. ([source](https://proximitty.ai/product))

### Concepts behind the product

- **Financial spreading:** Turning statements into a lender template is central.
- **Model risk management:** Banks must validate each model they use.

### Hard problems worth understanding

- Messy scans and photos
- Templates that differ by bank
- Auditable decisions

### Engineering assumptions (inferred, not confirmed by the company)

- Document period and type checks probably run before spreading begins.

## Learning resources

- [Product walkthrough](https://proximitty.ai/product) (docs): Follows one loan from intake to annual review
- [Governance page](https://proximitty.ai/security) (docs): How decisions stay with people
- [Company page](https://proximitty.ai/company) (article): Why they started, and common questions

## Practical projects

### Intermediate: Covenant checker

- **Build:** Read a ratio covenant from a short agreement, compute it from a statement and cite the page.
- **You would learn:** Extraction with sources and simple ratios
- **Why it relates:** Covenant checks are one of their product steps

## Questions worth discussing

- How does the agent detect the wrong reporting period?
- What does a reviewer see when a number is uncertain?
- How are browser agents kept working when a bank screen changes?
- How is a bank template learned?

## Not verified

- The match of each biography to a founder is inferred from the order on the page.

## Sources

- [https://proximitty.ai/](https://proximitty.ai/)
- [https://proximitty.ai/product](https://proximitty.ai/product)
- [https://proximitty.ai/blog](https://proximitty.ai/blog)
- [https://www.ycombinator.com/companies/proximitty](https://www.ycombinator.com/companies/proximitty)
- [https://proximitty.ai/security](https://proximitty.ai/security)
- [https://proximitty.ai/company](https://proximitty.ai/company)
