---
title: "TrueMile"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "truemile"
generator: "job-garden: managed"
---

# TrueMile

## At a glance

- **Website:** [https://truemile.ai/](https://truemile.ai/)

## Overview

- **What it does:** TrueMile is an AI assistant for independent truckers and small trucking companies: its agents search load boards, contact and negotiate with brokers in parallel, plan the truck's whole week (including the reload home), and stay on each trip with updates and delivery paperwork. The launch post also describes it as a trucking company run by AI agents, which owner-operators join.
- **The problem:** Shippers do not sign contracts with one-truck businesses, so owner-operators contact brokers one by one and take jobs as they appear; a good-looking load can strand a truck where the next one pays less, and booking, trip updates and paperwork take hours.
- **Customers:** Owner-operators and small trucking companies (free for truckers); shippers with regular full-truckload routes in Texas and the southern US (two partners sought this quarter).
- **Industry:** Logistics / trucking, AI agents and optimization
- **Location:** San Francisco (YC profile)
- **Size:** Team size 2 on the YC profile; the launch post names the founder and two founding engineers.
- **Funding:** Y Combinator Fall 2026 batch.
- **Hiring:** No open jobs listed on the YC profile (0 jobs) and no careers page found.
- **Products:**
  - Personal assistant for carriers (chat): find loads, plan the week, book, trip updates, delivery paperwork
  - Fleet optimization: contracts, job assignments and backhauls evaluated together against market forecasts, revenue, costs, available hours and driver commitments
  - Sourcing and negotiation agents that contact brokers across 10 markets at once
  - Dispatch and customer updates that rework assignments when plans change

## Important links

- **Website:** [https://truemile.ai/](https://truemile.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/truemile](https://www.ycombinator.com/companies/truemile)
- **LinkedIn:** [https://www.linkedin.com/company/truemile/](https://www.linkedin.com/company/truemile/)
- **Demo:** [https://www.youtube.com/watch?v=MRmZpD42ov4](https://www.youtube.com/watch?v=MRmZpD42ov4)
- **Product:** [https://app.truemile.ai/login](https://app.truemile.ai/login)

## People

- [Harpreet Dhaliwal](people/harpreet-dhaliwal) — Founder & CEO: Started running his family's trucking business at 19, restructured its debt, upgraded the fleet and returned it to profitability; says he has done over $7.2M in freight revenue. Graduated at 20, MS in Data Science, and built software for mid-size trucking companies. The tools built for the family fleet became the basis for TrueMile.
- [Daniyar Abykhanov](people/daniyar-abykhanov) — Founding engineer: Built voice agents that replaced 225 people at Kazakhstan's largest bank; back-to-back hackathon winner; played professional esports for Kazakhstan from ages 12 to 16.
- [Mouha Mansour](people/mouha-mansour) — Founding engineer: Wrote his MIT thesis on freight operations using data from C.H. Robinson, the largest freight broker in the US.

## Engineering and product

### What the company documents

- Combines mathematical optimization with AI agents that execute: the fleet plan evaluates contracts, job assignments and backhauls together, weighing market forecasts, revenue, costs, available hours and driver commitments. ([source](https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company))
- Agents search load boards and contact brokers in parallel to secure loads that fit the plan, negotiating across 10 markets at once to weigh profit over the whole week rather than one load. ([source](https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company))
- Agents call and email brokers, send trip updates and submit delivery paperwork, and stay on every trip until it is delivered. ([source](https://www.ycombinator.com/companies/truemile))
- Integrations shown: ELD providers (Samsara, Motive, Ezlogz), load boards (Uber Freight, Truckstop, DAT), Gmail and Outlook, WhatsApp and iMessage, factoring (Triumph, RTS Financial) and fuel cards (EFS, WEX). ([source](https://truemile.ai/))
- A person approves every load and signs every rate confirmation; the company starts with human drivers. ([source](https://fondo.com/blog/truemile-puts-ai-dispatch-to-work-inside-its-own-trucking-fleet))
- Company-reported results: AI booked $91K of freight revenue in 3 weeks; AI-picked loads pay up to 17% more per mile than the market; trucks drive 10% more miles a month than the industry average. ([source](https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company))

### Concepts behind the product

- **Vehicle routing and assignment optimization:** Planning loads, backhauls and reloads over a week is a routing problem with time windows.
- **Freight spot market and load boards:** Where owner-operators find loads and where rates are set.
- **Hours of service and ELDs:** Available driving hours bound every plan and come from electronic logging devices.
- **Negotiation agents (email and voice):** Contacting many brokers in parallel and negotiating rates.
- **Deadhead and backhaul:** Empty miles between jobs are what the week-level plan reduces.
- **Freight documents (rate confirmation, proof of delivery):** The paperwork the agents send and a person signs.

### Hard problems worth understanding

- Negotiating with many brokers at once while keeping commitments consistent with one truck's plan.
- Re-planning quickly when a load falls through or a trip runs late.
- Forecasting lane rates well enough that a week-level plan beats taking the best load now.
- Reading and producing freight paperwork reliably across brokers' formats.
- Measuring results fairly: revenue per mile is not profit, and lane and equipment mix confound comparisons.

### Engineering assumptions (inferred, not confirmed by the company)

- The weekly planner is probably a vehicle-routing or assignment model with time windows and hours-of-service limits, re-solved when a broker accepts or declines.
- Broker contact likely mixes email threads and voice calls, given a founding engineer who built voice agents.
- Rate prediction per lane probably draws on load-board data (DAT, Truckstop) as the market forecast input.
- ELD integrations are likely the source of truck location and remaining driving hours.

## Learning resources

- [Launch YC: TrueMile: AI-native trucking company](https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company) (article): The founder's own account of the problem, the optimization-plus-agents approach and the team.
- [TrueMile: AI-native trucking company](https://www.youtube.com/watch?v=MRmZpD42ov4) (video): The founder's walkthrough of the product.
- [TrueMile puts AI dispatch to work inside its own trucking fleet](https://fondo.com/blog/truemile-puts-ai-dispatch-to-work-inside-its-own-trucking-fleet) (article): Third-party write-up with the human-approval detail and a critical note on the reported metrics.
- [OR-Tools: Vehicle Routing Problem](https://developers.google.com/optimization/routing/vrp) (docs): A practical starting point for the routing and assignment side of week planning.
- [DAT Trendlines](https://www.dat.com/trendlines) (article): Spot-market rates and load-to-truck ratios: the market data a load planner reacts to.

## Practical projects

### Beginner: Rate confirmation extractor

- **Build:** Take a few sample rate confirmation PDFs, extract pickup, delivery, times, rate and broker into JSON with an LLM, and validate fields (dates in order, rate positive).
- **You would learn:** Structured extraction from freight documents and simple validation.
- **Why it relates:** TrueMile's agents handle broker paperwork and a person signs each rate confirmation.

### Intermediate: Week planner for one truck

- **Build:** Given a home city, a deadline and a list of available loads with rates, origins, destinations and time windows, choose a sequence that maximizes the week's profit after deadhead miles, then compare with greedily taking the best load each time.
- **You would learn:** Formulating a small routing/assignment problem and solving it with OR-Tools or a MIP.
- **Why it relates:** TrueMile plans the whole week, not one load, to avoid being stranded where the next load pays less.

### Advanced: Parallel broker negotiation simulator

- **Build:** Simulate brokers with hidden reservation rates that answer by email; build an agent that negotiates with several at once, keeps commitments consistent with the plan, and withdraws offers when one is accepted.
- **You would learn:** Multi-party agent coordination, state management across threads, and avoiding double booking.
- **Why it relates:** TrueMile contacts brokers in parallel across 10 markets to secure loads that fit the plan.

## Questions worth discussing

- How is the weekly plan re-solved when a broker declines or a trip runs late, and how fast must that be?
- How do the negotiation agents avoid committing the same truck to two brokers at once?
- What market forecast feeds the planner: load-board data, your own booked rates, or both?
- Which steps still need a person today besides approving loads and signing rate confirmations?
- How do you measure whether the AI's picks beat the market once lane and equipment mix are accounted for?

## Not verified

- Dealroom lists a $125k seed round (presumably the YC standard deal); not confirmed on a primary source.
- A directory profile (extruct.ai) describes four agents for sourcing, planning, dispatch and communications aimed at midsize carriers; not confirmed on TrueMile's own pages.
- Mouha Mansour's MIT thesis title was not found; the LinkedIn handle suggests the full name Mohamed Ali Benmansour.
- Reported revenue and mileage gains are company figures, not independently checked.

## Sources

- [https://truemile.ai/](https://truemile.ai/)
- [https://www.ycombinator.com/companies/truemile](https://www.ycombinator.com/companies/truemile)
- [https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company](https://www.ycombinator.com/launches/Waf-truemile-ai-native-trucking-company)
- [https://www.ycombinator.com/founders/3107234-harpreet-dhaliwal](https://www.ycombinator.com/founders/3107234-harpreet-dhaliwal)
- [https://fondo.com/blog/truemile-puts-ai-dispatch-to-work-inside-its-own-trucking-fleet](https://fondo.com/blog/truemile-puts-ai-dispatch-to-work-inside-its-own-trucking-fleet)
- [https://www.youtube.com/watch?v=MRmZpD42ov4](https://www.youtube.com/watch?v=MRmZpD42ov4)
