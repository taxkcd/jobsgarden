---
title: "Rebolt"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "rebolt"
generator: "job-garden: managed"
---

# Rebolt

## At a glance

- **Website:** [https://rebolt.ai](https://rebolt.ai)
- **Careers:** [https://www.ycombinator.com/companies/rebolt/jobs](https://www.ycombinator.com/companies/rebolt/jobs)

## Overview

- **What it does:** Rebolt is an agentic AI platform for aircraft maintenance (MRO). Its agents work on top of the customer's existing maintenance and engineering systems, ERP and OEM portals to draft work packages, draft finding dispositions and process OEM documentation, and engineers review and sign before anything is written back.
- **The problem:** Maintenance engineers spend hours assembling work packages and resolving findings across ERP, M&E systems, OEM technical data and documents; Rebolt cites finding resolution falling from 2-6 hours to about 15 minutes.
- **Customers:** Aircraft maintenance organisations (airlines' maintenance departments and MROs) across base, line, engine and component maintenance. No customers are named publicly.
- **Industry:** Aviation / aircraft maintenance, repair and overhaul (MRO) software, agentic AI
- **Location:** San Francisco (YC page); engineering roles open to San Francisco or remote, some listing London, Madrid and Barcelona
- **Size:** Team size: 3 (YC company page)
- **Funding:** Y Combinator, Winter 2025 batch (YC company page). Round amount not stated.
- **Hiring:** YC jobs page lists: Founding Backend Software Engineer (San Francisco or remote); Founding AI Engineer (San Francisco or remote: Madrid, Barcelona, London); Founding Forward Deployed Engineer (San Francisco or remote: London, Madrid, Barcelona).
- **Products:**
  - Holocron: the engine that links aircraft, checks, findings, parts and documents, with maintenance data, rules, actions and safeguards, into one operational model for engineers and agents
  - Agents for Base, Line, Engines and Components maintenance teams: work-package drafting, finding dispositions within limits set by the customer's history, OEM document processing
  - Connectors for AMOS, Trax, Quantum, SAP, Oracle, IFS, Ramco and other M&E systems, plus SharePoint and Excel

## Important links

- **Website:** [https://rebolt.ai](https://rebolt.ai)
- **YC profile:** [https://www.ycombinator.com/companies/rebolt](https://www.ycombinator.com/companies/rebolt)
- **Careers:** [https://www.ycombinator.com/companies/rebolt/jobs](https://www.ycombinator.com/companies/rebolt/jobs)
- **Product:** [https://rebolt.ai/integrations](https://rebolt.ai/integrations)
- **Contact:** [https://rebolt.ai/contact](https://rebolt.ai/contact)
- **LinkedIn:** [https://www.linkedin.com/company/reboltai/](https://www.linkedin.com/company/reboltai/)

## People

- [Javier Sanchez](people/javier-sanchez) — Co-founder: Before Rebolt he was a founding engineer at Stack AI (YC W23), an enterprise AI platform, where he helped build core product features through seed to Series A. He was earlier a software engineer at Ubuntu and led the software team at UPM Racing (Formula SAE), building a LiDAR perception system. He studied computer science and telecom engineering at Universidad Politécnica de Madrid.
- [Celia Manzano](people/celia-manzano) — Co-founder: Aerospace engineer from Universidad Politécnica de Madrid. She was a cloud architect at Salesforce leading technical sales on key accounts, and before that a solution engineer at Apryse working with a document-processing SDK. At UPM Racing she developed a torque-vectoring ECU.

## Engineering and product

### What the company documents

- By default Rebolt reads from source systems in real time instead of keeping a copy; it is not a system of record and does not replace the ERP. ([source](https://rebolt.ai))
- Everything Rebolt does requires review and explicit human approval; approval can be single, double or triple sign-off, and every verdict shows its reasoning with cited references. ([source](https://rebolt.ai))
- It reads and writes through the customer's existing interfaces, with connectors for AMOS, Trax, Quantum, IFS, Ramco, Ultramain, Rusada, OASES, Corridor, AvSight, WinAir, CAMP, Veryon and Traxxall, plus SAP, Oracle, SharePoint and Excel. ([source](https://rebolt.ai/integrations))
- Deployment options are single-tenant cloud in a chosen region, the customer's own AWS, GCP or Azure, or on-premise; listed compliance includes ISO/IEC 27001:2022, SOC 2 Type I and II, GDPR and the EU AI Act. ([source](https://rebolt.ai/integrations))
- OEM data is pulled automatically and the latest revision is used by default, while users can open earlier revisions for active checks. ([source](https://rebolt.ai/integrations/amos))
- The backend role builds core services for multi-agent AI workflows: REST APIs, data models built for evolution, and deployment/debug tools, using Python and TypeScript, FastAPI and/or Next.js, SQL, key-value and document stores; event sourcing, Docker and Kubernetes are listed as nice to have. ([source](https://www.ycombinator.com/companies/rebolt/jobs/f0qBn0A-founding-backend-software-engineer))

### Concepts behind the product

- **Routine vs non-routine maintenance and findings:** Findings raised during a check become non-routine work that needs an engineering disposition, which is what their agents draft.
- **Aircraft maintenance checks and work packages:** Work packages bundle the tasks for a check; drafting them is a core Rebolt use case.
- **Document revision control (OEM manuals, service bulletins):** A disposition is only valid against the right revision of the OEM data.
- **Event sourcing and audit trails:** Multi-level sign-off and cited verdicts need a record of every change and approval.
- **Retrieval with citations:** Each verdict shows its reasoning with references the engineer can check.

### Hard problems worth understanding

- Querying many different M&E systems and ERPs in real time without a local copy, while keeping latency and rate limits acceptable for agents.
- Grounding a finding disposition in the correct OEM manual revision and the customer's own approved limits, and proving it with citations.
- Making write-back safe: nothing reaches the system of record until the configured number of engineers sign, and the write must match what they approved.
- Running the same platform as single-tenant cloud, in a customer's cloud, or fully on-premise with data-residency rules.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely needs a cache-free query layer that translates agent tool calls into each M&E system's API or export format, since data is read live rather than copied; the mechanism is not documented.
- Likely stores drafts, sign-offs and cited references as an append-only audit trail (event sourcing is named in the job post), because aviation maintenance records must show who approved what and on which document revision.

## Learning resources

- [Rebolt website](https://rebolt.ai) (docs): Their own description of Holocron, the agents, live reads and sign-off.
- [Rebolt integrations](https://rebolt.ai/integrations) (docs): Lists the M&E systems they connect to and how they read and write through existing interfaces.
- [Founding Backend Software Engineer (YC jobs)](https://www.ycombinator.com/companies/rebolt/jobs/f0qBn0A-founding-backend-software-engineer) (docs): States the backend stack and what the core services must do.
- [Aircraft maintenance checks (Wikipedia)](https://en.wikipedia.org/wiki/Aircraft_maintenance_checks) (article): Background on A/B/C/D checks, the events that generate work packages and findings.
- [Event Sourcing (Martin Fowler)](https://martinfowler.com/eaaDev/EventSourcing.html) (article): The pattern named in their job post; relevant to audit trails of drafts and sign-offs.

## Practical projects

### Intermediate: Multi-level sign-off service

- **Build:** Build a small FastAPI service where an agent submits a draft disposition, a configurable number of reviewers must approve it, and only then is it written to a mock system of record. Store every state change as an event.
- **You would learn:** Event sourcing, approval workflows and idempotent write-back.
- **Why it relates:** Mirrors Rebolt's single/double/triple sign-off before anything changes in the system of record.

### Intermediate: Revision-aware cited answers

- **Build:** Index two revisions of a public technical manual and build a retrieval pipeline that answers a question with citations pinned to a chosen revision, flagging when the answer differs between revisions.
- **You would learn:** Retrieval with citations, document versioning and grounding.
- **Why it relates:** Matches their verdicts with cited references and default-to-latest OEM revision with access to earlier ones.

### Advanced: Live federated query layer

- **Build:** Put an agent tool layer in front of two different mock maintenance APIs (one REST, one CSV export) that answers questions without copying data, with per-source rate limiting and caching rules.
- **You would learn:** Federated querying, connector design and latency trade-offs.
- **Why it relates:** Relates to reading source systems in real time instead of keeping a copy.

## Questions worth discussing

- Since Rebolt reads source systems live instead of keeping a copy, how do agents get fast enough access to older M&E systems with limited APIs?
- How does Holocron represent links between aircraft, checks, findings, parts and documents without being a system of record?
- When a verdict cites OEM references, how do you make sure the citation points to the revision that applies to that aircraft and check?
- How is write-back verified after sign-off, so the record in AMOS or Trax matches exactly what the engineers approved?
- What does an evaluation of a drafted finding disposition look like before it reaches an engineer?

## Not verified

- Funding amount and investors beyond Y Combinator (W25) not found.
- The person contacted is not named in the input; only the two founders are profiled.
- No talks, podcasts or interviews with the founders found; search results mix in an unrelated home-services company also called Rebolt.
- No named customers found; the 2-6 hours to ~15 minutes figure is the company's own claim.
- Earlier YC listings describe Rebolt as an AI company OS for internal apps; the aircraft-maintenance focus appears to be the current direction, but the date of the change is not stated.

## Sources

- [https://rebolt.ai](https://rebolt.ai)
- [https://rebolt.ai/contact](https://rebolt.ai/contact)
- [https://rebolt.ai/integrations](https://rebolt.ai/integrations)
- [https://rebolt.ai/integrations/amos](https://rebolt.ai/integrations/amos)
- [https://www.ycombinator.com/companies/rebolt](https://www.ycombinator.com/companies/rebolt)
- [https://www.ycombinator.com/companies/rebolt/jobs](https://www.ycombinator.com/companies/rebolt/jobs)
- [https://www.ycombinator.com/companies/rebolt/jobs/f0qBn0A-founding-backend-software-engineer](https://www.ycombinator.com/companies/rebolt/jobs/f0qBn0A-founding-backend-software-engineer)
- [https://www.ycombinator.com/companies/rebolt/jobs/siEnV0n-founding-ai-engineer](https://www.ycombinator.com/companies/rebolt/jobs/siEnV0n-founding-ai-engineer)
- [https://www.ycombinator.com/founders/756971-javier-sanchez](https://www.ycombinator.com/founders/756971-javier-sanchez)
- [https://www.ycombinator.com/founders/889685-celia-manzano](https://www.ycombinator.com/founders/889685-celia-manzano)
- [https://en.wikipedia.org/wiki/Aircraft_maintenance_checks](https://en.wikipedia.org/wiki/Aircraft_maintenance_checks)
- [https://martinfowler.com/eaaDev/EventSourcing.html](https://martinfowler.com/eaaDev/EventSourcing.html)
