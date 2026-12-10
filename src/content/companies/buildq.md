---
title: "BuildQ"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "buildq"
generator: "job-garden: managed"
---

# BuildQ

## At a glance

- **Website:** [https://buildq.ai/](https://buildq.ai/)
- **Careers:** [https://buildq.ai/careers](https://buildq.ai/careers)

## What it builds

BuildQ builds AI-native software and services for capital-intensive infrastructure projects, mainly energy and data centers. Its platform collects and reviews project documents, surfaces risks and blockers, and its team plus an expert network move projects forward for developers, owners, investors and lenders.

Industry and customers: AI-native project advisory for energy and data center projects; customers are developers and operators, owners and asset managers, investors and lenders, tenants and offtakers, and legal counsel

Products:
- BuildQ Project OS™
- Development Services
- Transaction Services
- Third-Party Services Procurement

## Engineering

Agents and the product around them that find, cite and route contract terms to an expert; document understanding, retrieval, extraction, predictive risk and benchmarking models, agent architecture and evals; the customer-facing product and its platform

Stack named on the pages:
- Large Language Models
- Frontier model routing per task
- Specialized models for code, math, vision
- Agentic Harness

Teams and product areas:
- Founding AI/ML Engineer role: document understanding, retrieval, extraction, predictive risk and benchmarking models, agent architecture, evals
- Founding Engineer role: customer-facing product and the platform it runs on

## Hiring

Remote hiring: Both open roles are listed as Remote; the careers page lists "Remote" under what it offers; the job board entry says "REMOTE (PT to ET overlap preferred)"

Recent developments the pages name:
- none named

## Evidence

- summary: https://buildq.ai/ — "AI-native software and services for capital-intensive projects."
- size: https://buildq.ai/company — "BuildQ is a small team"
- stack: https://buildq.ai/ — "Frontier model routing per task"
- remote_hiring: https://buildq.ai/careers — "Remote"

## Overview

- **What it does:** BuildQ builds AI-native software and expert services for capital-intensive infrastructure projects (energy, data centers, commercial real estate). Its platform assembles a project's document record, extracts and cites terms, surfaces risks and blockers, and routes the work to human experts who sign off.
- **The problem:** Diligence, financing and development of infrastructure projects depend on reading large sets of contracts, permits and financial documents by hand, which is slow and error-prone; BuildQ aims to turn weeks of review into days while keeping every claim traceable to its source.
- **Customers:** Developers and operators, owners and asset managers, investors and lenders, tenants and offtakers, and legal counsel. Testimonials on the site name TensorWave, Height Capital Markets, PENTA Building Group, Saga Energy and Bluestem Energy Solutions.
- **Industry:** AI for infrastructure project finance and due diligence (energy, data centers, real estate)
- **Location:** Not stated on the company's own pages. The Techstars job board lists Las Vegas, NV and Stanford, CA. Open roles are remote (HN post: PT to ET overlap preferred).
- **Size:** The company page calls it 'a small team'; the Founding Engineer posting says the role joins 'our current two-person engineering team'. The Techstars job board lists 1-10 employees.
- **Funding:** The careers page describes the company as seed stage; no round amount or investors are stated on its own pages.
- **Hiring:** Founding Engineer (Remote, seed stage, $130k-$150k) and Founding AI/ML Engineer (Remote, $130k-$150k), per buildq.ai/careers.
- **Products:**
  - BuildQ Project OS: the platform behind each project (model-agnostic LLM layer, agentic harness, data integrations, project precedent knowledge, expert network, security and governance)
  - Development Services: support moving projects through development
  - Transaction Services: diligence and financing support for deals
  - Third-Party Services Procurement: sourcing outside services a project needs

## Important links

- **Website:** [https://buildq.ai/](https://buildq.ai/)
- **Careers:** [https://buildq.ai/careers](https://buildq.ai/careers)
- **Product:** [https://app.buildq.ai/login](https://app.buildq.ai/login)
- **Demo:** [https://buildq.ai/demo](https://buildq.ai/demo)
- **LinkedIn:** [https://www.linkedin.com/company/buildq](https://www.linkedin.com/company/buildq)

## People

- [Dylan Goss](people/dylan-goss) — CTO: Leads development of the BuildQ AI platform. The company page says he has a decade of startup experience, including scaling teams and products through NYSE listings, and specializes in designing AI pipelines and agentic orchestration frameworks, with a focus on production-grade AI that teams can trust in high-stakes settings.
- [Maryssa Barron](people/maryssa-barron) — Founder & CEO: Founded BuildQ to bring software, AI and project expertise to infrastructure execution. She has worked across the renewable energy project lifecycle in project finance, law and contracting, held renewable energy advisory roles at Edison Energy and LevelTen Energy, and was COO of a global independent power producer. Harvard bachelor's degree and Stanford Law J.D.; licensed attorney in Washington, D.C.
- [Harshan Jeyakumar](people/harshan-jeyakumar) — Head of Capital Markets: CFA charterholder with more than 20 years of project finance experience, advising developers and investors on transaction structuring, capital allocation, financial modeling, policy frameworks and risk management for clean energy projects.

## Engineering and product

### What the company documents

- Stack: Rails, Python, React, TypeScript, Postgres, AWS, and Hatchet for agent orchestration; they use Claude, OpenAI and Gemini models. ([source](https://buildq.ai/careers/founding-engineer))
- Every claim must trace to a source page and span; when evidence is missing the system returns 'not found' and routes the question to an expert. 'We'll ship a not found before we ship a confident wrong answer.' ([source](https://buildq.ai/careers/founding-engineer))
- An agent builds a deal's document set, extracts and cites terms and drafts diligence deep-dives; a human expert signs the final deliverable (goal: clear a deal in 40 minutes instead of 4 hours). ([source](https://buildq.ai/careers/founding-engineer))
- Changes are run as experiments with a hypothesis, a metric and a result; evals decide whether a change reaches a customer (example metric: recall on termination rights with no false-positive regression). ([source](https://buildq.ai/careers))
- AI/ML scope: document understanding, retrieval, extraction, predictive risk and benchmarking models, agent architecture and evals. The platform has processed 200,000+ documents across 1,100+ projects. ([source](https://buildq.ai/careers))
- Project OS is model-agnostic with per-task model routing, specialized models for code, math and vision, continuous model evaluation, provider redundancy and failover, and inference cost optimization. ([source](https://buildq.ai/))
- Customer data is encrypted in transit (TLS 1.2+) and at rest (AES-256), with BYOK for enterprise, configurable retention, no training on customer data, and SOC 2 Type 1. ([source](https://buildq.ai/security))

### Concepts behind the product

- **Grounded generation with span-level citations:** Every extracted term must link to a page and span, so the system must keep provenance from OCR through to the answer.
- **Abstention ('not found') and calibrated confidence:** The product prefers no answer to a confident wrong one, which needs a way to detect missing evidence.
- **Human-in-the-loop review:** An expert signs every deliverable; the reviewer workspace and routing decide how fast a deal clears.
- **Extraction evals: recall and false-positive rate per term:** Changes ship only if evals show no regression on each contract term type.
- **Durable workflow orchestration:** Agent runs over hundreds of documents need retries, state and observability (they use Hatchet).
- **Multi-tenant data isolation:** Data rooms hold confidential deal documents; isolation and audit are product requirements.

### Hard problems worth understanding

- Extracting legal terms reliably from scanned, amended and cross-referenced contracts where a later amendment overrides an earlier clause.
- Knowing when evidence is absent, rather than hallucinating, across a large document set.
- Building eval sets for niche contract terms with expert-labelled ground truth.
- Routing tasks across model providers while keeping cost, latency and output quality stable.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely needs OCR and layout-aware parsing because scanned amendments are named as a hard document type and citations point to page spans.
- Likely keeps a per-term extraction schema (e.g. termination rights, insurance provisions) because eval metrics are reported per term type.
- Probably uses Hatchet's durable workflows to make long multi-document agent runs retryable and resumable, since Hatchet persists execution history in Postgres.

## Learning resources

- [Founding Engineer posting (BuildQ careers)](https://buildq.ai/careers/founding-engineer) (docs): The clearest statement of their stack, grounding rule, expert sign-off and engineering culture.
- [Clean Power Hour EP323: Energy Projects Just Got Faster With AI](https://www.buzzsprout.com/1765472/episodes/18336119-energy-projects-just-got-faster-with-ai) (interview): The CEO walks through the product, its users and how agents and documents fit together.
- [Hatchet (open-source durable task queue)](https://github.com/hatchet-dev/hatchet) (code): The orchestration engine they name for agents; useful to understand how their agent runs are structured.
- [Enabling Large Language Models to Generate Text with Citations (ALCE)](https://arxiv.org/abs/2305.14627) (paper): A benchmark and metrics for whether LLM answers are actually supported by their citations, the core of BuildQ's grounding rule.
- [Claude Citations documentation](https://platform.claude.com/docs/en/build-with-claude/citations) (docs): Shows how one of the model providers they use returns exact supporting passages for document-grounded answers.

## Practical projects

### Intermediate: Cited contract-term extractor with abstention

- **Build:** Take a handful of public PPAs or leases, extract a few terms (termination rights, insurance) with an LLM, and require each answer to carry a page and character span; return 'not found' when no span supports it.
- **You would learn:** PDF parsing with page provenance, span verification, and designing abstention.
- **Why it relates:** Mirrors BuildQ's rule that every claim traces to a source page and span.

### Intermediate: Extraction eval harness

- **Build:** Hand-label 30 documents for 3 terms, then measure recall and false-positive rate per term for two prompts or models and report regressions.
- **You would learn:** How to build small labelled eval sets and gate changes on metrics.
- **Why it relates:** BuildQ ships changes only when evals show no regression on terms like termination rights.

### Advanced: Durable document-review workflow

- **Build:** Use Hatchet to run a multi-step pipeline (OCR, chunk, extract, verify, route low-confidence items to a review queue) that survives worker restarts.
- **You would learn:** Durable execution, retries and human-in-the-loop queues.
- **Why it relates:** Matches their named orchestration tool and expert routing.

## Questions worth discussing

- How do you decide that evidence is truly missing before returning 'not found', and how often do experts overturn it?
- How do you handle amendments that override clauses in an earlier agreement when citing a term?
- What does a span citation look like on a scanned page: OCR offsets, bounding boxes, or both?
- How are eval sets for each contract term built and kept current as experts review deals?
- What does Hatchet give you for agent runs that a plain job queue did not?

## Not verified

- Funding amount, date and investors: only aggregator sites and a Review Journal report (blocked, 403) mention a $100K FundNV investment and other figures; not confirmed from a primary source.
- Headquarters city is not stated on BuildQ's own pages (Las Vegas and Stanford come from the Techstars job board).
- No LinkedIn, GitHub or personal site links for the team are given on the company page.
- Dylan Goss's previous employers are not named on any source found.

## Sources

- [https://buildq.ai/](https://buildq.ai/)
- [https://buildq.ai/company](https://buildq.ai/company)
- [https://buildq.ai/careers](https://buildq.ai/careers)
- [https://buildq.ai/careers/founding-engineer](https://buildq.ai/careers/founding-engineer)
- [https://buildq.ai/security](https://buildq.ai/security)
- [https://news.ycombinator.com/item?id=50396245](https://news.ycombinator.com/item?id=50396245)
- [https://jobs.techstars.com/companies/buildq](https://jobs.techstars.com/companies/buildq)
- [https://www.buzzsprout.com/1765472/episodes/18336119-energy-projects-just-got-faster-with-ai](https://www.buzzsprout.com/1765472/episodes/18336119-energy-projects-just-got-faster-with-ai)
- [https://github.com/hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)
- [https://arxiv.org/abs/2305.14627](https://arxiv.org/abs/2305.14627)
- [https://platform.claude.com/docs/en/build-with-claude/citations](https://platform.claude.com/docs/en/build-with-claude/citations)
