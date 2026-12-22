---
title: "LunaBill"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "lunabill"
generator: "job-garden: managed"
---

# LunaBill

## At a glance

- **Website:** [https://lunabill.com/](https://lunabill.com/)

## Overview

- **What it does:** LunaBill runs AI agents that work a hospital's accounts-receivable queue: they check payer portals for claim status, call payers when the portal cannot answer (navigating the IVR and holding for a live rep), read denials, draft and file appeals, resubmit corrected claims and write every action back to the EHR.
- **The problem:** Billing teams spend their days on hold with payers asking for claim status; reworking a denied commercial claim costs about $64 on average and 65% of denied claims are never reworked, so revenue is lost because teams cannot scale. LunaBill frames it as an infrastructure problem, not a staffing problem.
- **Customers:** Hospital and health system revenue cycle teams, and RCM/BPO firms. Named case study: Nutex Health, a 24-campus US health system ($32M+ of AR worked in 30 days).
- **Industry:** Healthcare revenue cycle management (RCM), health tech
- **Location:** San Francisco (YC profile)
- **Size:** Team size: 4 (YC profile).
- **Funding:** Y Combinator Fall 2025 batch. No round amount found. Pricing is a share of net collections recovered, nothing upfront.
- **Hiring:** No careers page found (lunabill.com/careers returns not found); no jobs listed on the YC page.
- **Products:**
  - AI voice agents for payer calls (claim status, reprocessing, appeals follow-up)
  - Payer portal retrieval of claim status, eligibility and remittance
  - Denial and appeal agents: read the denial reason, draft and file the appeal, resubmit corrected claims
  - EHR write-back of payments, reference numbers and notes, with a full audit trail per claim

## Important links

- **Website:** [https://lunabill.com/](https://lunabill.com/)
- **YC profile:** [https://www.ycombinator.com/companies/lunabill](https://www.ycombinator.com/companies/lunabill)
- **Blog:** [https://lunabill.com/blog/](https://lunabill.com/blog/)
- **Documentation:** [https://lunabill.com/faq/](https://lunabill.com/faq/)
- **LinkedIn:** [https://www.linkedin.com/company/lunabill](https://www.linkedin.com/company/lunabill)

## People

- [Suhail Parry](people/suhail-parry) — Co-founder & CEO: McGill graduate and two-time founder. Founding engineer at Knowext, building AI automation for hospital systems, then ran billing operations at Mediregi, an RCM company serving 200+ healthcare clients.
- [David Day](people/david-day) — Co-founder & CTO: Founded Skiesoft, one of Taiwan's largest AI medical scribe companies, used by thousands of healthcare professionals. Later a data scientist at UCSF, building machine learning models to audit medical coding accuracy.

## Engineering and product

### What the company documents

- Each claim is worked in order: portal check first, a payer call only when the portal cannot answer, then appeal or resubmission, with payments, reference numbers and notes written back to the EHR. ([source](https://lunabill.com/))
- A coordinated team of 13 specialized AI agents covers the workflow from portal retrieval to payer calls to denials and appeals; every agent action carries an audit trail; integrations include Epic, Cerner, GoRev, Waystar and Availity, with EHR posting scoped during onboarding. ([source](https://lunabill.com/faq/))
- The voice agents are fine-tuned on a dataset of over 1.2M call transcripts and run up to 100 concurrent agents per client, producing post-call summaries with next steps. ([source](https://www.ycombinator.com/companies/lunabill))
- Portfolio volume of 90,000+ payer interactions a month; at Nutex Health, days in AR on 60+ day commercial claims fell from 45 to 7 and cost per claim from $22.28 to $2.00. ([source](https://lunabill.com/))
- HIPAA compliant, SOC 2 Type II, BAA in under a day, public trust center. ([source](https://lunabill.com/faq/))

### Concepts behind the product

- **Claim status inquiry (X12 276/277) and remittance (835):** The electronic channels a claim-status agent uses before calling.
- **IVR navigation and voice agents:** Luna navigates phone trees, holds and talks to live payer reps.
- **Denial reason codes (CARC/RARC) and appeals:** Agents read the denial code, classify the root cause and draft the appeal.
- **AR aging and timely filing:** They prioritize aged 60+ day commercial claims, which get harder to collect over time.
- **Audit trails for agent actions:** Every action is recorded for compliance and, for RCM firms, handed to the client.

### Hard problems worth understanding

- Reliable conversations with payer reps and IVRs that differ by payer and change without notice.
- Turning a call into structured next actions and following up when a payer's committed window passes.
- Writing back into many EHRs and clearinghouses with different access paths.
- Keeping a trustworthy audit trail across 13 cooperating agents.

### Engineering assumptions (inferred, not confirmed by the company)

- Portal retrieval is probably browser automation per payer portal, since it pulls status from Availity, Waystar and payer-specific portals.
- Follow-up timing likely depends on the commitments captured from calls (for example a reprocessing window), so a scheduler revisits each claim when its window passes.
- Denial handling likely maps CARC/RARC codes to root-cause classes and payer-specific appeal templates.

## Learning resources

- [AI Follow-Up for Unpaid Medical Claims and AR Recovery](https://lunabill.com/blog/ai-for-claim-follow-up-and-ar-recovery/) (article): Their own description of AI claim follow-up and how they test it on a hospital backlog.
- [Claim Payment Reconciliation Audit Trail for Health Systems](https://lunabill.com/blog/claims-payment-accuracy/) (article): 835 matching, payer-call evidence and exception queues: the audit side of their product.
- [Denial Root Cause Analysis for Healthcare Claims: Workflow](https://lunabill.com/blog/denial-root-cause-analysis/) (article): How they split preventable and recoverable denials.
- [LunaBill FAQ](https://lunabill.com/faq/) (docs): 154+ answers covering the workflow, agents, integrations and security in detail.
- [Nutex Health case study](https://lunabill.com/case-study/) (article): Their main customer result and how it was measured.

## Practical projects

### Beginner: Call transcript to structured outcome

- **Build:** Write a few mock payer-call transcripts and extract claim status, reference number, rep commitment (for example reprocess in 7 to 10 business days) and next action into JSON, with tests.
- **You would learn:** Structured extraction from conversation and validating fields.
- **Why it relates:** Luna captures the reference number and writes a structured note with the next action after each call.

### Intermediate: Claim follow-up scheduler

- **Build:** Build a worklist service where each claim has a state machine (portal check, call, appeal, paid) and a follow-up date derived from the last commitment; the scheduler picks claims whose window passed and logs every transition.
- **You would learn:** State machines, scheduling and audit logs.
- **Why it relates:** Their claims sit unpaid past a payer's clock and are revisited until payment.

### Advanced: IVR navigation agent in simulation

- **Build:** Simulate a payer IVR as a tree with prompts and hold times, and build a voice or text agent that reaches a rep, asks claim-status questions and falls back cleanly when the tree changes.
- **You would learn:** Agent planning under changing menus, timeouts and recovery.
- **Why it relates:** Luna navigates the IVR, waits on hold and gets answers from a live rep.

## Questions worth discussing

- How do you detect that a payer's IVR or portal changed and keep the agents working?
- What happens to a claim when the rep's committed reprocessing window passes without payment?
- How are the 13 agents coordinated: one orchestrator, or handoffs on a shared claim record?
- How is EHR write-back done for Epic compared with smaller systems?
- How do you evaluate a fine-tuned voice model on calls before it talks to real payers?

## Not verified

- Yash Raj is named as COO in the YC launch post but does not appear on the current about page.
- Customer results (Nutex Health, 90,000+ interactions a month) are LunaBill's own figures.
- No funding amount beyond YC was found.
- Which speech and language models power the voice agents is not stated.

## Sources

- [https://lunabill.com/](https://lunabill.com/)
- [https://lunabill.com/about](https://lunabill.com/about)
- [https://lunabill.com/faq/](https://lunabill.com/faq/)
- [https://lunabill.com/blog/](https://lunabill.com/blog/)
- [https://www.ycombinator.com/companies/lunabill](https://www.ycombinator.com/companies/lunabill)
