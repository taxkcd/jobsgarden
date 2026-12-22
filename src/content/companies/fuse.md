---
title: "Fuse"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "fuse"
generator: "job-garden: managed"
---

# Fuse

## At a glance

- **Website:** [https://fuseinsight.com/](https://fuseinsight.com/)

## Overview

- **What it does:** Fuse automates the revenue cycle for US medical practices: patient intake, eligibility and CPT-level benefits checks (through payer portals, automated payer calls and past adjudicated claims), patient cost estimates, claim scrubbing and submission, denial correction and revenue analytics. It works inside the practice's existing EMR as a billing user.
- **The problem:** Practices cannot check every visit's eligibility, every payment against contracts or every denial worth appealing, so money leaks: the about page says one in six patients know the cost of care before treatment while 20% of US provider spend goes to financial admin. Payer phone quotes are often wrong and static claim-scrubbing rules miss payer-specific denial patterns.
- **Customers:** Private practices, practice managers, billing companies and RCM leaders; specialties listed include behavioral health, interventional psychiatry, physical therapy, neurology, pain management, sleep medicine and remote patient management. The site says it has helped hundreds of providers.
- **Industry:** Healthcare revenue cycle management (RCM), health tech
- **Location:** San Francisco and London (about page); YC lists London, United Kingdom.
- **Size:** Team size: 3 (YC profile).
- **Funding:** Y Combinator Summer 2024 batch. Won the ViVE 2025 startup pitch competition and joined the HIMSS 2025 Winner's Circle.
- **Hiring:** No careers page (fuseinsight.com/careers returns 404) and no jobs found on the YC page.
- **Products:**
  - Insurance checks and CPT-level benefits verification (portals, payer calls, adjudicated-claims data)
  - Eligibility verification API for checks from a customer's own software
  - Digital patient intake and patient cost estimates
  - Claims automation: pre-visit verification, pre-submission scrubbing against learned payer rules, post-denial auto-correction and retry
  - Revenue intelligence: cash, denials, contract performance and aged A/R across EMRs, clearinghouses and payers
  - Reimbursement rates: payer rate breakdowns by CPT code and state

## Important links

- **Website:** [https://fuseinsight.com/](https://fuseinsight.com/)
- **YC profile:** [https://www.ycombinator.com/companies/fuse-2](https://www.ycombinator.com/companies/fuse-2)
- **Documentation:** [https://app.fuseinsight.com/api-docs](https://app.fuseinsight.com/api-docs)
- **Blog:** [https://fuseinsight.com/blog/](https://fuseinsight.com/blog/)
- **Product:** [https://fuseinsight.com/claims-automation](https://fuseinsight.com/claims-automation)
- **LinkedIn:** [https://www.linkedin.com/company/fuseinsight/](https://www.linkedin.com/company/fuseinsight/)

## People

- [Sho Sugihara](people/sho-sugihara) — Co-founder & CEO: Repeat founder: co-founded and scaled a fintech startup (affordable consumer credit) to multi-million ARR within twelve months. Before that, a McKinsey consultant on healthcare financial data analytics for large providers and payers, including the NHS. Studied at Cambridge and the Karolinska Institutet; originally from Japan.
- [Oscar Wilsby](people/oscar-wilsby) — Co-founder & CTO: MEng and PhD in machine learning and computational physics at Cambridge, then postdoc. Worked in research divisions at McLaren F1 and Dyson. At his previous startup with Sho he built large-scale payments and credit data models that automated financial workflows over half a billion data points.

## Engineering and product

### What the company documents

- Fuse analyzes adjudicated claims at the procedure-code and payer-plan level to model benefits, medical necessity, prior-auth and modifier requirements, because payer phone quotes are often wrong and paid claims record what actually happened; it claims 95% automated submission at 95% accuracy. ([source](https://fuseinsight.com/))
- It integrates as a billing user in the EMR with read/write access to appointments, billing accounts and claims; no clearinghouse integration and no new worklist. Denials are read, auto-corrected where possible and retried, and escalated to staff when a human is needed. ([source](https://fuseinsight.com/claims-automation))
- Onboarding replicates the practice's existing workflow from a short call or a screen recording; supported systems include SimplePractice, TherapyNotes, Healthie, Jane, Valant, athenaOne, DrChrono, AdvancedMD, Tebra, NextGen, ClaimMD, Gmail and RingCentral. ([source](https://fuseinsight.com/))
- Public API v1: OAuth client-credentials tokens; POST /eligibility-checks with a patient and a template (up to 10 CPT/HCPCS codes) returns check IDs immediately and runs in the background; results by polling or HMAC-SHA256-signed webhooks; Idempotency-Key for retries; per-code benefits come from a phone call to the payer, governed by the template's call policy. ([source](https://app.fuseinsight.com/api-docs))
- HIPAA compliant and SOC 2 Type II. ([source](https://fuseinsight.com/))

### Concepts behind the product

- **Eligibility and benefits (X12 270/271):** The electronic check Fuse runs first before falling back to a payer call.
- **Claims and remittance (X12 837/835) and CARC/RARC denial codes:** Adjudicated claims and denial reasons are the data Fuse learns payer rules from.
- **CPT/HCPCS codes, modifiers and prior authorization:** Fuse verifies coverage per procedure code; modifier and prior-auth errors are main denial causes.
- **Coordination of benefits (COB):** Wrong primary payer and missed secondary coverage are denial causes Fuse checks with payer calls.
- **Idempotent async APIs and signed webhooks:** Their eligibility API runs checks in the background and delivers results by signed webhook.

### Hard problems worth understanding

- Payer phone quotes are often wrong; reconciling them with what claims actually paid.
- Integrating with many EMRs that have different data models and limited APIs.
- Learning payer-specific denial patterns that change over time without static rules.
- Knowing when to escalate a denial to a human rather than auto-correct it.

### Engineering assumptions (inferred, not confirmed by the company)

- Automated payer calls are probably done by voice agents that navigate IVRs and talk to payer reps, then the answers are structured into per-code benefits.
- Working inside many EMRs as a billing user suggests browser automation (computer-use style agents) where an EMR has no usable API.
- Learned scrubbing rules are likely built from 835 remittance and denial codes joined to the submitted 837 claims per payer.

## Learning resources

- [How to Automate 95% of Claims Submissions with Fuse](https://fuseinsight.com/blog/claims-automation-adjudicated-claims-machine-learning/) (article): Their explanation of learning from adjudicated claims.
- [How Fuse Works With Your Existing EMR/EHR](https://fuseinsight.com/blog/ehr-integration/) (article): How they operate inside the EMR like a staff member and write results back.
- [Fuse API documentation](https://app.fuseinsight.com/api-docs) (docs): The async eligibility-check API: templates, webhooks, idempotency and call policies.
- [How to Run Your First Insurance Check Phone Call](https://fuseinsight.com/blog/how-to-run-your-first-insurance-check-phone-call/) (video): A walkthrough of the automated payer call.
- [Why Full Claims Automation Is a Myth (And What to Expect Instead)](https://fuseinsight.com/blog/full-claims-automation-myth/) (article): Where they think human judgment still belongs in claims work.
- [Coordination of Benefits Errors: The Denial Cause Most Practices Overlook](https://fuseinsight.com/blog/coordination-of-benefits-errors-denials/) (article): Domain background on one of the denial causes their payer calls catch.

## Practical projects

### Beginner: Parse an X12 271 eligibility response

- **Build:** Take sample 271 files, parse them into a per-service-type benefits table (active coverage, copay, coinsurance, deductible remaining) and flag fields that are missing so a call would be needed.
- **You would learn:** Healthcare EDI structure and what electronic eligibility does not tell you.
- **Why it relates:** Fuse checks electronically first and calls the payer for per-code benefits the electronic answer lacks.

### Intermediate: Learned claim scrubber from remittances

- **Build:** From a synthetic set of claims and 835 remittances, learn per-payer denial patterns (CPT plus modifier plus diagnosis combinations) and flag new claims likely to be denied, compared with a fixed rule list.
- **You would learn:** Feature engineering on claims data and evaluating against a rules baseline.
- **Why it relates:** Fuse builds custom scrubbing rules from each payer's past denials instead of static rules.

### Advanced: Async eligibility service with webhooks

- **Build:** Build a small API that accepts an eligibility check with an Idempotency-Key, runs it in a background worker (mock portal plus mock call step), and delivers HMAC-signed webhooks with retries and deduplication.
- **You would learn:** Idempotency, background jobs and webhook security.
- **Why it relates:** Mirrors the shape of Fuse's public eligibility-check API.

## Questions worth discussing

- How do you decide, per payer and per code, when a portal answer is enough and when a call is needed?
- How do you reconcile a payer rep's phone answer with what adjudicated claims show?
- How is a new EMR added: API, browser automation, or the practice's own workflow recording?
- Which denials do you choose never to auto-correct?
- How has the product moved from underpayment detection (the YC launch) to front-end verification and claims automation?

## Not verified

- The YC launch post describes underpayment detection from contracts and remittances; the current site centres on verification and claims automation, so the focus appears to have shifted.
- The 95% automated submission at 95% accuracy figure is Fuse's own claim.
- No funding amount beyond YC was found.
- The technology behind automated payer calls (voice model, vendor) is not stated.

## Sources

- [https://fuseinsight.com/](https://fuseinsight.com/)
- [https://fuseinsight.com/about-us](https://fuseinsight.com/about-us)
- [https://fuseinsight.com/claims-automation](https://fuseinsight.com/claims-automation)
- [https://fuseinsight.com/remote-patient-management](https://fuseinsight.com/remote-patient-management)
- [https://fuseinsight.com/blog/](https://fuseinsight.com/blog/)
- [https://app.fuseinsight.com/api-docs](https://app.fuseinsight.com/api-docs)
- [https://www.ycombinator.com/companies/fuse-2](https://www.ycombinator.com/companies/fuse-2)
