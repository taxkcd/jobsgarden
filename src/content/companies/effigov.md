---
title: "EffiGov"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "effigov"
generator: "job-garden: managed"
---

# EffiGov

## At a glance

- **Website:** [https://effigov.com/](https://effigov.com/)
- **Careers:** [https://effigov.com/careers](https://effigov.com/careers)

## Overview

- **What it does:** AI phone agents for local government: one agent per department, sharing context with each other and with staff.
- **The problem:** City departments spend their day answering the same calls, and residents cannot reach them after hours.
- **Customers:** Cities, counties and special districts, including Sumter County and Weston in Florida.
- **Industry:** Government technology
- **Location:** San Francisco
- **Size:** 3 on its YC profile
- **Funding:** Y Combinator, Summer 2025
- **Hiring:** Founding Engineer in San Francisco; the careers page also asks for notes from people with no matching role.
- **Products:**
  - Voice agents per department
  - Call oversight and continuous QA
  - Permit and inspection calls
  - On-call crew dispatch

## Important links

- **Website:** [https://effigov.com/](https://effigov.com/)
- **Careers:** [https://effigov.com/careers](https://effigov.com/careers)
- **Blog:** [https://effigov.com/blog](https://effigov.com/blog)
- **Product:** [https://effigov.com/solutions/permit-status-calls](https://effigov.com/solutions/permit-status-calls)
- **YC profile:** [https://www.ycombinator.com/companies/effigov](https://www.ycombinator.com/companies/effigov)

## People

- [Aubteen Pour-Biazar](people/aubteen-pour-biazar) — Founder and CEO: Formerly worked at the White House and in city government.
- [Aden Clemente](people/aden-clemente) — Founder and CTO: Previously built an enterprise AI agents product at Atlassian; studied computer science at Duke.

## Engineering and product

### What the company documents

- Permit status, fees and inspection results are read live from Accela, Tyler EnerGov or CitizenServe during the call. ([source](https://effigov.com/solutions/permit-status-calls))
- In Sumter County's building department, 52% of about 10,000 calls were about inspection scheduling and status. ([source](https://effigov.com/solutions/permit-status-calls))
- Every completed call is audited automatically, and a live process can step in during a call. ([source](https://effigov.com/platform/oversight))

### Concepts behind the product

- **Voice agent latency:** Replies must come in under a second.
- **311 and permit systems:** The government software the agents read and write.

### Hard problems worth understanding

- Address matching against parcels
- Integrating old government software

### Engineering assumptions (inferred, not confirmed by the company)

- Each city's permit system is probably configured differently, so part of every launch is mapping fields.

## Learning resources

- [Permit status and inspection calls](https://effigov.com/solutions/permit-status-calls) (docs): The call flow step by step.
- [Call oversight](https://effigov.com/platform/oversight) (docs): How calls are checked.
- [Sumter County case study](https://effigov.com/case-studies/sumter-county) (article): Results in the largest published deployment.

## Practical projects

### Beginner: Inspection result notifier

- **Build:** Watch a mock permit record and send one message when an inspection result is posted.
- **You would learn:** Polling, change detection, idempotent messages
- **Why it relates:** Their most common call type

## Questions worth discussing

- What differs most between two cities on the same permit system?
- What does the live oversight process do when it finds an error mid-call?
- Which calls should never be handled by an agent?

## Not verified

- Whether contractors can already subscribe to inspection results

## Sources

- [https://effigov.com/](https://effigov.com/)
- [https://effigov.com/careers](https://effigov.com/careers)
- [https://effigov.com/solutions/permit-status-calls](https://effigov.com/solutions/permit-status-calls)
- [https://effigov.com/platform/oversight](https://effigov.com/platform/oversight)
- [https://www.ycombinator.com/companies/effigov](https://www.ycombinator.com/companies/effigov)
