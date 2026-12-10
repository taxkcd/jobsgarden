---
title: "Leeroo"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "leeroo"
generator: "job-garden: managed"
---

# Leeroo

## At a glance

- **Website:** [https://www.leeroo.com/](https://www.leeroo.com/)
- **Careers:** [https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer](https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer)

## Overview

- **What it does:** Leeroo builds Uniforge, a platform that connects read-only to a company's systems (CRM, ERP, ticketing, billing, warehouses), resolves the records into a 'living model' of the business, and runs AI agents on that model to find and act on revenue, churn risk and waste, with optional approvals and an audit log.
- **The problem:** General-purpose AI agents plateau in specialised work because they cannot learn from a company's private data, processes and feedback; enterprise data is also scattered across many systems.
- **Customers:** Enterprises; the YC launch asked for pilot partners in banking, finance and healthcare. No paying customers are named on the site.
- **Industry:** Enterprise AI / continuously learning AI agents and data platforms
- **Location:** London, United Kingdom; Founding Engineer role is London or remote in compatible time zones
- **Size:** Team size: 2 (YC company page)
- **Funding:** Y Combinator, Spring 2025 batch (YC company page). Round amount not stated.
- **Hiring:** YC jobs page lists: Founding Engineer (London or remote); Research Scientist Intern – PhD (AI Agentic Systems) (London or remote).
- **Products:**
  - Uniforge: connects to enterprise systems and builds a living model (entity graph, lineage, operational knowledge, event memory, skill library) that agents act on
  - Action agents: billing integrity, data quality, churn sentinel, cross-sell, contract leakage, fraud sentinel
  - Kapso: the engine; an open framework for autonomous program synthesis and optimisation (paper on arXiv, 2026)
  - Leeroopedia: an ML knowledge wiki the company links from its site

## Important links

- **Website:** [https://www.leeroo.com/](https://www.leeroo.com/)
- **YC profile:** [https://www.ycombinator.com/companies/leeroo](https://www.ycombinator.com/companies/leeroo)
- **Careers:** [https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer](https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer)
- **Product:** [https://www.leeroo.com/product](https://www.leeroo.com/product)
- **Contact:** [https://leeroo.com/contact-us](https://leeroo.com/contact-us)
- **LinkedIn:** [https://www.linkedin.com/company/leeroo](https://www.linkedin.com/company/leeroo)

## People

- [Majid Yazdani](people/majid-yazdani) — Co-founder & CEO: PhD in machine learning from EPFL. He was a staff scientist at Meta AI, where he co-developed Neural Databases (answering database-style queries over text with transformers), and at LinkedIn AI, then VP of Research & Technology at BYJU'S. Earlier research roles at the University of Geneva and the Idiap Research Institute.
- [Alireza Mohammadshahi](people/alireza-mohammadshahi) — Co-founder & Chief Scientist: PhD in computer science/AI from EPFL. At Meta AI he built an LLM-as-a-judge evaluation pipeline, and at NAVER LABS a compact, massively multilingual translation model compressed about 40x; his open-source models passed one million Hugging Face downloads. Earlier work at the University of Zurich on decoding for translation and at Idiap on encoding structured data in LLMs.

## Engineering and product

### What the company documents

- Learning agents (entity resolution, lineage mapping, process mining, event learning, skill learning, LoRA training) build a living model holding an entity graph, lineage graph, operational knowledge, event memory, a skill library and a LoRA store; action agents then work on it. ([source](https://www.leeroo.com/product))
- Entity resolution across systems uses frontier models rather than hand-written matching rules; answers carry confidence scores and data provenance. ([source](https://www.leeroo.com/product))
- Deployment runs in the customer's VPC on AWS, Azure or GCP with read-only connections, or fully on-premises and air-gapped with local models fine-tuned to the business. ([source](https://www.leeroo.com/))
- Interactions become training data: agents learn from codebases, docs, videos, their own experience and user feedback, consolidate that learning overnight, and collaborate asynchronously as a multi-agent workforce. ([source](https://www.ycombinator.com/launches/NdI-leeroo-trainable-ai-agents))
- KAPSO treats code synthesis as one step in an optimisation loop: a git-based experimentation engine stores each attempt as a branch, a knowledge system indexes repositories, docs and papers, and a memory layer keeps lessons from past runs; evaluated on MLE-Bench and ALE-Bench. ([source](https://arxiv.org/abs/2601.21526))
- Leeroo appears on OpenAI's MLE-bench leaderboard (entry dated 2025-12-07). ([source](https://github.com/openai/mle-bench))
- The Founding Engineer connects Leeroo's continuously learning agents to customer systems and data sources, and the role asks for agent frameworks, vector databases, retrieval workflows and Python. ([source](https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer))

### Concepts behind the product

- **Entity resolution:** Unifying the same customer or account across CRM, billing and ERP is the first step of their living model.
- **Data lineage and process mining:** Two of the learning agents map how data flows and how work actually runs.
- **Evaluation-driven program search:** KAPSO generates, runs and scores candidate code until it works, rather than generating once.
- **LoRA fine-tuning:** Their on-prem mode uses local models adapted to each business.
- **Agent memory and continual learning:** Their agents consolidate experience and feedback over time instead of staying static.

### Hard problems worth understanding

- Resolving entities across messy enterprise systems with model-based matching while keeping precision high and explaining each match.
- Letting agents learn continuously from feedback without drifting or learning from wrong signals.
- Scoring candidate agents objectively when business goals (churn, revenue leakage) are slow or noisy to measure.
- Running the same platform with frontier models in a VPC and with small local models fully air-gapped.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely relies on per-customer LoRA adapters for the sovereign mode, since the product lists a LoRA store and local fine-tuned models; how adapters are trained and selected is not documented.
- Likely needs an evaluator for each agent the research loop searches over (KAPSO takes an evaluation method as input), so defining measurable goals per customer is probably part of deployment work.

## Learning resources

- [Leeroo launch on YC: Trainable AI Agents](https://www.ycombinator.com/launches/NdI-leeroo-trainable-ai-agents) (article): The founders' own account of the problem, the learning loop and their backgrounds.
- [Leeroo Continuous Learning Agents](https://www.youtube.com/watch?v=ONHTKTB7Dik) (video): Demo video linked from their YC launch.
- [KAPSO: A Knowledge-grounded framework for Autonomous Program Synthesis and Optimization](https://arxiv.org/abs/2601.21526) (paper): The founders' paper on the engine behind their agents.
- [MLE-bench (OpenAI)](https://github.com/openai/mle-bench) (code): The benchmark Leeroo reports results on; shows how ML-engineering agents are evaluated.
- [Database Reasoning Over Text](https://arxiv.org/abs/2106.01074) (paper): Majid Yazdani's Meta AI work on querying facts held as text, close to building a model of a business from records.
- [Leeroo product page](https://www.leeroo.com/product) (docs): Their own description of the learning agents, action agents and deployment.

## Practical projects

### Intermediate: Cross-system entity resolution

- **Build:** Take two public datasets that describe the same companies with different names and fields, and match them using blocking plus an LLM judge, reporting precision, recall and a confidence score per match.
- **You would learn:** Entity resolution, blocking, LLM-based matching and calibration.
- **Why it relates:** Mirrors their entity-resolution agent that builds the living model without hand-written rules.

### Intermediate: Billing-integrity checker

- **Build:** Generate synthetic contracts, usage records and invoices with injected errors, and build an agent that finds mismatches, ranks them by dollar value and writes an audit log.
- **You would learn:** Reconciliation logic, ranking findings and audit trails.
- **Why it relates:** Matches their billing-integrity and contract-leakage agents.

### Advanced: Evaluate-and-iterate code agent

- **Build:** Build a loop that, given a Kaggle-style task and a scoring script, generates code, runs it, stores each attempt as a git branch, and feeds the score and errors back into the next attempt.
- **You would learn:** Evaluation-driven program search, experiment tracking and agent memory.
- **Why it relates:** A small version of the KAPSO design behind their engine.

## Questions worth discussing

- How do you measure the quality of model-based entity resolution for a new customer when there is no labelled ground truth?
- What does 'consolidate learning overnight' do in practice: update memory and skills, train LoRA adapters, or both?
- How does the KAPSO-style search pick an evaluator for business agents like churn or billing integrity, where outcomes are slow to observe?
- How do confidence scores and provenance travel from the entity graph into an agent's finding?
- What changes in the agents between the VPC mode with frontier models and the air-gapped mode with local models?

## Not verified

- Funding amount and investors beyond Y Combinator (Spring 2025) not verified; a third-party listing mentions a seed round but it was not confirmed from a primary source.
- Third co-founder 'Arshad' (CTO) is named in the YC launch post without a surname or profile; not profiled here.
- Kapso GitHub repository linked from the site returned 404 and the Leeroo-AI GitHub organisation shows no public repositories; Leeroopedia did not resolve.
- Benchmark and download claims on the site (No.1 open-source on MLE-Bench, No.1 on RelBench, 1.5M downloads) are self-reported; only an MLE-bench leaderboard entry was confirmed.
- Founding year not stated on the YC page.

## Sources

- [https://www.leeroo.com/](https://www.leeroo.com/)
- [https://www.leeroo.com/product](https://www.leeroo.com/product)
- [https://www.leeroo.com/company](https://www.leeroo.com/company)
- [https://www.ycombinator.com/companies/leeroo](https://www.ycombinator.com/companies/leeroo)
- [https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer](https://www.ycombinator.com/companies/leeroo/jobs/EN35UC5-founding-engineer)
- [https://www.ycombinator.com/launches/NdI-leeroo-trainable-ai-agents](https://www.ycombinator.com/launches/NdI-leeroo-trainable-ai-agents)
- [https://www.ycombinator.com/founders/1604873-majid-yazdani](https://www.ycombinator.com/founders/1604873-majid-yazdani)
- [https://www.ycombinator.com/founders/1926891-alireza-mohammadshahi](https://www.ycombinator.com/founders/1926891-alireza-mohammadshahi)
- [https://huggingface.co/leeroo](https://huggingface.co/leeroo)
- [https://arxiv.org/abs/2601.21526](https://arxiv.org/abs/2601.21526)
- [https://arxiv.org/abs/2106.01074](https://arxiv.org/abs/2106.01074)
- [https://github.com/openai/mle-bench](https://github.com/openai/mle-bench)
- [https://www.youtube.com/watch?v=ONHTKTB7Dik](https://www.youtube.com/watch?v=ONHTKTB7Dik)
