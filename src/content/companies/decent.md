---
title: "Decent"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "decent"
generator: "job-garden: managed"
---

# Decent

## At a glance

- **Website:** [https://decent.com/](https://decent.com/)

## Overview

- **What it does:** Decent is an AI-native health insurance brokerage for US small businesses (about 2-200 employees). It compares every way to cover a team (fully insured, level-funded, PEO, ICHRA, association and self-funded plans), recommends one, and then its AI agents keep improving the plan all year by reviewing claims data and bills. Insurance companies pay its commission, so it is free to the employer.
- **The problem:** Small businesses choose a health plan once a year at renewal and then overpay all year without seeing it: a one-time surgery is priced into next year's rates as if recurring, employers are billed for people who left, and costly care choices go unnoticed until it is too late to change them.
- **Customers:** US companies with roughly 2 to 200 employees, especially startups; named clients on the site include Serif Health, Locate, Regbase and Reflex Careers.
- **Industry:** Health insurance brokerage / health tech / insurtech
- **Location:** San Francisco (YC profile)
- **Size:** Two founders (the YC profile says 'two of us' signed the first 30 clients); team size not published.
- **Funding:** Y Combinator Fall 2026 batch; founded 2026. No round size was found.
- **Hiring:** No open roles are listed on the YC profile and the website has no careers page.
- **Products:**
  - Self-serve quote tool that prices standard plans and ICHRA immediately (PEO and level-funded quotes take a week or two)
  - Plan comparison and recommendation across six plan types, with fees and employee impact shown
  - Year-round plan improvement from claims data: removing people who should not be on the bill, finding lower-cost medicines, procedures and sites of care, and building the renewal case
  - Individual and family plans

## Important links

- **Website:** [https://decent.com/](https://decent.com/)
- **YC profile:** [https://www.ycombinator.com/companies/decent-com](https://www.ycombinator.com/companies/decent-com)
- **Blog:** [https://decent.com/blog](https://decent.com/blog)
- **Product:** [https://decent.com/quote](https://decent.com/quote)
- **LinkedIn:** [https://www.linkedin.com/company/decenthealth](https://www.linkedin.com/company/decenthealth)

## People

- [Nick Soman](people/nick-soman) — Founder & CEO: Serial founder: previously founded Decent, Inc., a venture-backed health plan administrator acquired by Nice Healthcare, and LikeBright/Reveal, acquired by Napster. Was EIR at Foundation Capital, growth product lead at Gusto and a product manager on the Kindle at Amazon. Has run level-funded plans, association plans and PEOs. Stanford BA, Harvard MBA. Started Decent after a carrier raised his earlier startup's rates 27% over one employee's treatment that could have cost far less.
- [Andrew Budker](people/andrew-budker) — Founder & CTO: Nearly two decades building software at Microsoft, Amazon and Meta. At Meta he was Director of Software Engineering, leading Metamate (Meta's internal AI assistant and agent platform) as it moved from answering questions to carrying out work, and built deep-learning computer vision systems that shipped in Oculus. Engineering manager at Amazon for five years. BS in Applied Mathematics from UCLA. Met Nick 16 years ago on the Kindle team.

## Engineering and product

### What the company documents

- The YC profile says Decent's AI agents already do 82% of the work from quote to card; the launch post said AI was doing 70% of brokerage work at the time. ([source](https://www.ycombinator.com/companies/decent-com))
- Decent checks every bill and claim it can see during the year: people on the bill who should not be, lower-cost medicines and procedures, cheaper sites of care such as home infusion, and a claims-based case for renewal. ([source](https://decent.com/))
- On level-funded and self-funded plans (51% of insured employees at 10-199 employee firms in 2025, up from 19% in 2018) the employer can get claims reports during the year, which Decent reads and acts on as the data comes in. ([source](https://decent.com/about))
- Decent signs business associate agreements whenever it accesses or shares health information and never tells an employer which employee a claim belongs to. ([source](https://decent.com/about))
- The quote tool prices standard plans and ICHRA immediately; PEO and level-funded options require group review and take a week or two. ([source](https://decent.com/about))
- In a launch example the team caught a one-time surgery driving 46% of a client's claims spend and kept it out of the next year's rates. ([source](https://www.ycombinator.com/launches/UoR-decent-your-health-plan-should-get-better-year-round-not-just-once-a-year))

### Concepts behind the product

- **Level-funded and self-funded health plans:** These plans are priced on the group's own claims and produce data Decent can analyse during the year.
- **ICHRA:** One of the plan types Decent prices instantly.
- **HIPAA and business associate agreements:** Required whenever Decent handles health information.
- **Claims analytics and stop-loss/renewal underwriting:** Building the renewal case depends on showing which claims are one-off.
- **Agentic workflow automation:** AI agents do most of the work from quote to card.

### Hard problems worth understanding

- Reading heterogeneous claims reports and bills from many carriers and administrators.
- Spotting waste (one-off claims, departed members, costly sites of care) early enough to act on it.
- Keeping employee health data private while still giving employers useful insight.
- Automating the long tail of carrier, PEO and enrollment paperwork.
- Pricing many plan types consistently so the recommendation is fair.

### Engineering assumptions (inferred, not confirmed by the company)

- Claims reports arrive in carrier-specific formats (PDFs, spreadsheets), so a large part of the agents' work is probably document intake and normalization.
- The remaining human share of quote-to-card is likely carrier and PEO paperwork, underwriting back-and-forth and enrollment steps without APIs.
- De-identification of claims data before showing it to employers is probably enforced in the data pipeline, given the stated rule never to link a claim to an employee.

## Learning resources

- [Run It Back](https://www.decent.com/blog/run-it-back) (article): The CEO's reasoning for continuous plan optimization and why the timing is right.
- [YC Launch: Decent](https://www.ycombinator.com/launches/UoR-decent-your-health-plan-should-get-better-year-round-not-just-once-a-year) (article): Problem, product and traction, including the share of work done by AI.
- [About Decent](https://decent.com/about) (article): How the brokerage works, how it is paid and how it treats health data.
- [Decent launch video](https://youtu.be/ICNV6Scchqw) (video): The founders' launch video linked from the YC post.
- [KFF Employer Health Benefits Survey 2025](https://www.kff.org/health-costs/2025-employer-health-benefits-survey/) (paper): The data source Decent cites for the rise of level-funded and self-funded plans.

## Practical projects

### Beginner: Departed-member bill checker

- **Build:** Given a fictitious monthly premium bill and an employee roster with start and end dates, flag people billed after they left and total the overcharge.
- **You would learn:** Record matching across two sources and date logic.
- **Why it relates:** Decent found a company paying for an employee who had left a year earlier.

### Intermediate: One-off claim detector for renewals

- **Build:** Generate synthetic monthly claims for a small group, including one large one-time surgery; separate recurring from one-off cost drivers and show how renewal pricing changes if the one-off claim is excluded.
- **You would learn:** Basic claims analytics and explaining a cost driver to an underwriter.
- **Why it relates:** Decent kept a one-time surgery driving 46% of claims spend out of next year's rates.

### Advanced: Claims report intake agent

- **Build:** Create claims reports in three different layouts (PDF table, CSV, scanned image); build an extraction pipeline that normalizes them into one schema, validates totals and routes low-confidence rows to a human review queue.
- **You would learn:** Document extraction, schema normalization, validation and human-in-the-loop design.
- **Why it relates:** Decent reads claims data as it comes in from many carriers and administrators.

## Questions worth discussing

- Which steps make up the remaining 18% of quote-to-card work that still needs a person?
- In what formats do claims reports reach you, and how do you normalize them across carriers?
- How do you de-identify claims data so employers never learn which employee a claim belongs to?
- How do you decide which savings opportunities (site of care, alternative treatment) to raise with an employer?
- How do you measure that a renewal case actually changed the rate the carrier offered?

## Not verified

- The 82% and 70% automation figures and the 27% savings versus renewal are the company's own claims.
- Team size beyond the two founders and any funding amount were not found.

## Sources

- [https://decent.com/](https://decent.com/)
- [https://decent.com/about](https://decent.com/about)
- [https://www.decent.com/blog/run-it-back](https://www.decent.com/blog/run-it-back)
- [https://www.ycombinator.com/companies/decent-com](https://www.ycombinator.com/companies/decent-com)
- [https://www.ycombinator.com/launches/UoR-decent-your-health-plan-should-get-better-year-round-not-just-once-a-year](https://www.ycombinator.com/launches/UoR-decent-your-health-plan-should-get-better-year-round-not-just-once-a-year)
