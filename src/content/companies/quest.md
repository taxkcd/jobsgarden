---
title: "QUEST"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "quest"
generator: "job-garden: managed"
---

# QUEST

## At a glance

- **Website:** [https://questlab.pk](https://questlab.pk)
- **Careers:** [https://questlab.pk/careers](https://questlab.pk/careers)

## What it builds

Quest builds AI agents and end-to-end automations that turn client workflows into self-driving systems, and also offers training, consultancy, qualifications and audits, and engineers on demand. It serves clients it describes as global, from an office in Islamabad, Pakistan.

Industry and customers: AI and automation services; target customers are organisations seeking AI agents, workflow automation, secure systems consultancy and audits

Products:
- AI Agents & Automations
- Training and Consultancy
- Qualifications & Audits
- Engineers On-Demand

## Engineering

Building and deploying AI agents and automations, back-end services and front-end experiences for AI products, and an inference stack for LLM-based APIs, RAG pipelines and autonomous agents

Stack named on the pages:
- LLM-based APIs
- RAG pipelines
- autonomous agents

Teams and product areas:
- Full-Stack Engineer
- AI Engineer

## Hiring

Remote hiring: not stated

Recent developments the pages name:
- none named

## Evidence

- summary: https://questlab.pk — "We architect and deploy AI agents & end-to-end automations"
- stack: https://questlab.pk/careers — "LLM-based APIs, RAG pipelines, and autonomous agents"

## Overview

- **What it does:** An AI engineering lab and delivery company that builds agents, retrieval systems, voice assistants and full-stack apps for clients in pods it leads and manages.
- **The problem:** Making AI features last in production: agents and pipelines that are tested, evaluated and owned end to end.
- **Customers:** Clients in the United States, Australia, New Zealand and the Gulf (its own page).
- **Industry:** AI services and applied research
- **Location:** I-8 Markaz, Islamabad
- **Size:** 50+ engineers, leads and project managers (its own page)
- **Hiring:** Careers section lists no open roles and invites CVs anyway
- **Products:**
  - Delivery pods (solo or full)
  - LLM-Judge (open source evaluation server and Python client)

## Important links

- **Website:** [https://questlab.pk/](https://questlab.pk/)
- **Blog:** [https://questlab.pk/lab/testing-ai-agents](https://questlab.pk/lab/testing-ai-agents)
- **GitHub:** [https://github.com/QuestPK/LLM-Judge](https://github.com/QuestPK/LLM-Judge)

## Engineering and product

### What the company documents

- Tests agents in six layers: tools, steps, trajectory, task, adversarial and production. ([source](https://questlab.pk/lab/testing-ai-agents))
- Runs each test case several times and reports consistency (pass^k) rather than a single pass. ([source](https://questlab.pk/lab/testing-ai-agents))
- Built LLM-Judge: a locally hosted judge (Ollama) that compares new answers with a stored baseline, plus the quest-llm-judge Python client. ([source](https://questlab.pk/lab/testing-ai-agents))
- Started in 2015 as a university research lab; published work on search-based test generation and web application exploration. ([source](https://questlab.pk/))

### Concepts behind the product

- **Trajectory evaluation:** Their paper says a right answer reached by a risky route is still a failure.
- **pass^k reliability:** Their paper prefers consistency across runs to a best run.
- **Indirect prompt injection:** Their paper puts it inside the test suite.

### Hard problems worth understanding

- Answer quality drifting when an application changes model provider (why they built LLM-Judge).

### Engineering assumptions (inferred, not confirmed by the company)

- Python is a main language, given its published Python client.

## Learning resources

- [Testing AI agents before production (Quest Lab)](https://questlab.pk/lab/testing-ai-agents) (article): Their own method for agent evaluation.
- [RAG with and without a knowledge graph (Quest Lab)](https://questlab.pk/lab/rag-knowledge-graph) (article): When they think a graph is worth building.
- [LLM-Judge](https://github.com/QuestPK/LLM-Judge) (code): Their open-source regression judge.
- [tau-bench (Yao et al., 2024)](https://arxiv.org/abs/2406.12045) (paper): The simulated-user benchmark their paper cites for pass^k.

## Practical projects

### Intermediate: A trajectory test for a tool-using agent

- **Build:** A small agent with two tools and code checks over its traces that fail on a forbidden tool call even when the answer is right.
- **You would learn:** Layer 3 of their method: checking the path, not only the answer.
- **Why it relates:** Their testing paper

## Questions worth discussing

- How do they build an evaluation set from a client's real requests while keeping personal data out?
- Where do they draw the line between code checks and model judges on client projects?
- How does a solo pod get support from the lab on evaluation?

## Not verified

- A Jooble listing dated 2026-12-10 names an AI Engineer role; their own careers section says no open roles.

## Sources

- [https://questlab.pk/](https://questlab.pk/)
- [https://questlab.pk/lab/testing-ai-agents](https://questlab.pk/lab/testing-ai-agents)

## People found

Nobody named on the company's own pages.

## Roles tracked

- [AI Engineer](jobs/024-quest-ai-engineer)
