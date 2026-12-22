---
title: "Andco"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "andco"
generator: "job-garden: managed"
---

# Andco

## At a glance

- **Website:** [https://useandco.com/](https://useandco.com/)

## Overview

- **What it does:** AI agents that work up personal injury cases for plaintiff law firms.
- **The problem:** Cases wait on records, reports and insurers, and staff spend hours chasing them.
- **Customers:** Plaintiff law firms in the US
- **Industry:** Legal operations software
- **Location:** San Francisco, USA
- **Funding:** $4.8M seed announced August 2026; Y Combinator, Spring 2026
- **Products:**
  - Intake
  - Records retrieval
  - Claims
  - Settlement

## Important links

- **Website:** [https://useandco.com/](https://useandco.com/)
- **YC profile:** [https://www.ycombinator.com/companies/andco](https://www.ycombinator.com/companies/andco)
- **Blog:** [https://useandco.com/blog/the-case-should-keep-moving](https://useandco.com/blog/the-case-should-keep-moving)

## People

- [Ryan Xue](people/ryan-xue) — Founder/CEO: Co-founder.
- [David Lee](people/david-lee) — Founder: Co-founder.
- [Michael Lemm](people/michael-lemm) — Founder/COO: Co-founder.

## Engineering and product

### What the company documents

- Agents work across fax, email, mail, portals, SMS and voice. ([source](https://useandco.com/blog/the-case-should-keep-moving))
- Agents propose the next action and carry it out after the attorney approves. ([source](https://useandco.com/))
- The company started with medical records and then added the connected work. ([source](https://useandco.com/blog/announcing-our-seed-fundraise))

### Concepts behind the product

- **Long-running workflows:** One request can stay open for weeks.
- **Case state:** One document can open several new tasks.

### Hard problems worth understanding

- Incomplete records
- Choosing the channel that gets an answer
- Knowing when a request is finished

### Engineering assumptions (inferred, not confirmed by the company)

- Each case probably runs as a long-lived workflow with many open requests.

## Learning resources

- [The case should keep moving](https://useandco.com/blog/the-case-should-keep-moving) (article): Their own account of the problem
- [Seed announcement](https://useandco.com/blog/announcing-our-seed-fundraise) (article): Where the product started and is going
- [Product page](https://useandco.com/) (docs): Shows the approval points

## Practical projects

### Intermediate: Request tracker

- **Build:** Model record requests that wait, retry, get partial replies and open follow-up tasks.
- **You would learn:** Durable workflows and state
- **Why it relates:** It is the shape of their casework

## Questions worth discussing

- Who decides that a records request is complete?
- How does an agent pick fax over a portal?
- What happens when a reply arrives on another channel?
- Which steps always need an attorney?

## Not verified

- Team size was not found.

## Sources

- [https://useandco.com/](https://useandco.com/)
- [https://www.ycombinator.com/companies/andco](https://www.ycombinator.com/companies/andco)
- [https://useandco.com/blog/the-case-should-keep-moving](https://useandco.com/blog/the-case-should-keep-moving)
- [https://useandco.com/blog/announcing-our-seed-fundraise](https://useandco.com/blog/announcing-our-seed-fundraise)
