---
title: "Adentris"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "adentris"
generator: "job-garden: managed"
---

# Adentris

## At a glance

- **Website:** [https://adentris.com/](https://adentris.com/)
- **Careers:** [https://adentris.com/careers](https://adentris.com/careers)

## Overview

- **What it does:** An AI platform for healthcare revenue integrity and compliance that checks charts, claims and prior authorizations before they go out.
- **The problem:** Claims are denied because the bill and the clinical note do not match, and nobody compares them in time.
- **Customers:** Hospitals, health systems and behavioral health networks.
- **Industry:** Healthcare software
- **Location:** Reno, Nevada (HQ); team in Reno, San Francisco, Austin and remote across the US
- **Size:** 5 on its YC profile
- **Funding:** Y Combinator, Spring 2025
- **Hiring:** Roles are posted through Y Combinator; the careers page welcomes early contact from people without a matching role.
- **Products:**
  - Documentation compliance
  - Documentation co-pilot
  - Pre-bill claim review
  - Prior authorization
  - Appeals

## Important links

- **Website:** [https://adentris.com/](https://adentris.com/)
- **Careers:** [https://adentris.com/careers](https://adentris.com/careers)
- **Product:** [https://adentris.com/solutions/pre-bill-claim-review](https://adentris.com/solutions/pre-bill-claim-review)
- **Contact:** [https://adentris.com/contacts](https://adentris.com/contacts)
- **YC profile:** [https://www.ycombinator.com/companies/adentris](https://www.ycombinator.com/companies/adentris)

## People

- [Dmitry Karpov](people/dmitry-karpov) — Founder and CEO: His YC bio names him founder of WorkDone, which finds mistakes in medical documentation.
- [Alex Odin](people/alex-odin) — Founder and CTO: Three-time founder; previously led AI at ManyChat.
- [Sergey Yudovskiy](people/sergey-yudovskiy) — Founder and CPO: Two-time YC founder; previously led ElectroNeek.

## Engineering and product

### What the company documents

- Pre-bill review compares each claim line with the signed note, payer policy and coding rules, and quotes the evidence for each finding. ([source](https://adentris.com/solutions/pre-bill-claim-review))
- Questions only the clinician can answer hold the claim; it is checked again when the note changes. ([source](https://adentris.com/solutions/pre-bill-claim-review))
- Agents read EHR and payer interfaces directly, with no API integration required. ([source](https://www.ycombinator.com/companies/adentris))

### Concepts behind the product

- **E/M levels and modifiers:** The coding terms behind most findings.
- **NCCI edits:** Rules on which services can be billed together.

### Hard problems worth understanding

- Detecting that a note changed
- Keeping coding rules current per payer

### Engineering assumptions (inferred, not confirmed by the company)

- Working through the EHR interface probably means browser automation that must survive screen changes.

## Learning resources

- [Pre-bill claim review](https://adentris.com/solutions/pre-bill-claim-review) (docs): The clearest description of the workflow, with a 42-claim example.
- [Adentris resources](https://adentris.com/resources) (article): Company writing on revenue integrity and compliance.

## Practical projects

### Intermediate: Claim against note checker

- **Build:** Compare synthetic claims with synthetic notes using a few explicit rules, hold unclear ones and re-run when the note changes.
- **You would learn:** Rule engines, state machines, evidence links
- **Why it relates:** Their hold and re-check flow

## Questions worth discussing

- How does the system notice that a signed note has changed?
- Which checks are fixed rules and which use a model?
- What happens when a coder disagrees with a finding?

## Not verified

- Whether the team hires outside the United States

## Sources

- [https://adentris.com/](https://adentris.com/)
- [https://adentris.com/careers](https://adentris.com/careers)
- [https://adentris.com/solutions/pre-bill-claim-review](https://adentris.com/solutions/pre-bill-claim-review)
- [https://www.ycombinator.com/companies/adentris](https://www.ycombinator.com/companies/adentris)
