---
title: "Vestris"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "vestris"
generator: "job-garden: managed"
---

# Vestris

## At a glance

- **Website:** [https://vestris.ai/](https://vestris.ai/)

## Overview

- **What it does:** A score for the state of a home's title, with a report that ties each finding to a recorded document.
- **The problem:** Old liens, unreleased loans and name mismatches stay unseen until a sale or refinance stalls.
- **Customers:** Homeowners, title companies and lenders.
- **Industry:** Property and title technology
- **Location:** San Francisco
- **Size:** 2 on its YC profile
- **Funding:** Y Combinator, Summer 2026
- **Hiring:** No roles found on its site.
- **Products:**
  - Vestris Score for homeowners
  - A service for title companies

## Important links

- **Website:** [https://vestris.ai/](https://vestris.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/vestris](https://www.ycombinator.com/companies/vestris)

## People

- [Joshua Tang](people/joshua-tang) — Founder: Studied computer engineering at the University of Michigan and built telemetry software for its racing team.
- [Aahil Valliani](people/aahil-valliani) — Founder: Previously founded Safe Kids AI, software for schools.

## Engineering and product

### What the company documents

- After payment the company verifies ownership, orders the title abstract and reviews every record in it, within 5 days. ([source](https://vestris.ai/))
- The score covers ownership chain, loans and liens, taxes and HOA, judgments, names and signatures, and easements. ([source](https://vestris.ai/))
- Reports tie every item found to the document it came from. ([source](https://vestris.ai/))

### Concepts behind the product

- **Title abstract:** The summary of recorded documents that the report is built on.
- **Lien release:** The missing record behind many findings.

### Hard problems worth understanding

- Matching people across spelling variants
- Reading scanned county records

### Engineering assumptions (inferred, not confirmed by the company)

- Abstracts probably arrive as scanned documents with a different layout per county.

## Learning resources

- [Vestris homepage and sample report](https://vestris.ai/) (docs): Shows the categories and how findings are worded.
- [YC launch and profile](https://www.ycombinator.com/companies/vestris) (article): Explains why lenders are taking on title risk.

## Practical projects

### Intermediate: Name matcher for deeds and loans

- **Build:** Compare names across synthetic recorded documents and explain each match or mismatch.
- **You would learn:** Entity matching, explainable scoring
- **Why it relates:** The Jon and Jonathan example in the sample report

## Questions worth discussing

- How is the score for each category decided?
- How many counties can be read without a person?
- What do title companies use the product for today?

## Not verified

- Which states are covered

## Sources

- [https://vestris.ai/](https://vestris.ai/)
- [https://www.ycombinator.com/companies/vestris](https://www.ycombinator.com/companies/vestris)
