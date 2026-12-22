---
title: "Alter"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "alter"
generator: "job-garden: managed"
---

# Alter

## At a glance

- **Website:** [https://alterauth.com/](https://alterauth.com/)

## Overview

- **What it does:** A permissioned proxy for AI agents: it keeps the credentials, checks each call against policy, can wait for human approval and records everything.
- **The problem:** Agents act with borrowed, over-scoped keys, and afterwards nobody can say which agent did what for whom.
- **Customers:** Platform and security teams building agents for employees or customers.
- **Industry:** Security, identity for AI agents
- **Location:** New York City
- **Size:** 2 on its YC profile
- **Funding:** Y Combinator, Summer 2025
- **Hiring:** No open roles found on the company page.
- **Products:**
  - Credential vault
  - Policy engine
  - Agent identity
  - Approvals
  - Alter Connect

## Important links

- **Website:** [https://alterauth.com/](https://alterauth.com/)
- **Documentation:** [https://docs.alterauth.com](https://docs.alterauth.com)
- **Blog:** [https://alterauth.com/blog](https://alterauth.com/blog)
- **Contact:** [https://alterauth.com/company](https://alterauth.com/company)
- **YC profile:** [https://www.ycombinator.com/companies/alter](https://www.ycombinator.com/companies/alter)

## People

- [Srikar Dandamuraju](people/srikar-dandamuraju) — Co-founder and CEO: Former platform lead at Goldman Sachs; earlier a software engineer at Addepar.
- [Kevan Dodhia](people/kevan-dodhia) — Co-founder and CTO: Previously technical co-founder of Compute.ai, which built a SQL compute engine.

## Engineering and product

### What the company documents

- Each call runs with the access of the person who asked, taken from their sign-in and not the prompt. ([source](https://alterauth.com/))
- Policy can read path, query, headers and body on calls routed through Alter. ([source](https://alterauth.com/))
- The catalog covers 130+ providers and 26,000+ operations. ([source](https://alterauth.com/))

### Concepts behind the product

- **Delegated access (OAuth on behalf of a user):** The basis of one agent serving many people.
- **Default deny policy:** How calls are bounded.

### Hard problems worth understanding

- Low added latency on every call
- Keeping a large operation catalog accurate

### Engineering assumptions (inferred, not confirmed by the company)

- Record-level rules probably need data from the customer's own systems, which a proxy does not hold.

## Learning resources

- [Multi-user MCP server](https://alterauth.com/blog/multi-user-mcp-server/) (article): The case of one server acting for many people.
- [MCP server authentication](https://alterauth.com/blog/mcp-server-authentication/) (article): Background on how clients sign in.
- [Alter quickstart](https://docs.alterauth.com/quickstart) (docs): The first governed call.

## Practical projects

### Intermediate: Per-user tool proxy

- **Build:** Put a small proxy before one API that picks the caller's own token, applies two rules and logs denials.
- **You would learn:** Delegation, policy checks, audit
- **Why it relates:** The core of the product

## Questions worth discussing

- How do customers express rules that depend on their own records?
- What happens to an agent while an approval is pending?
- How is the operation catalog reviewed when a provider changes its API?

## Not verified

- Current customers and team size beyond the YC profile

## Sources

- [https://alterauth.com/](https://alterauth.com/)
- [https://alterauth.com/company](https://alterauth.com/company)
- [https://www.ycombinator.com/companies/alter](https://www.ycombinator.com/companies/alter)
