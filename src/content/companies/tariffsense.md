---
title: "TariffSense"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "tariffsense"
generator: "job-garden: managed"
---

# TariffSense

## At a glance

- **Website:** [https://tariff-sense.com/](https://tariff-sense.com/)

## Overview

- **What it does:** Customs compliance software that checks import entries line by line.
- **The problem:** Tariffs change often and most import teams can review only a sample of entries.
- **Customers:** Importers, customs brokers and forwarders in the US and Canada
- **Industry:** Trade compliance
- **Location:** Canada
- **Funding:** Antler portfolio company
- **Hiring:** Invites people in trade, tech or operations to write
- **Products:**
  - Entry audit
  - Classification
  - Duty calculator
  - API and MCP server

## Important links

- **Website:** [https://tariff-sense.com/](https://tariff-sense.com/)
- **Product:** [https://tariff-sense.com/platform](https://tariff-sense.com/platform)

## Engineering and product

### What the company documents

- Each rate is stored with the dates it applied, so old entries are judged by the rules of their day. ([source](https://tariff-sense.com/platform))
- Tariff notices are captured within hours and tested rules ship within a day. ([source](https://tariff-sense.com/platform))
- AI reads the documents, with deterministic checks where precision matters. ([source](https://tariff-sense.com/platform))

### Concepts behind the product

- **Effective dating:** The same product has a different duty on different days.
- **Duty stacking:** Several measures can apply to or exclude one line.

### Hard problems worth understanding

- Retroactive corrections
- New document layouts
- Explaining every finding

### Engineering assumptions (inferred, not confirmed by the company)

- Rules are probably kept as dated records that a deterministic engine evaluates.

## Learning resources

- [Platform page](https://tariff-sense.com/platform) (docs): Reading documents and keeping rules current
- [Audit page](https://tariff-sense.com/audit) (docs): Every check made on an entry line
- [Duty calculator](https://tariff-sense.com/duty-calculator) (docs): A free tool that shows the duty stack

## Practical projects

### Intermediate: Dated rules table

- **Build:** Store duty rates with start and end dates and calculate the duty for any past entry date.
- **You would learn:** Effective dating and corrections
- **Why it relates:** It is the core idea of the platform

## Questions worth discussing

- What happens to audited entries when a past rate is corrected?
- Who tests a new rule before it ships?
- How is a classification disagreement settled?
- Which documents are hardest to read?

## Not verified

- Founder names were not found on the pages read.

## Sources

- [https://tariff-sense.com/](https://tariff-sense.com/)
- [https://tariff-sense.com/platform](https://tariff-sense.com/platform)
- [https://tariff-sense.com/audit](https://tariff-sense.com/audit)
- [https://tariff-sense.com/duty-calculator](https://tariff-sense.com/duty-calculator)

## People found

Nobody named on the company's own pages.
