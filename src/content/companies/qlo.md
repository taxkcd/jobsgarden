---
title: "Qlo"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "qlo"
generator: "job-garden: managed"
---

# Qlo

## At a glance

- **Website:** [https://getqlo.com/](https://getqlo.com/)

## Overview

- **What it does:** Underwriting software for commercial insurance that people use from any AI app, on their own rules, rating and workflows.
- **The problem:** Underwriters spend most of their time on operational work in systems that agents cannot use.
- **Customers:** MGAs and carriers; Distinguished Programs is the published case study.
- **Industry:** Insurance technology
- **Location:** New York and Taipei on its site; San Francisco on its YC profile
- **Size:** 2 on its YC profile
- **Funding:** Y Combinator, Summer 2026
- **Hiring:** No roles found on its site.
- **Products:**
  - Submission intake and appetite check
  - Rating and quote
  - Bind and policy issuance

## Important links

- **Website:** [https://getqlo.com/](https://getqlo.com/)
- **Blog:** [https://getqlo.com/blog](https://getqlo.com/blog)
- **YC profile:** [https://www.ycombinator.com/companies/qlo](https://www.ycombinator.com/companies/qlo)

## People

- [Ryan Hu](people/ryan-hu) — Founder: Ran a product studio and built a commercial insurance marketplace; self-taught engineer from Taiwan.
- [Liv Huang](people/liv-huang) — Co-founder: Previously a cloud engineer at CuboAi; background in educational psychology.

## Engineering and product

### What the company documents

- Underwriters can create a submission, check guidelines, rate and produce a quote letter from a chat in their own AI app. ([source](https://getqlo.com/))
- Distinguished Executive Lines reports 3x weekly primary quote throughput, live since May 2026. ([source](https://getqlo.com/case-studies/distinguished-executive-lines))
- The company does not build models; it rebuilds the system underneath. ([source](https://getqlo.com/about))

### Concepts behind the product

- **MGA (managing general agent):** The typical customer: underwrites on a carrier's behalf.
- **Subjectivities and endorsements:** Terms that appear in every quote flow.

### Hard problems worth understanding

- Carrying a changed input through rating and quote
- Rules that differ per line of business

### Engineering assumptions (inferred, not confirmed by the company)

- The connection to ChatGPT and Claude is probably an MCP server over their own system of record.

## Learning resources

- [AI automation checklist for scaling your MGA](https://getqlo.com/blog/ai-automation-checklist-scaling-your-mga) (article): Names the hard cases, including a revised application after rating.
- [Distinguished Executive Lines case study](https://getqlo.com/case-studies/distinguished-executive-lines) (article): What runs in production.
- [Model Context Protocol](https://modelcontextprotocol.io) (docs): How AI apps reach outside tools.

## Practical projects

### Intermediate: Quote that knows it is stale

- **Build:** A small rating sheet where each input has a source document, and a revised document marks the quote as out of date.
- **You would learn:** Dependency tracking, provenance
- **Why it relates:** Their checklist's revised application case

## Questions worth discussing

- How does an open chat learn that a submission changed?
- Which actions need an underwriter's explicit approval?
- What takes longest when adding a line of business?

## Not verified

- How the AI app connection is built

## Sources

- [https://getqlo.com/](https://getqlo.com/)
- [https://getqlo.com/about](https://getqlo.com/about)
- [https://getqlo.com/blog/ai-automation-checklist-scaling-your-mga](https://getqlo.com/blog/ai-automation-checklist-scaling-your-mga)
- [https://getqlo.com/case-studies/distinguished-executive-lines](https://getqlo.com/case-studies/distinguished-executive-lines)
- [https://www.ycombinator.com/companies/qlo](https://www.ycombinator.com/companies/qlo)
