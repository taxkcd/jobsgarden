---
title: "Erinys"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "erinys"
generator: "job-garden: managed"
---

# Erinys

## At a glance

- **Website:** [https://erinys.ai/](https://erinys.ai/)

## Overview

- **What it does:** Erinys launches and operates AI-native law firms: it provides the software, staff, back office, working capital and growth infrastructure for a lawyer to open a turnkey firm, while the lawyer owns the firm and makes the legal decisions. It also sells AI software to legal-aid nonprofits (casework assistant, voice agents, grant reporting).
- **The problem:** Lawyers spend much of their time running a practice (client acquisition, intake, staffing, billing, marketing) rather than on legal work, and starting a firm usually means trading a steady income for ownership. Existing legal software speeds up single tasks but leaves the firm model unchanged.
- **Customers:** Lawyers who want to start their own firm or convert an existing practice to an AI-native model; legal-aid nonprofits. An August 2026 trade-press article quoted the company describing itself as a plaintiff-side litigation firm network.
- **Industry:** Legal / legal tech, AI
- **Location:** San Francisco (YC profile)
- **Size:** Team size: 3 (YC profile).
- **Funding:** Y Combinator Summer 2026 batch; no other round found.
- **Hiring:** No jobs posted on the YC jobs page. The homepage says: "The engineers who can fix the slow thing work here."
- **Products:**
  - Turnkey AI-native law firm: client acquisition, intake and onboarding, case development, legal workflow and firm operations run by Erinys around the lawyer
  - Casework Assistant (nonprofits): reads case files and messages and drafts summaries, timelines, deadlines and first drafts, with key details linked back to their source
  - Voice Agents (nonprofits): answer calls, collect caller information, schedule and route callers following each organization's workflow
  - Grant Reporting (nonprofits): tracks grant requirements, gathers evidence and drafts funder reports for staff review

## Important links

- **Website:** [https://erinys.ai/](https://erinys.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/erinys](https://www.ycombinator.com/companies/erinys)
- **Product:** [https://erinys.ai/nonprofits](https://erinys.ai/nonprofits)
- **LinkedIn:** [https://www.linkedin.com/company/erinysai/](https://www.linkedin.com/company/erinysai/)

## People

- [Sasha Zyuzin](people/sasha-zyuzin) — Founder & CEO: Undergraduate researcher at the University of Maryland on IPv6 botnet detection, malware analysis and hardware security; taught an OSINT course at UMD and led its 1,800+ member cybersecurity club. Presented vulnerability discovery research (Tree-of-AST, LLM-guided dataflow analysis) at Black Hat USA 2025 and spoke at the SANS OSINT Summit 2025.
- [Matthew Pallan](people/matthew-pallan) — Founder & CTO: Led greenfield development at several organizations, directing engineering across product groups; engineered sub-290ns trading systems for HFT firms and worked in cybersecurity (exploitation and security systems). Scored 180 on the LSAT; studied Computer Science and Real Estate at UMD.
- [Jason Guo](people/jason-guo) — Founder: Experience across the stack, from industrial PLCs to kernel exploitation; computer engineering degree in progress at the University of Maryland.

## Engineering and product

### What the company documents

- Erinys builds its own technology, deploys it inside the firms it operates and improves it as those firms expose the next bottleneck; it does not license software and walk away. ([source](https://erinys.ai/))
- The operating loop it automates is named as client acquisition, intake and onboarding, case development, legal workflow and firm operations. ([source](https://erinys.ai/))
- The Casework Assistant produces summaries, timelines, deadlines and first drafts from case files and messages, and important details link back to their source; voice agents follow each organization's workflow; legal judgment stays with the attorneys. ([source](https://erinys.ai/nonprofits))
- The model is that AI produces the first pass on fact development, legal research, analysis and drafting under attorney supervision, while Erinys systems run the business side; the founders bring a security-first mindset from offensive security. ([source](https://www.ycombinator.com/launches/SaE-erinys-building-the-first-network-of-ai-native-law-firms))

### Concepts behind the product

- **Legal intake and conflict checks:** Every new matter starts with intake; deciding whether to take a case and checking conflicts is the first workflow a firm needs.
- **Citation-grounded summarization:** Their casework assistant links each key detail back to the source document, which lawyers need to trust a draft.
- **Voice agents for call handling:** They answer and route calls for legal organizations.
- **Attorney supervision and professional responsibility:** AI drafts the first pass but lawyers keep the judgment and liability; the workflow has to make review easy.
- **Security for privileged data:** Law firms hold privileged client information and the founders come from offensive security.

### Hard problems worth understanding

- Keeping AI output reviewable and attributable so the supervising lawyer can sign off quickly.
- Handling privileged and sensitive client data across several firms securely.
- Finding the next bottleneck in each firm's operating loop and building tools for it quickly (the nonprofit page says a week or less).
- Deadline and docket tracking where a miss has legal consequences.

### Engineering assumptions (inferred, not confirmed by the company)

- Intake likely combines voice agents, web forms and email triage feeding a matter-management system, since intake and onboarding is one stage of the loop they automate.
- Source-linked summaries suggest retrieval over case documents with citations kept at the span or page level.
- Running firms themselves probably means their tools are built around a few practice areas first (trade press mentions plaintiff-side litigation) rather than general legal software.

## Learning resources

- [Launch YC: Erinys - Building the first network of AI-native law firms](https://www.ycombinator.com/launches/SaE-erinys-building-the-first-network-of-ai-native-law-firms) (article): The founders' own description of the problem and the AI-first-pass model.
- [Erinys for nonprofits](https://erinys.ai/nonprofits) (docs): The most concrete product description: casework assistant, voice agents, grant reporting.
- [4 Legal Techs Join Y Combinator Summer '26 (Artificial Lawyer)](https://artificiallawyer.com/2026/08/10/4-legal-techs-join-y-combinator-summer-26) (article): Outside view of Erinys and the AI-native law firm trend.
- [AI-Native, Lawyer-Centered: Building the Law Firm of the Future (Stanford Law podcast)](https://law.stanford.edu/podcast/ai-native-lawyer-centered-building-the-law-firm-of-the-future/) (podcast): Background on the AI-native law firm model Erinys is building on.
- [Black Hat USA 2025: Tree-of-AST dataflow analysis](https://citation.thinkst.com/talk/98417) (talk): The CEO's security research; shows how the founders think about LLM-guided analysis.

## Practical projects

### Beginner: Source-linked case summary

- **Build:** Take a handful of public court filings, have an LLM produce a timeline of events and deadlines where every line cites the page and quote it came from, and check each citation programmatically.
- **You would learn:** Grounded summarization and citation verification.
- **Why it relates:** Their casework assistant links important details back to their source.

### Intermediate: Legal intake triage

- **Build:** Build an intake flow that takes a call transcript or web form, extracts parties, dates and claim type, flags a possible conflict against a small client list, and routes the matter to a lawyer with a short memo.
- **You would learn:** Structured extraction, routing rules and human sign-off.
- **Why it relates:** Intake and onboarding is one stage of the operating loop Erinys runs for its firms.

### Advanced: Deadline engine with audit trail

- **Build:** Compute filing deadlines from events using a small set of court rules, keep every computed deadline linked to the rule and the source document, and alert on changes when a new filing arrives.
- **You would learn:** Rule engines, provenance and change detection.
- **Why it relates:** Deadlines are among the outputs of their casework assistant, and missing one has legal consequences.

## Questions worth discussing

- Which stage of the operating loop (acquisition, intake, case development, legal workflow, firm operations) has been the biggest bottleneck so far?
- How does a supervising lawyer review an AI first pass, and what does the review screen show?
- How is client data separated between the firms Erinys operates?
- Which practice areas do the first firms cover, and does that shape the tooling?
- How do you decide when a recurring bottleneck becomes a tool you build?

## Not verified

- Trade press (Artificial Lawyer) and Dealroom describe the focus as plaintiff-side litigation or False Claims Act work; the current site does not say this.
- No funding amount beyond the YC batch was found.
- No personal LinkedIn, GitHub or website links for the founders are listed on the YC page.
- The Black Hat talk details come from third-party listings, not the official Black Hat archive.

## Sources

- [https://erinys.ai/](https://erinys.ai/)
- [https://erinys.ai/nonprofits](https://erinys.ai/nonprofits)
- [https://www.ycombinator.com/companies/erinys](https://www.ycombinator.com/companies/erinys)
- [https://www.ycombinator.com/companies/erinys/jobs](https://www.ycombinator.com/companies/erinys/jobs)
- [https://www.ycombinator.com/launches/SaE-erinys-building-the-first-network-of-ai-native-law-firms](https://www.ycombinator.com/launches/SaE-erinys-building-the-first-network-of-ai-native-law-firms)
- [https://artificiallawyer.com/2026/08/10/4-legal-techs-join-y-combinator-summer-26](https://artificiallawyer.com/2026/08/10/4-legal-techs-join-y-combinator-summer-26)
- [https://citation.thinkst.com/talk/98417](https://citation.thinkst.com/talk/98417)
