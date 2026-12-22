---
title: "Alder"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "alder"
generator: "job-garden: managed"
---

# Alder

## At a glance

- **Website:** [https://meetalder.com/](https://meetalder.com/)

## Overview

- **What it does:** An AI employee for accounts receivable that follows invoices until they are paid.
- **The problem:** Business invoices sit in portals, disputes and shared inboxes that small finance teams cannot chase.
- **Customers:** Finance teams at companies selling to enterprises
- **Industry:** Finance software
- **Location:** San Francisco, USA
- **Funding:** Y Combinator, Fall 2025
- **Products:**
  - Portal submission
  - Collections
  - Cash application
  - Disputes

## Important links

- **Website:** [https://meetalder.com/](https://meetalder.com/)
- **Documentation:** [https://meetalder.com/docs](https://meetalder.com/docs)
- **Blog:** [https://meetalder.com/blog](https://meetalder.com/blog)
- **YC profile:** [https://www.ycombinator.com/companies/alder](https://www.ycombinator.com/companies/alder)

## People

- [Tejas Agarwal](people/tejas-agarwal) — CEO and founder: Built payment processing, fraud detection and financial operations systems.

## Engineering and product

### What the company documents

- In shadow mode nothing reaches a customer, and drafts are compared with what the team sent. ([source](https://meetalder.com/docs/control/shadow-mode))
- Credits, refunds, write-offs and bank-detail changes always go to a person. ([source](https://meetalder.com/docs/control/approvals))
- Actions are kept in an append-only audit log. ([source](https://meetalder.com/docs/security/audit-trail))

### Concepts behind the product

- **Graduated autonomy:** Each kind of action can be off, drafted or automatic.
- **Cash application:** One payment can cover many invoices.

### Hard problems worth understanding

- Supplier portals that change
- Payments that do not match
- Earning permission to act alone

### Engineering assumptions (inferred, not confirmed by the company)

- Portal work probably combines browser automation with stored sessions.

## Learning resources

- [Shadow mode](https://meetalder.com/docs/control/shadow-mode) (docs): How trust is built before going live
- [Approvals and autonomy](https://meetalder.com/docs/control/approvals) (docs): Permissions for each action
- [Connections](https://meetalder.com/docs/connections/overview) (docs): Which systems are read, and how

## Practical projects

### Intermediate: Payment matcher

- **Build:** Match payments to invoices, including one payment for several invoices, and explain each match.
- **You would learn:** Matching with exceptions
- **Why it relates:** Cash application is one of their products

## Questions worth discussing

- Do rejection reasons change account rules or only the next draft?
- When does a team usually leave shadow mode?
- Which billing systems are asked for next?
- How are portal changes noticed?

## Not verified

- Team size and funding amount were not found.

## Sources

- [https://meetalder.com/](https://meetalder.com/)
- [https://meetalder.com/docs](https://meetalder.com/docs)
- [https://meetalder.com/blog](https://meetalder.com/blog)
- [https://www.ycombinator.com/companies/alder](https://www.ycombinator.com/companies/alder)
- [https://meetalder.com/docs/control/shadow-mode](https://meetalder.com/docs/control/shadow-mode)
- [https://meetalder.com/docs/control/approvals](https://meetalder.com/docs/control/approvals)
- [https://meetalder.com/docs/connections/overview](https://meetalder.com/docs/connections/overview)
