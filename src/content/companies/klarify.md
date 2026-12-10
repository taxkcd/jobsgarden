---
title: "Klarify"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "klarify"
generator: "job-garden: managed"
---

# Klarify

## At a glance

- **Website:** [https://klarify.ca/](https://klarify.ca/)
- **Careers:** [https://jobs.ashbyhq.com/klarify](https://jobs.ashbyhq.com/klarify)

## Overview

- **What it does:** Klarify builds Klara, an AI assistant for therapists, counsellors and psychologists that handles the work around therapy: session notes, treatment plans, clinical letters, session prep, client worksheets and insurance claims, including contesting denials. Clinical outputs are drafts the therapist reviews and approves.
- **The problem:** Therapists, often working alone, spend a large share of their time on documentation and insurance paperwork, and insurers deny a sizeable share of claims while few denials are appealed; existing practice software stores data but does not act on it.
- **Customers:** Individual therapists, counsellors and psychologists and group practices/clinics, mainly in Canada and the US. The site reports 13,600 therapists (November 2026); YC's page says nearly 12,300.
- **Industry:** Healthtech / mental health practice software, AI documentation and insurance billing
- **Location:** San Francisco (YC profile); the about page says the product is 'Built and secured in Canada'. Health data is stored in AWS Montreal.
- **Size:** Team size: 3 (YC company page).
- **Funding:** Y Combinator, Spring 2026 batch (P26). No round amount found.
- **Hiring:** Careers page redirects to an Ashby job board (jobs.ashbyhq.com/klarify) that showed no open roles; YC lists 0 open jobs.
- **Products:**
  - AI Scribe: records, transcribes or takes a dictated summary and structures it into a note in 20+ formats (SOAP, DAP, BIRP, GIRP, EMDR, CBT, ACT, IFS, custom)
  - Documents: drafts treatment plans, referral letters, court and third-party letters and insurance forms for review
  - Insurance claim filing: pulls codes from notes, fills and submits claims, and contests denials
  - Session Prep and Mindmaps: themes, patterns and open threads per client
  - Client Resources: personalized reflection questions, worksheets and check-ins

## Important links

- **Website:** [https://klarify.ca/](https://klarify.ca/)
- **YC profile:** [https://www.ycombinator.com/companies/klarify](https://www.ycombinator.com/companies/klarify)
- **Documentation:** [https://intercom.help/klarify/en/](https://intercom.help/klarify/en/)
- **Careers:** [https://jobs.ashbyhq.com/klarify](https://jobs.ashbyhq.com/klarify)
- **LinkedIn:** [https://www.linkedin.com/company/klarifytherapy/](https://www.linkedin.com/company/klarifytherapy/)

## People

- [Moody Abdul](people/moody-abdul) — Founder & CEO: Second-time founder; previously founded Circleback.ai, an AI meeting-notes app, and earlier sold $20M in enterprise contracts at LinkedIn (per YC). Started Klarify after his own therapist described being overwhelmed by case notes. Hosts the Future of Therapy Podcast.
- [Alexander "Bergie" Bergholm](people/alexander-bergie-bergholm) — Founder & CTO: Built LLM infrastructure at Workday and holds a patent. UBC alumnus with a published UBC paper on computer vision for self-driving cars (PLAI research group), and earlier did deep learning research with the Finnish Defence Forces.
- [Zach M](people/zach-m) — Founding Engineer: Listed as Founding Engineer on Klarify's about page; no further background is given there.

## Engineering and product

### What the company documents

- Subprocessors: AWS (hosting, database, storage in Montreal), AWS Bedrock for AI processing (Canada/US, or EU/UK setting), Deepgram and AssemblyAI for transcription, Vercel for app hosting, Trigger.dev and Inngest for background jobs, Clerk for sign-in, Taiga Health for insurance claim submission, Upstash for caching/rate limits, PostHog and Mixpanel for analytics, Brave for the assistant's web search. ([source](https://klarify.ca/legal/subprocessors))
- Session data is stored in Montreal; the app and background jobs run in the US. Audio is deleted 14 days after recording by default (or once processed); recordings can only be opened by the therapist who made them; staff access client data only with written permission. ([source](https://klarify.ca/privacy))
- Session data is never used to train AI, sold or shared; claims compliance with HIPAA, PIPEDA, PHIPA and Quebec Law 25, with a BAA on every account. ([source](https://klarify.ca/privacy))
- AI processing of notes, mind maps, reports and assistant answers is temporary and not retained by the provider; European processing can be selected. ([source](https://klarify.ca/legal/privacy-policy))
- Klara drafts and the therapist reviews and sends; the agent submits claims and contests denials, and works in any language. ([source](https://www.ycombinator.com/launches/QKh-klarify-ai-agent-for-therapists))

### Concepts behind the product

- **Speech-to-text and diarization:** Session notes start from an accurate transcript that separates therapist and client.
- **Structured clinical note formats (SOAP, DAP, BIRP):** Notes must fit the format a clinician and payer expect.
- **CPT codes, claims (837) and denials/remittance (835):** Claim filing and appeals depend on correct codes and reading denial reasons.
- **Health data privacy law (HIPAA, PIPEDA, PHIPA, Law 25) and data residency:** Drives where data is stored, which regions process it and how long audio is kept.
- **Human-in-the-loop drafting:** Every clinical output is a draft the therapist approves.

### Hard problems worth understanding

- Faithful summarization of sensitive conversations without inventing clinical content.
- Keeping data in-region when transcription and LLM providers run in different jurisdictions.
- Generating appeals that address the payer's specific denial reason and medical necessity criteria.
- Supporting many note formats and languages with consistent quality.
- Evaluating note quality when the ground truth is a clinician's judgment.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely runs transcription first (Deepgram/AssemblyAI) and then template-driven LLM generation through Bedrock for each note format, given the subprocessors and 20+ formats.
- Denial appeals likely combine the claim's codes, the session note and payer-specific reasons into a drafted appeal letter, since claims are submitted through Taiga Health and drafts are reviewed by the therapist.
- Long-running work such as report generation probably runs as durable background jobs (Trigger.dev, Inngest), separate from the Vercel-hosted app.

## Learning resources

- [YC Launch: Klarify, AI Agent for Therapists](https://www.ycombinator.com/launches/QKh-klarify-ai-agent-for-therapists) (article): The founders' own statement of the problem and what the agent does.
- [Klarify Founder Moody Abdul: AI Should Handle the Busywork, Not the Therapy (TechTimes)](https://www.techtimes.com/articles/318205/20260611/klarify-founder-moody-abdul-ai-should-handle-busywork-not-therapy.htm) (interview): Explains the denial problem, retention figures and clinician control.
- [Future of Therapy Podcast, Ep. 22: Why the Most Important Therapy Skills Are the Ones AI Can't Do](https://futureoftherapy.transistor.fm/episodes/why-the-most-important-therapy-skills-are-the-ones-ai-can-t-do) (interview): Discusses recordings, privacy and where AI fits in a therapist's day.
- [Klarify subprocessors](https://klarify.ca/legal/subprocessors) (docs): The most concrete public view of their stack and data flow.
- [KFF: Claims Denials and Appeals in ACA Marketplace Plans in 2024](https://www.kff.org/private-insurance/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/) (article): Data behind the denial problem: about 19% of in-network claims denied, under 1% appealed.

## Practical projects

### Intermediate: Transcript-to-SOAP note generator

- **Build:** Take a public mock therapy transcript, transcribe the audio with a speech API, and generate SOAP and DAP notes where every statement links back to transcript lines.
- **You would learn:** Transcription, structured generation and checking for unsupported content.
- **Why it relates:** Mirrors Klara's AI Scribe and note formats.

### Advanced: Denial appeal drafter

- **Build:** Given a sample claim (codes), a session note and a denial reason code, draft an appeal letter that cites the note and the payer's criteria; flag cases where evidence is missing instead of writing a weak appeal.
- **You would learn:** Claim and denial data (CPT, CARC codes), evidence-based drafting and abstention.
- **Why it relates:** Klara files claims and contests denials as reviewable drafts.

## Questions worth discussing

- How do you check that a generated note contains nothing the client did not say in session?
- How does the denial workflow decide what evidence from notes to cite for a given denial reason?
- Why two transcription providers (Deepgram and AssemblyAI), and how do you choose between them per session?
- How do you evaluate note quality across 20+ formats and many languages?
- What did moving AI processing to Bedrock in-region change in latency or model choice?

## Not verified

- Funding amount beyond Y Combinator participation not found.
- YouTube launch video (K_xNXWnlf98) linked from the YC page could not be confirmed; a search turned up an unrelated 'Klarify' product commercial for a different company, so it is left out.
- Founding Engineer's full name is not given on the about page (listed as 'Zach M').
- Which LLMs run on Bedrock is not stated.
- User counts differ across sources (6,000, 8,000, 12,300, 13,600) by date.

## Sources

- [https://klarify.ca/](https://klarify.ca/)
- [https://klarify.ca/about](https://klarify.ca/about)
- [https://klarify.ca/privacy](https://klarify.ca/privacy)
- [https://klarify.ca/legal/privacy-policy](https://klarify.ca/legal/privacy-policy)
- [https://klarify.ca/legal/subprocessors](https://klarify.ca/legal/subprocessors)
- [https://jobs.ashbyhq.com/klarify](https://jobs.ashbyhq.com/klarify)
- [https://www.ycombinator.com/companies/klarify](https://www.ycombinator.com/companies/klarify)
- [https://www.ycombinator.com/launches/QKh-klarify-ai-agent-for-therapists](https://www.ycombinator.com/launches/QKh-klarify-ai-agent-for-therapists)
- [https://www.ycombinator.com/founders/303925-moody-abdul](https://www.ycombinator.com/founders/303925-moody-abdul)
- [https://www.ycombinator.com/founders/1977587-alexander-bergholm](https://www.ycombinator.com/founders/1977587-alexander-bergholm)
- [https://www.techtimes.com/articles/318205/20260611/klarify-founder-moody-abdul-ai-should-handle-busywork-not-therapy.htm](https://www.techtimes.com/articles/318205/20260611/klarify-founder-moody-abdul-ai-should-handle-busywork-not-therapy.htm)
- [https://futureoftherapy.transistor.fm/](https://futureoftherapy.transistor.fm/)
- [https://futureoftherapy.transistor.fm/episodes/why-the-most-important-therapy-skills-are-the-ones-ai-can-t-do](https://futureoftherapy.transistor.fm/episodes/why-the-most-important-therapy-skills-are-the-ones-ai-can-t-do)
- [https://www.kff.org/private-insurance/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/](https://www.kff.org/private-insurance/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/)
