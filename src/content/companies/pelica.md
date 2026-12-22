---
title: "Pelica"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "pelica"
generator: "job-garden: managed"
---

# Pelica

## At a glance

- **Website:** [https://www.pelica.com/](https://www.pelica.com/)
- **Careers:** [https://pelica.com/careers](https://pelica.com/careers)

## Overview

- **What it does:** Pelica Health is an AI operating system for value-based care: it unifies claims, EHR, pharmacy, lab and ADT data into one live canonical record per member, then runs AI copilots for risk adjustment, Quality and Stars, pharmacy and Part D, provider network and care management, plus an AI data analyst that answers plain-English questions with provenance.
- **The problem:** Risk-bearing organizations run on data spread across 8 to 15 systems and point-vendor portals, so problems surface after submission windows close, several teams call the same member about different gaps, and predictive models never reach providers. Rules keep moving (V28 risk model phase-in, hybrid HEDIS retiring into ECDS).
- **Customers:** Health plans (Medicare Advantage), IPAs and MSOs, ACOs and risk-bearing medical groups. Live with HealthCare Partners, a physician-led IPA in New York with about 200,000 members; serves more than 350,000 members in total.
- **Industry:** Healthcare / value-based care, AI
- **Location:** San Francisco (YC profile); careers page offers San Francisco or remote.
- **Size:** Five people (careers page); YC team size 5.
- **Funding:** Raised $2.5M (careers page). Y Combinator Spring 2025 batch; also backed by SurgePoint Capital, Upside Partnership, ISEED Ventures and Progressive Ventures.
- **Hiring:** Full-Stack Software Engineer (San Francisco or remote, contract or full-time, $80K–$150K, 3+ years; React/TypeScript, Python or Node, LLM integration) and ML Engineer (production ML on claims, EHR and pharmacy data). Process: short form, 30-minute founder call, a one-week paid project on a real codebase, decision within 5 business days.
- **Products:**
  - Data layer: live ingestion of claims (MMR, MAO-004, MOR, 277CA), EHR (FHIR/HL7), pharmacy (PDE), labs, ADT, telephony recordings and payer SFTP drops into one canonical record
  - Copilots: Risk Adjustment (real-time HCC capture), Quality and Stars (gap closure), Pharmacy and Part D (PDC lift), Provider Network (practice agendas), Care Management (ADT-driven transitions of care)
  - AI Data Analyst: plain-English questions answered with SQL, sources, definitions and member lists
  - Action layer: TCPA-compliant multilingual outbound voice, Epic SMART-on-FHIR and Athena EMR overlays, provider portal, coder workspace

## Important links

- **Website:** [https://www.pelica.com/](https://www.pelica.com/)
- **YC profile:** [https://www.ycombinator.com/companies/pelica](https://www.ycombinator.com/companies/pelica)
- **Careers:** [https://pelica.com/careers](https://pelica.com/careers)
- **Contact:** [https://pelica.com/contact](https://pelica.com/contact)
- **Blog:** [https://www.pelica.com/blog](https://www.pelica.com/blog)
- **Demo:** [https://www.youtube.com/watch?v=2CGmyif9Yd4](https://www.youtube.com/watch?v=2CGmyif9Yd4)
- **LinkedIn:** [https://www.linkedin.com/company/pelica-health](https://www.linkedin.com/company/pelica-health)

## People

- [Catherine Zhao](people/catherine-zhao) — Co-founder: Led AI work on Gemini and enterprise AI agents at Google; previously Google APM and software engineer on YouTube (including the YouTube Shopping launch), ChromeOS and image and video GenAI infrastructure. Clinical AI researcher at Stanford School of Medicine and front-line care work at clinics in California and New Hampshire. BA in Computer Science from Dartmouth.
- [Lalit Kundu](people/lalit-kundu) — Co-founder: Eight years at Google and YouTube building software for regulated industries; Staff Engineer and engineering/ML lead on YouTube Payments, running a 45+ engineer org in Commerce Billing. Earlier built core payments infrastructure for Google Pay India. ACM-ICPC World Finalist, coach for India's IOI team, Forbes Technology Council member, Wharton MBA.

## Engineering and product

### What the company documents

- The canonical record across claims, EHR, pharmacy, lab and ADT, with conflict resolution for every join, was built first; the language layer came last. A model pointed at conflicting copies of the same member will pick one join and not say so. ([source](https://www.pelica.com/blog/replace-bi-ticket-queue-ai))
- Every analyst answer returns the SQL it ran, the sources and time ranges, the metric definitions, row counts at each step and the member list; metric definitions are owned and version-controlled. ([source](https://www.pelica.com/blog/replace-bi-ticket-queue-ai))
- An execution agent pulls member context, prioritizes, decides whether to own the case or route it to a human within rules set by operations, then acts (voice calls to pharmacy and prescriber, computer-use on payer portals, automatic follow-ups) and writes every step back to the record. ([source](https://www.pelica.com/blog/anatomy-of-ai-care-gap-closure))
- Each copilot is powered by 80+ specialized agents reading and writing the same record; ingestion covers MMR, MAO-004, MOR, 277CA, FHIR/HL7, PDE, labs, ADT, telephony and payer SFTP; overlays use Epic SMART-on-FHIR and the Athena marketplace. ([source](https://www.pelica.com/))
- Tenant isolation, per-customer data plane, customer-managed keys, SOC 2 Type II, HIPAA and contractual zero-retention with every LLM provider used. ([source](https://www.pelica.com/))
- Stack for the full-stack role: React and TypeScript front end, Python or Node back end, LLM integration, large clinical and claims datasets, traditional ML where it works better. ([source](https://pelica.com/careers))

### Concepts behind the product

- **Risk adjustment (HCC, RAF, CMS-HCC V28, RADV):** The Risk Adjustment copilot captures HCCs and must be audit-defensible.
- **HEDIS, ECDS and Medicare Stars:** Quality gap closure and Stars forecasting are a main copilot.
- **PDC (proportion of days covered):** Pharmacy and Part D adherence measures that are triple-weighted in Stars.
- **Entity resolution and canonical data models:** One record per member, provider and contract is the product's base.
- **FHIR, HL7 and ADT feeds:** Clinical and admission/discharge data the record ingests.
- **Provenance in NL analytics:** Every answer must show which record and definition it used.

### Hard problems worth understanding

- Resolving conflicting member, claim and provider records across 8 to 15 systems.
- Keeping AI answers trustworthy: provenance, versioned metric definitions, no silent joins.
- Bounding agent autonomy: which cases agents own and which go to a human.
- Keeping up with changing rules (V28, ECDS) and submission windows.

### Engineering assumptions (inferred, not confirmed by the company)

- Member identity resolution across payers and EHRs is probably the core data-engineering problem behind the canonical record.
- The NL-to-SQL analyst likely uses a semantic layer of stored metric definitions rather than free-form SQL generation over raw tables.
- Forward-deployed onboarding in two to four weeks suggests per-customer feed mappings into a shared data model.

## Learning resources

- [How to replace your BI ticket queue with plain-English questions](https://www.pelica.com/blog/replace-bi-ticket-queue-ai) (article): Their view on canonical records and provenance in AI analytics.
- [What an AI Agent Does to Close a Care Gap](https://www.pelica.com/blog/anatomy-of-ai-care-gap-closure) (article): The agent's loop step by step, including routing to humans.
- [Why we started Pelica (founder letter)](https://www.pelica.com/blog/why-we-started-pelica) (article): Recommended first read on the careers page.
- [Pelica glossary of value-based care terms](https://www.pelica.com/glossary) (docs): 40 terms (RAF, HCC, V28, RADV, HEDIS, PDC, ADT) needed to follow their domain.
- [HealthCare Partners story (video)](https://www.youtube.com/watch?v=2CGmyif9Yd4) (video): Their live customer describing the change.
- [NCQA HEDIS measures](https://www.ncqa.org/hedis/measures/) (docs): The measure specifications their quality copilot works against.

## Practical projects

### Beginner: PDC calculator from pharmacy fills

- **Build:** From synthetic pharmacy fill records, compute proportion of days covered per member for a measurement year, handling overlapping fills, and list members below 80%.
- **You would learn:** A core Stars adherence measure and date-interval logic.
- **Why it relates:** Their Pharmacy and Part D copilot lifts PDC on triple-weighted measures.

### Intermediate: Member record resolution

- **Build:** Merge synthetic claims, EHR and pharmacy records for the same people with different IDs and typos into one record per member, recording which source won each field and why.
- **You would learn:** Entity resolution and per-field provenance.
- **Why it relates:** Pelica's canonical record resolves conflicting copies before any copilot answers.

### Advanced: NL analytics with provenance

- **Build:** Over a small canonical schema, build a question-answering layer that maps questions to stored metric definitions, generates SQL, and returns the SQL, sources, row counts per step and the member list with every answer.
- **You would learn:** Semantic layers, text-to-SQL and making answers auditable.
- **Why it relates:** Mirrors the provenance their AI Data Analyst returns.

## Questions worth discussing

- When two feeds disagree about one member, how is the winning value chosen and shown?
- How are the 80+ agents per copilot coordinated on one shared record?
- How are metric definitions reviewed and versioned, and who owns them at a customer?
- What decides whether an agent owns a care gap or routes it to a coordinator?
- How long does onboarding a new payer feed take, and what usually breaks?

## Not verified

- Customer metrics (350,000+ members, 2,500+ hours saved) are Pelica's own figures.
- Founder titles beyond co-founder (CEO/CTO split) are not stated on the pages read.
- The founder letter and glossary pages were linked from the careers page but not read.

## Sources

- [https://www.pelica.com/](https://www.pelica.com/)
- [https://pelica.com/careers](https://pelica.com/careers)
- [https://pelica.com/contact](https://pelica.com/contact)
- [https://www.pelica.com/blog/replace-bi-ticket-queue-ai](https://www.pelica.com/blog/replace-bi-ticket-queue-ai)
- [https://www.pelica.com/blog/anatomy-of-ai-care-gap-closure](https://www.pelica.com/blog/anatomy-of-ai-care-gap-closure)
- [https://www.ycombinator.com/companies/pelica](https://www.ycombinator.com/companies/pelica)
