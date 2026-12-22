---
title: "superglue"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "superglue"
generator: "job-garden: managed"
---

# superglue

## At a glance

- **Website:** [https://superglue.ai/](https://superglue.ai/)
- **Careers:** [https://superglue.ai/careers/](https://superglue.ai/careers/)

## Overview

- **What it does:** A platform whose AI agents carry out ERP implementations for resellers and consultants.
- **The problem:** ERP projects take months of repeated manual work: discovery, mapping, migration and testing.
- **Customers:** ERP partners and consultancies; Cherry Bekaert is a published case study
- **Industry:** Enterprise software
- **Location:** Munich, Germany
- **Size:** about 6 people (YC directory)
- **Funding:** Y Combinator, Winter 2025
- **Hiring:** Founding Product Engineer in Munich; open applications welcome
- **Products:**
  - Implementation agents
  - Data migration
  - Integrations
  - CLI and MCP

## Important links

- **Website:** [https://superglue.ai/](https://superglue.ai/)
- **Careers:** [https://superglue.ai/careers/](https://superglue.ai/careers/)
- **Documentation:** [https://superglue.ai/docs/getting-started/introduction/](https://superglue.ai/docs/getting-started/introduction/)
- **Blog:** [https://superglue.ai/blog/](https://superglue.ai/blog/)
- **YC profile:** [https://www.ycombinator.com/companies/superglue](https://www.ycombinator.com/companies/superglue)

## People

- [Adina Goerres](people/adina-goerres) — Founder and CEO: Co-founder.
- [Stefan Faistenauer](people/stefan-faistenauer) — Founder and CTO: Writes most of the migration articles on the blog.

## Engineering and product

### What the company documents

- It began in 2024 as an open-source tool connecting AI agents to any API. ([source](https://superglue.ai/careers/))
- The agent lists the permissions it needs before changing records and waits; a user can switch approvals off for a session. ([source](https://superglue.ai/security/))
- Stored passwords are never sent to the AI model. ([source](https://superglue.ai/security/))

### Concepts behind the product

- **Reconciliation:** A migration is checked against the old system before go-live.
- **Scoped approval:** Permissions are named, such as creating vendors.

### Hard problems worth understanding

- Undocumented source systems
- Proving a migration is complete
- Deciding what may run unattended

### Engineering assumptions (inferred, not confirmed by the company)

- Generated connectors are probably stored as reusable tools and versioned.

## Learning resources

- [Security page](https://superglue.ai/security/) (docs): Plain answers about approvals and secrets
- [FAQ](https://superglue.ai/faq/) (docs): Scope, supported sources and failure handling
- [Product introduction](https://superglue.ai/docs/getting-started/introduction/) (docs): One day of an implementation, step by step

## Practical projects

### Intermediate: Migration with a reconciliation report

- **Build:** Move customers and invoices between two small databases and prove that the totals agree.
- **You would learn:** Mapping, idempotent loads and checks
- **Why it relates:** Reconciling its own work is their central claim

## Questions worth discussing

- What still stops for a person when approvals are off?
- How is a migration rolled back?
- How much of the product is still open source?
- How are connectors tested when an API changes?

## Not verified

- Team size comes from the YC directory.

## Sources

- [https://superglue.ai/](https://superglue.ai/)
- [https://superglue.ai/careers/](https://superglue.ai/careers/)
- [https://superglue.ai/docs/getting-started/introduction/](https://superglue.ai/docs/getting-started/introduction/)
- [https://superglue.ai/blog/](https://superglue.ai/blog/)
- [https://www.ycombinator.com/companies/superglue](https://www.ycombinator.com/companies/superglue)
- [https://superglue.ai/security/](https://superglue.ai/security/)
- [https://superglue.ai/faq/](https://superglue.ai/faq/)
