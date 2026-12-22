---
title: "FlowManual"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "flowmanual"
generator: "job-garden: managed"
---

# FlowManual

## At a glance

- **Website:** [https://flowmanual.com/](https://flowmanual.com/)

## Overview

- **What it does:** Estimating, takeoff and document-review software for construction contractors, with a chat called Flow.
- **The problem:** Estimators count symbols, read contracts and price jobs by hand from large drawing sets.
- **Customers:** General and trade contractors
- **Industry:** Construction software
- **Location:** San Francisco, USA
- **Size:** 2 founders listed (YC directory)
- **Funding:** Y Combinator, Summer 2026
- **Products:**
  - Flow chat
  - Takeoff
  - Contract review
  - Invoice check

## Important links

- **Website:** [https://flowmanual.com/](https://flowmanual.com/)
- **Product:** [https://flowmanual.com/changelog](https://flowmanual.com/changelog)
- **YC profile:** [https://www.ycombinator.com/companies/flowmanual](https://www.ycombinator.com/companies/flowmanual)

## People

- [David Shijoon Bae](people/david-shijoon-bae) — Founder/CEO: Co-founder.
- [Michael Lin](people/michael-lin) — Founder/CTO: Technical co-founder.

## Engineering and product

### What the company documents

- A roofing takeoff was added on October 19, 2026: areas, eaves, ridges, hips, valleys, pitch, squares, waste, a materials list and a Roof report PDF. ([source](https://flowmanual.com/changelog))
- Totals stay blank when rows are unpriced instead of showing zero. ([source](https://flowmanual.com/changelog))
- Customer data trains their models only when the customer opts in. ([source](https://flowmanual.com/security))

### Concepts behind the product

- **Takeoff:** Counting and measuring items from drawings is the core task.
- **Provenance:** Each counted item is pinned to the sheet it came from.

### Hard problems worth understanding

- Rotated and scanned sheets
- Saying when only part of a document was read
- Different rules for each trade

### Engineering assumptions (inferred, not confirmed by the company)

- Symbol counting likely mixes a vision model with rules and human review.

## Learning resources

- [Changelog](https://flowmanual.com/changelog) (docs): The clearest record of what was hard and what they fixed
- [Security page](https://flowmanual.com/security) (docs): How documents and training permission are handled
- [Home page walkthrough](https://flowmanual.com/) (article): Shows the contract read and invoice check

## Practical projects

### Beginner: Roof squares calculator

- **Build:** Take roof areas and a pitch and return true area, squares and waste.
- **You would learn:** Pitch factors and roofing units
- **Why it relates:** It is the arithmetic behind a roofing takeoff

## Questions worth discussing

- What accuracy is needed before an estimator trusts a count?
- How does each trade get its own rules?
- Does the product follow a job after the estimate?
- How are partly read documents detected?

## Not verified

- Customer numbers were not found.

## Sources

- [https://flowmanual.com/](https://flowmanual.com/)
- [https://flowmanual.com/changelog](https://flowmanual.com/changelog)
- [https://www.ycombinator.com/companies/flowmanual](https://www.ycombinator.com/companies/flowmanual)
- [https://flowmanual.com/security](https://flowmanual.com/security)
