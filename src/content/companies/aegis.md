---
title: "Aegis"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "aegis"
generator: "job-garden: managed"
---

# Aegis

## At a glance

- **Website:** [https://aegishealth.us/](https://aegishealth.us/)

## Overview

- **What it does:** Aegis is an AI denial-management platform for US healthcare providers. It finds denied and underpaid insurance claims as remits arrive, drafts the appeal or corrected claim from the payer policy, the codes and the chart, has an expert biller review it, submits it through the right channel and follows it until the payer pays.
- **The problem:** US providers lose large sums to denied claims, and most denials are never appealed because drafting an appeal by hand (policy research, medical-necessity arguments, deadlines, portal-by-portal submission) takes 30-90 minutes per claim and billing teams cannot work the whole queue.
- **Customers:** Hospitals and health systems, rural and community hospitals, and DME (durable medical equipment) companies; medical billing firms are also named in the YC launch.
- **Industry:** Healthcare revenue cycle management (RCM) / health insurance claims
- **Location:** San Francisco (YC profile)
- **Size:** Team size: 3 (YC company page)
- **Funding:** Y Combinator Spring 2025 (X25) batch. The website lists backers including Rebel Fund, Mana Ventures and Maiora Ventures; no round size is published.
- **Hiring:** The YC jobs page lists 0 open roles; no careers page was found on the website.
- **Products:**
  - AI A/R and Denial Management: finds each denial, ranks it by value, deadline and odds of overturn, builds the appeal or corrected claim and follows it until paid
  - AI Denial Prevention: spots rising denial trends and fixes them before claims go out
  - AI Payment Integrity: checks every payment against the provider's payer contracts to catch underpayments

## Important links

- **Website:** [https://aegishealth.us/](https://aegishealth.us/)
- **YC profile:** [https://www.ycombinator.com/companies/aegis](https://www.ycombinator.com/companies/aegis)
- **Blog:** [https://aegishealth.us/blog](https://aegishealth.us/blog)
- **Demo:** [https://aegishealth.us/examples](https://aegishealth.us/examples)
- **Product:** [https://aegishealth.us/workflows/ar-denial-management](https://aegishealth.us/workflows/ar-denial-management)
- **LinkedIn:** [https://www.linkedin.com/company/aegis-yc-x25/](https://www.linkedin.com/company/aegis-yc-x25/)
- **Contact:** [https://aegishealth.us/contact](https://aegishealth.us/contact)

## People

- [Krishang Todi](people/krishang-todi) — Founder & CEO: Studied economics and computational finance at Carnegie Mellon University. The YC launch says he did fixed-income risk modelling at one of India's top funds before Aegis.
- [Aarav Bajaj](people/aarav-bajaj) — Founder & CTO: Graduated in CS/AI at Carnegie Mellon. Co-authored AI research, built an enterprise AI platform for Parsons Corporation and worked at Palantir. The idea for Aegis came when his own anesthesia claim was denied and he spent weeks appealing it.
- [Dhanya Shah](people/dhanya-shah) — Co-founder: Studied information systems and CS at Carnegie Mellon; the YC launch describes her as a full-stack engineer who built production systems at three companies. Writes for the Forbes Technology Council on healthcare AI and billing.

## Engineering and product

### What the company documents

- Aegis drafts each appeal or corrected claim from the payer policy, the codes and the chart; an expert biller reviews it and the provider can edit it before it is sent. ([source](https://aegishealth.us/))
- Denials are read from every remit as it arrives, ranked by value, deadline and odds of overturn, the right payer policy is found and cited, and the response (appeal, corrected claim or reconsideration) is picked per denial; submission goes to portals, fax or mail and is checked until paid. ([source](https://aegishealth.us/workflows/ar-denial-management))
- Integrates with the EHR, PMS and clearinghouse: monitors claim data streams to flag denials, fetches patient records, EOBs and payer correspondence from the EHR, and submits via fax, portal or clearinghouse; it also analyses denial patterns by payer, procedure, provider and code. ([source](https://www.ycombinator.com/launches/NZg-aegis-ai-revenue-recovery-engine-for-healthcare-providers))
- Rollout starts on the oldest unworked denials (aged A/R, 60+ days), then new denials, then prevention; MEDITECH is among the named EHR integrations and the platform is described as HIPAA compliant. ([source](https://aegishealth.us/))
- Pricing is contingency-only: Aegis takes an agreed share of what it recovers, with no subscription or seats. ([source](https://aegishealth.us/pricing))
- A co-founder argues healthcare AI should be built as step-wise pipelines (extract, code lookup, policy check, human review), specialised by specialty and payer, connected to live policy and code databases, and should show its work so experts can fix mistakes. ([source](https://www.forbes.com/councils/forbestechcouncil/2025/08/22/why-llms-struggle-with-healthcare-and-what-you-can-do-to-fix-it/))

### Concepts behind the product

- **Claim adjustment reason codes (CARC/RARC):** Denials arrive coded (e.g. CO-50 medical necessity); the code decides which response fits.
- **X12 835/837 EDI:** Remittance advice and claims flow through clearinghouses in these formats; Aegis reads denials from remits.
- **Medical necessity and clinical validation appeals:** Their example cases (e.g. a sepsis DRG downgrade) are won by citing clinical evidence from the chart.
- **DRG, ICD-10 and CPT coding:** Appeals and corrected claims depend on getting codes and groupings right.
- **Human-in-the-loop drafting:** Every draft is reviewed by an expert biller before it goes out.
- **Denial prioritisation:** Work is ordered by expected recovery: value, deadline and overturn odds.

### Hard problems worth understanding

- Writing appeals that cite the right, current payer policy and the right chart evidence without inventing either.
- Handling many payers, each with its own rules, portals and deadlines.
- Reading messy clinical documents (notes, labs, MARs) reliably enough to build medical-necessity arguments.
- Predicting overturn odds well enough to prioritise a queue.
- Integrating with many EHRs and clearinghouses under HIPAA.

### Engineering assumptions (inferred, not confirmed by the company)

- The 'odds of overturn' ranking is probably a model trained on past appeal outcomes by payer, denial code (CARC/RARC) and claim type.
- Payer policy lookup likely relies on a maintained, searchable corpus of payer medical policies that has to be refreshed as policies change.
- Submission across payer portals probably needs browser automation or RPA for portals without APIs, alongside clearinghouse (X12 837/835) flows.
- Contingency pricing implies careful attribution of which recoveries came from Aegis's work.

## Learning resources

- [YC Launch: Aegis - AI Revenue Recovery Engine for Healthcare Providers](https://www.ycombinator.com/launches/NZg-aegis-ai-revenue-recovery-engine-for-healthcare-providers) (article): The founders' description of the pipeline from denial detection to tracked submission.
- [Why LLMs Struggle With Healthcare - And What You Can Do To Fix It](https://www.forbes.com/councils/forbestechcouncil/2025/08/22/why-llms-struggle-with-healthcare-and-what-you-can-do-to-fix-it/) (article): A co-founder's design principles for healthcare AI systems.
- [Try Aegis AI on a real denial (example cases)](https://aegishealth.us/examples) (docs): Shows the inputs an appeal is built from: claim, EOB, denial letter and clinical notes, on fictitious sample cases.
- [AI A/R and Denial Management workflow](https://aegishealth.us/workflows/ar-denial-management) (docs): Lays out each step of manual denial work and what Aegis automates.
- [What is denial prioritization and why is it effective](https://aegishealth.us/blog/denial-prioritization-guide) (article): Their reasoning on ranking a denial queue by expected return.

## Practical projects

### Beginner: Denial queue ranker

- **Build:** Make a small synthetic set of denied claims (payer, CARC code, amount, days to filing deadline) and rank them by a simple expected-recovery score: amount x estimated overturn odds, boosted near deadlines.
- **You would learn:** Denial codes, filing deadlines and prioritising a work queue by expected value.
- **Why it relates:** Aegis ranks denials by value, deadline and odds of overturn.

### Intermediate: Policy-citing appeal drafter

- **Build:** Collect a few public payer medical policies, index them, and given a denial letter plus a short fictitious chart, retrieve the relevant policy section and draft an appeal that quotes it; check that every quoted passage exists in the source.
- **You would learn:** Retrieval over policy documents, grounded drafting and citation verification.
- **Why it relates:** Aegis finds and cites the right payer policy in each appeal.

### Advanced: Learning from reviewer edits

- **Build:** Simulate a reviewer who edits generated appeals; store the diffs per payer and denial code, and feed the most relevant past edits back into later drafts; measure whether edit distance falls over time.
- **You would learn:** Capturing human corrections and using them as feedback for generation.
- **Why it relates:** Every Aegis draft is reviewed and can be edited by an expert biller before it is sent.

## Questions worth discussing

- How do you estimate the odds of overturn for a denial, and what data does that model learn from?
- How do you keep payer policies current and make sure the cited section is the one in force on the date of service?
- When a biller edits a draft, how do those edits flow back into later drafts for the same payer or denial code?
- Which payer portals need browser automation, and how do you keep those submissions reliable?
- How do you attribute a recovery to Aegis for contingency pricing?

## Not verified

- Outcome figures on the website (8x faster turnaround, 35 fewer A/R days, 300-700 staff hours a month) are Aegis's own and not independently checked.
- The website's features, FAQ and careers pages returned a generic page when fetched, so their content was not read.
- Investor names come from logos on the homepage; no funding amount was found.

## Sources

- [https://aegishealth.us/](https://aegishealth.us/)
- [https://aegishealth.us/workflows/ar-denial-management](https://aegishealth.us/workflows/ar-denial-management)
- [https://aegishealth.us/pricing](https://aegishealth.us/pricing)
- [https://aegishealth.us/examples](https://aegishealth.us/examples)
- [https://aegishealth.us/blog](https://aegishealth.us/blog)
- [https://aegishealth.us/blog/how-healthcare-operations-use-ai-agents](https://aegishealth.us/blog/how-healthcare-operations-use-ai-agents)
- [https://www.ycombinator.com/companies/aegis](https://www.ycombinator.com/companies/aegis)
- [https://www.ycombinator.com/launches/NZg-aegis-ai-revenue-recovery-engine-for-healthcare-providers](https://www.ycombinator.com/launches/NZg-aegis-ai-revenue-recovery-engine-for-healthcare-providers)
- [https://www.forbes.com/councils/forbestechcouncil/2025/08/22/why-llms-struggle-with-healthcare-and-what-you-can-do-to-fix-it/](https://www.forbes.com/councils/forbestechcouncil/2025/08/22/why-llms-struggle-with-healthcare-and-what-you-can-do-to-fix-it/)
