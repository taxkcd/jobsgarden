---
title: "Tradestack"
date: 2026-12-16
tags:
  - company
  - job-outreach
draft: false
company_id: "tradestack"
generator: "job-garden: managed"
---

# Tradestack

## At a glance

- **Website:** [https://tradestack.uk/](https://tradestack.uk/)
- **Careers:** [https://tradestack.uk/careers](https://tradestack.uk/careers)

## Overview

- **What it does:** AI operators that do office work for trade contractors, from quotes to invoices.
- **The problem:** Contractors run on calls, WhatsApp and spreadsheets, and office work grows with every job.
- **Customers:** UK trade contractors; DirectShine is a published case study
- **Industry:** Construction and trades software
- **Location:** London, UK
- **Funding:** Antler portfolio company
- **Hiring:** Lists a UK engineering internship and invites others to write
- **Products:**
  - Front office operators
  - Back office operators
  - Field service operators

## Important links

- **Website:** [https://tradestack.uk/](https://tradestack.uk/)
- **Careers:** [https://tradestack.uk/careers](https://tradestack.uk/careers)
- **Product:** [https://tradestack.uk/case-studies](https://tradestack.uk/case-studies)

## People

- [Sarel van Baalen](people/sarel-van-baalen) — Founder & CEO: Former construction professional with an Oxford MBA.
- [Vaibhav Pandey](people/vaibhav-pandey) — Co-founder & CTO: Mechanical engineer turned software engineer; built field automation software earlier.

## Engineering and product

### What the company documents

- The first product was a WhatsApp assistant for painting quotes, built in six weeks with LangGraph. ([source](https://www.langchain.com/blog/customers-tradestack))
- Operators connect to Simpro, BigChange, Xero, WhatsApp and Outlook. ([source](https://tradestack.uk/))
- Site documents are compiled from WhatsApp photos and voice notes and filed against the right job. ([source](https://tradestack.uk/))

### Concepts behind the product

- **Agent evaluation:** The listed internship works on their evaluation systems.
- **Record matching:** A photo or voice note must reach the right job.

### Hard problems worth understanding

- Ambiguous input from site
- Many job-management systems
- Reliable multi-step agents

### Engineering assumptions (inferred, not confirmed by the company)

- Matching a message to a job probably uses the sender, the schedule and the content together.

## Learning resources

- [LangChain case study](https://www.langchain.com/blog/customers-tradestack) (article): The engineering story of the first version
- [DirectShine case study](https://tradestack.uk/case-studies/directshine) (article): What a live customer uses
- [About page](https://tradestack.uk/about) (article): Founders and why they started

## Practical projects

### Intermediate: Match a message to a job

- **Build:** Given a list of jobs and short site messages, pick the job or ask a question when unsure.
- **You would learn:** Matching with a confidence threshold
- **Why it relates:** It is the filing step in miniature

## Questions worth discussing

- How does an operator decide that it is unsure about a job?
- What does the evaluation set contain?
- Which integration was hardest to build?
- What still needs office approval?

## Not verified

- Funding and team size were not found on the pages read.

## Sources

- [https://tradestack.uk/](https://tradestack.uk/)
- [https://tradestack.uk/careers](https://tradestack.uk/careers)
- [https://tradestack.uk/case-studies](https://tradestack.uk/case-studies)
- [https://www.langchain.com/blog/customers-tradestack](https://www.langchain.com/blog/customers-tradestack)
- [https://tradestack.uk/case-studies/directshine](https://tradestack.uk/case-studies/directshine)
- [https://tradestack.uk/about](https://tradestack.uk/about)
