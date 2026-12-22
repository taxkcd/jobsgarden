---
title: "Robor"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "robor"
generator: "job-garden: managed"
---

# Robor

## At a glance

- **Website:** [https://robor.systems/](https://robor.systems/)

## Overview

- **What it does:** A small Islamabad software studio that builds cloud web applications, embedded/IoT projects and data pipelines for startup clients.
- **The problem:** Startups need scalable cloud products built and maintained without an in-house team.
- **Customers:** Startups in New Zealand, Austria and elsewhere in Europe (Premium Voices, Kontractory, Odown).
- **Industry:** Software services
- **Location:** Islamabad, Pakistan
- **Size:** 2-9 employees (Clutch)
- **Funding:** Not stated; founded 2020 (Clutch)
- **Hiring:** No open roles listed; the site invites resumes for future openings.
- **Products:**
  - SaaS development (Next.js, Node.js, AWS Amplify)
  - Embedded systems and IoT
  - Data engineering for ML applications

## Important links

- **Website:** [https://robor.systems/](https://robor.systems/)
- **Product:** [https://robor.systems/clients](https://robor.systems/clients)
- **GitHub:** [https://github.com/robor-systems](https://github.com/robor-systems)

## Engineering and product

### What the company documents

- For Premium Voices they built a Next.js and TypeScript app that turns marketing text into natural voices, caching each paragraph's audio on AWS S3 to avoid repeated text-to-speech calls. ([source](https://robor.systems/clients/premium-voices))
- The Premium Voices stack is Next.js, Tailwind, Node.js, AWS Amplify, Cognito, AppSync, DynamoDB and S3. ([source](https://robor.systems/clients/premium-voices))
- For Kontractory they built a contract-questionnaire CMS on top of Sanity rather than from scratch, so admins configure questionnaires and users get contracts generated in real time. ([source](https://robor.systems/clients/kontractory))
- Odown is a GDPR-focused uptime monitoring service for web apps and APIs that they redesigned and maintain. ([source](https://robor.systems/clients/odown))
- Their public GitHub holds Agoric smart-contract work (an AMM, an AMM curve, ticketing, an NFT card store) and scrapers. ([source](https://github.com/robor-systems))
- Clutch lists them as founded in 2020 with 2-9 employees, mostly web development, with AWS applications and analytics work. ([source](https://clutch.co/profile/robor-systems))

### Concepts behind the product

- **Content-addressed caching:** Caching audio per paragraph means a key per paragraph's text and voice; changing one word must miss the cache only for that paragraph.
- **AWS Amplify and AppSync (GraphQL):** Their standard serverless stack.
- **Headless CMS (Sanity):** How they built a configurable questionnaire system quickly.

### Hard problems worth understanding

- Keeping text-to-speech costs low while edits invalidate cached audio
- Modelling contract variations as configurable questionnaires
- Small-team delivery across many client stacks

### Engineering assumptions (inferred, not confirmed by the company)

- Most client work is serverless AWS (Amplify, AppSync, DynamoDB).
- The founders' names are not published on the site.

## Learning resources

- [Premium Voices case study](https://robor.systems/clients/premium-voices) (article): The S3 caching design and their stack.
- [Kontractory case study](https://robor.systems/clients/kontractory) (article): Why they built on an open-source CMS.
- [AWS Amplify documentation](https://docs.amplify.aws/) (docs): The framework under most of their client apps.
- [Sanity documentation](https://www.sanity.io/docs) (docs): The CMS behind Kontractory.
- [Robor on GitHub](https://github.com/robor-systems) (code): Their public code, including the Agoric work.

## Practical projects

### Beginner: Paragraph audio cache

- **Build:** Split text into paragraphs, hash each with its voice settings, and only call a text-to-speech API for paragraphs not in an S3 (or local) cache.
- **You would learn:** Cache keys, invalidation
- **Why it relates:** Premium Voices caching

### Intermediate: Questionnaire-driven document generator

- **Build:** Admins define questions and branches in a headless CMS; answers fill a contract template in real time.
- **You would learn:** Schema design, templating
- **Why it relates:** Kontractory's contract generator

## Questions worth discussing

- How does the Premium Voices cache handle a one-word edit to a paragraph?
- Which kinds of projects make up most of the work now: SaaS, IoT or data?
- How large is the team and who leads engineering?

## Not verified

- Founders and leadership
- Current client list and team size beyond Clutch's range

## Sources

- [https://robor.systems/](https://robor.systems/)
- [https://robor.systems/clients](https://robor.systems/clients)
- [https://robor.systems/clients/premium-voices](https://robor.systems/clients/premium-voices)
- [https://robor.systems/clients/kontractory](https://robor.systems/clients/kontractory)
- [https://robor.systems/clients/odown](https://robor.systems/clients/odown)
- [https://github.com/robor-systems](https://github.com/robor-systems)
- [https://clutch.co/profile/robor-systems](https://clutch.co/profile/robor-systems)

## People found

Nobody named on the company's own pages.
