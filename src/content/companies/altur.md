---
title: "Altur"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "altur"
generator: "job-garden: managed"
---

# Altur

## At a glance

- **Website:** [https://altur.io/](https://altur.io/)
- **Careers:** [https://altur.io/en/careers](https://altur.io/en/careers)

## Overview

- **What it does:** Voice and WhatsApp AI agents that run debt collection and sales calls for financial institutions.
- **The problem:** Collections teams are call centers that are costly to scale; Altur replaces the calling, follow-up and negotiation with agents.
- **Customers:** Financial institutions in Latin America; R2 is a published case study
- **Industry:** Fintech, debt collection
- **Location:** Mexico City, Mexico
- **Size:** about 9 people (YC directory)
- **Funding:** Y Combinator, Summer 2025
- **Hiring:** Lists a remote sales role and invites others to write
- **Products:**
  - Voice agents
  - WhatsApp agents
  - Campaigns
  - API and webhooks

## Important links

- **Website:** [https://altur.io/](https://altur.io/)
- **Careers:** [https://altur.io/en/careers](https://altur.io/en/careers)
- **Documentation:** [https://docs.altur.io/en/api-reference/introduction](https://docs.altur.io/en/api-reference/introduction)
- **Blog:** [https://altur.io/en/blog](https://altur.io/en/blog)
- **YC profile:** [https://www.ycombinator.com/companies/altur](https://www.ycombinator.com/companies/altur)

## People

- [Luis Olave](people/luis-olave) — Founder/CEO: Writes the company blog, including the R2 case study.
- [Pedro Fernández](people/pedro-fern-ndez) — Founder/CTO: Technical co-founder.

## Engineering and product

### What the company documents

- The API docs say Python and JavaScript SDK packages are not available at this time. ([source](https://docs.altur.io/en/api-reference/introduction))
- Webhooks report call ends, transfers and campaign status changes. ([source](https://docs.altur.io/llms.txt))
- Agents can schedule follow-up calls or WhatsApp messages inside allowed hours and days, with a retry limit. ([source](https://docs.altur.io/en/documentation/agents/follow-ups))

### Concepts behind the product

- **Idempotency:** A repeated start-call request would ring a real person twice.
- **Real-time voice pipelines:** The careers page names them among the hard problems.

### Hard problems worth understanding

- Real-time voice at scale
- Contact rules that differ by country
- Keeping one conversation coherent across calls and WhatsApp

### Engineering assumptions (inferred, not confirmed by the company)

- Call placement probably needs protection against duplicate requests.

## Learning resources

- [API overview](https://docs.altur.io/en/api-reference/introduction) (docs): What the public API covers and what it does not
- [Follow-ups](https://docs.altur.io/en/documentation/agents/follow-ups) (docs): How an agent decides to call again
- [How R2 cut collections costs](https://altur.io/en/blog/how-r2-cut-collections-costs-70-percent) (article): The main customer story, with numbers

## Practical projects

### Intermediate: Generated API client with safe retries

- **Build:** Generate a JavaScript client from the public OpenAPI file, then hand-write retries for the read endpoints only.
- **You would learn:** Code generation from OpenAPI, and which requests may be repeated
- **Why it relates:** The docs state that no SDK exists yet

## Questions worth discussing

- Which API endpoints do customers call most?
- How is a duplicate call to the same person prevented?
- How do contact rules differ between the countries served?
- What does an agent carry over from a call into WhatsApp?

## Not verified

- Team size comes from the YC directory and may be out of date.

## Sources

- [https://altur.io/](https://altur.io/)
- [https://altur.io/en/careers](https://altur.io/en/careers)
- [https://docs.altur.io/en/api-reference/introduction](https://docs.altur.io/en/api-reference/introduction)
- [https://altur.io/en/blog](https://altur.io/en/blog)
- [https://www.ycombinator.com/companies/altur](https://www.ycombinator.com/companies/altur)
- [https://docs.altur.io/en/documentation/agents/follow-ups](https://docs.altur.io/en/documentation/agents/follow-ups)
- [https://altur.io/en/blog/how-r2-cut-collections-costs-70-percent](https://altur.io/en/blog/how-r2-cut-collections-costs-70-percent)
