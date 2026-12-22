---
title: "Parsewise"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "parsewise"
generator: "job-garden: managed"
---

# Parsewise

## At a glance

- **Website:** [https://parsewise.ai/](https://parsewise.ai/)

## Overview

- **What it does:** An AI platform for commercial insurance: its assistant Navi prepares submissions, checks policies, reviews complex claims and analyses portfolios, linking each finding to its page.
- **The problem:** Risk decisions depend on long, changing document files that people can only sample.
- **Customers:** Insurers, MGAs, brokers and reinsurers; Compre is a published customer story.
- **Industry:** Insurance technology
- **Location:** London, United Kingdom
- **Size:** 5 on its YC profile; 6 people on the team page
- **Funding:** Y Combinator, Spring 2025
- **Hiring:** Founding Engineer and Forward Deployed Engineer roles in London are listed on its YC profile.
- **Products:**
  - Navi assistant
  - Workflows
  - Analytics
  - API

## Important links

- **Website:** [https://parsewise.ai/](https://parsewise.ai/)
- **Blog:** [https://parsewise.ai/blog](https://parsewise.ai/blog)
- **Product:** [https://parsewise.ai/platform/navi](https://parsewise.ai/platform/navi)
- **Contact:** [https://parsewise.ai/contact](https://parsewise.ai/contact)
- **YC profile:** [https://www.ycombinator.com/companies/parsewise](https://www.ycombinator.com/companies/parsewise)

## People

- [Maximilian Hofer](people/maximilian-hofer) — Co-founder and CEO: Former Bain consultant with a PhD in applied machine learning.
- [Greg Csegzi](people/greg-csegzi) — Co-founder and CTO: Previously at Palantir, with work in life sciences, insurance and manufacturing.
- [Nikola Bozhinov](people/nikola-bozhinov) — Founding Engineer: Author of the OfficeQA Pro V2 post.

## Engineering and product

### What the company documents

- On a complex claim Navi reads each new document against everything already on the file and shows what changed, each point linked to its page. ([source](https://parsewise.ai/solutions/claim-file-updates))
- Navi answered 73.3% of OfficeQA Pro V2 questions correctly, reported as 10 points ahead of the next best result. ([source](https://parsewise.ai/blog/officeqa-pro-v2))
- The company advises logging model versions, keeping a frozen evaluation set and tracing each value to its sentence. ([source](https://parsewise.ai/blog/risk-of-sampling))

### Concepts behind the product

- **Provenance:** Each extracted value must lead back to a page.
- **Bordereaux and delegated authority:** Core documents in the London insurance market.

### Hard problems worth understanding

- The same figure appearing in several documents with different values
- Poor scans and dense tables

### Engineering assumptions (inferred, not confirmed by the company)

- Finding what changed on a file probably relies on a stored structured record per claim, not on rereading every page each time.

## Learning resources

- [How we reached state of the art on OfficeQA Pro V2](https://parsewise.ai/blog/officeqa-pro-v2) (article): How the system reads, finds and checks figures.
- [The Risk of Sampling](https://parsewise.ai/blog/risk-of-sampling) (article): The CEO's argument for measuring whole document records.
- [What changed on the file](https://parsewise.ai/solutions/claim-file-updates) (docs): The claim review workflow.

## Practical projects

### Intermediate: Claim file change log

- **Build:** Extract dated facts from a folder of sample letters and show which values each new letter changes, with page links.
- **You would learn:** Extraction, conflict handling, provenance
- **Why it relates:** Their claim file workflow

## Questions worth discussing

- How does Navi decide that a new figure replaces an old one and not just disagrees with it?
- What does a handler do when the source page is a bad scan?
- How much of the data model is configured per customer?

## Not verified

- Current state of the London roles

## Sources

- [https://parsewise.ai/](https://parsewise.ai/)
- [https://parsewise.ai/about-us](https://parsewise.ai/about-us)
- [https://parsewise.ai/solutions/claim-file-updates](https://parsewise.ai/solutions/claim-file-updates)
- [https://parsewise.ai/blog/officeqa-pro-v2](https://parsewise.ai/blog/officeqa-pro-v2)
- [https://parsewise.ai/blog/risk-of-sampling](https://parsewise.ai/blog/risk-of-sampling)
- [https://www.ycombinator.com/companies/parsewise](https://www.ycombinator.com/companies/parsewise)
