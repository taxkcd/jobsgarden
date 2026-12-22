---
title: "The Vibe Company"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "the-vibe"
generator: "job-garden: managed"
---

# The Vibe Company

## At a glance

- **Website:** [https://www.thevibecompany.co/en](https://www.thevibecompany.co/en)

## Overview

- **What it does:** An AI-native agency in Paris (formerly Quivr, YC W24) that builds AI products, deploys agentic automations and trains teams, running its own delivery on AI agents.
- **The problem:** Agencies do not scale because they sell hours; they aim to automate their own internal processes with agents and ship the same automations to clients.
- **Customers:** Mid-size to large companies: AFP, Monka, LocService, Trusk, Coup de Pates, Zapa, Theodo.
- **Industry:** AI services
- **Location:** Paris, France
- **Size:** 5 (YC profile)
- **Funding:** $1.7M raised with Y Combinator (W24)
- **Hiring:** No open roles listed on YC (0 jobs).
- **Products:**
  - Product engineering to production
  - Agentic automation (agents, skills, workflows)
  - AI strategy and training
  - Quivr, an open-source RAG engine (their earlier product)

## Important links

- **Website:** [https://www.thevibecompany.co/en](https://www.thevibecompany.co/en)
- **YC profile:** [https://www.ycombinator.com/companies/the-vibe-company](https://www.ycombinator.com/companies/the-vibe-company)
- **GitHub:** [https://github.com/The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)
- **Blog:** [https://www.thevibecompany.co/en/resources/articles/ai-native-agency](https://www.thevibecompany.co/en/resources/articles/ai-native-agency)
- **Product:** [https://www.thevibecompany.co/en/case-studies/locservice](https://www.thevibecompany.co/en/case-studies/locservice)

## People

- [Stan Girard](people/stan-girard) — Co-founder and CTO: Created Quivr in 2023, an open-source RAG engine that passed 39,500 GitHub stars; earlier a DevOps expert and engineering manager turned head of GenAI at a large web agency.
- [Antoine Dewez](people/antoine-dewez) — Co-founder and CPO: Started Quivr with Stan Girard in 2023 and built it through YC W24; studied history and political science at La Sorbonne before moving into engineering, and was the first front-end developer at an earlier company.

## Engineering and product

### What the company documents

- For LocService they built an assistant that reads past tickets and internal documentation, pulls customer context from internal APIs and drafts a reply to each new ticket; a support agent reviews, fixes and sends every reply. ([source](https://www.thevibecompany.co/en/case-studies/locservice))
- LocService drafts are used on 87% of several hundred tickets a day, and the day-to-day measure is whether the draft is used, not a score on a fixed test set. ([source](https://www.thevibecompany.co/en/case-studies/locservice))
- Classification rules recognise the case before drafting so the same question gets the right answer per customer type. ([source](https://www.thevibecompany.co/en/case-studies/locservice))
- For Monka they shipped a caregiver app, a CRM for coordinating nurses and a clinical engine in two months, working to GDPR and HDS health-data requirements, and now ship roughly every two days. ([source](https://www.thevibecompany.co/en/about))
- They are part of the technical consortium of MediaGen, AFP's France 2030 generative AI project. ([source](https://www.thevibecompany.co/en/about))
- Their delivery splits scoped work into tickets an agent can deliver alone, hands them to parallel sub-agents through an orchestrator, and has a person review every delivery. ([source](https://www.thevibecompany.co/en/resources/articles/ai-native-agency))

### Concepts behind the product

- **Human-in-the-loop drafting:** Their support assistant drafts and people send.
- **Online usage metrics vs offline evals:** They judge the assistant by draft use, not a test set.
- **Retrieval-augmented generation:** Quivr and the ticket assistant both ground answers in company data.
- **Agent orchestration with sub-agents:** How they say they deliver client work.

### Hard problems worth understanding

- Measuring draft quality when agents edit drafts before sending
- Health-data hosting and GDPR in production
- Scaling an agency through automation rather than headcount

### Engineering assumptions (inferred, not confirmed by the company)

- Client work likely reuses retrieval pieces from Quivr.
- Engineering capacity is mostly the founders plus agents, given a team of five.

## Learning resources

- [LocService case study](https://www.thevibecompany.co/en/case-studies/locservice) (article): Draft-then-human-sends design and the 'is the draft used' measure.
- [AI-native agency: the YC thesis in 4 tests](https://www.thevibecompany.co/en/resources/articles/ai-native-agency) (article): How they run delivery on agents.
- [About The Vibe Company](https://www.thevibecompany.co/en/about) (article): Offers, clients, Monka and MediaGen work.
- [Quivr on GitHub](https://github.com/The-Vibe-Company/quivr) (code): Their open-source RAG engine.
- [Quivr launch on YC](https://www.ycombinator.com/companies/the-vibe-company) (article): The founding story and the original problem.

## Practical projects

### Beginner: Ticket reply drafter

- **Build:** Index a set of past support tickets, retrieve similar ones for a new ticket and draft a reply for a person to edit.
- **You would learn:** Retrieval, prompting with context
- **Why it relates:** LocService assistant

### Intermediate: Draft-use metric

- **Build:** Log each draft and the reply actually sent, compute edit distance and a used/rewritten/discarded label per ticket type.
- **You would learn:** Online evaluation
- **Why it relates:** Their day-to-day measure

### Advanced: Case classifier before drafting

- **Build:** Rules plus a classifier that routes a ticket to a case and customer type before drafting, with per-case accuracy tracked.
- **You would learn:** Classification, routing
- **Why it relates:** Their classification rules

## Questions worth discussing

- How do you count a draft that support rewrote heavily before sending?
- How much of Quivr is reused in client projects?
- What does the orchestrator-and-sub-agents setup look like on a real client build?
- Where do you bring in outside engineers, if at all?

## Not verified

- Exact current headcount
- Whether they contract outside engineers

## Sources

- [https://www.thevibecompany.co/en](https://www.thevibecompany.co/en)
- [https://www.thevibecompany.co/en/about](https://www.thevibecompany.co/en/about)
- [https://www.thevibecompany.co/en/case-studies/locservice](https://www.thevibecompany.co/en/case-studies/locservice)
- [https://www.thevibecompany.co/en/resources/articles/ai-native-agency](https://www.thevibecompany.co/en/resources/articles/ai-native-agency)
- [https://www.ycombinator.com/companies/the-vibe-company](https://www.ycombinator.com/companies/the-vibe-company)
