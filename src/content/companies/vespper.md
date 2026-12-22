---
title: "Vespper"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "vespper"
generator: "job-garden: managed"
---

# Vespper

## At a glance

- **Website:** [https://vespper.com/](https://vespper.com/)

## Overview

- **What it does:** A DOCX MCP server that lets AI agents read, search and edit Microsoft Word documents through clean HTML, with a fine-tuned model that reconciles edits back into the original file as tracked changes.
- **The problem:** A .docx is a ZIP of verbose OOXML; agents spend their context on Word mechanics (runs, numbering, styles) instead of the task, and teams maintain complex in-house harnesses.
- **Customers:** Teams building agents for legal, compliance, regulatory, finance and healthcare documents.
- **Industry:** Developer tools, document AI
- **Location:** Tel Aviv-Yafo, Israel; fully remote team
- **Size:** 2 (YC profile)
- **Funding:** Y Combinator, Fall 2024 batch
- **Hiring:** No open roles listed on YC (0 jobs).
- **Products:**
  - Vespper DOCX MCP (hosted)
  - vespper-mcp local server for Claude Code, Cursor, Codex and others
  - Live editing and suggestion mode in Word and ONLYOFFICE
  - Open-source examples: Word add-in, ONLYOFFICE plugin, docx-editor app

## Important links

- **Website:** [https://vespper.com/](https://vespper.com/)
- **Documentation:** [https://docs.vespper.com](https://docs.vespper.com)
- **GitHub:** [https://github.com/vespperhq](https://github.com/vespperhq)
- **Blog:** [https://vespper.com/blog](https://vespper.com/blog)
- **YC profile:** [https://www.ycombinator.com/companies/vespper](https://www.ycombinator.com/companies/vespper)
- **LinkedIn:** [https://www.linkedin.com/company/vespper](https://www.linkedin.com/company/vespper)

## People

- [Topaz Turkenitz](people/topaz-turkenitz) — Co-founder and CEO: Background in computer science and design; at Snyk led the company's top growth experiment and the project that won a Fortune 500 bank; earlier drove product work at 99designs.
- [Dudu Lasry](people/dudu-lasry) — Co-founder and CTO: Software engineer with over seven years of experience, previously at Google, Viz.ai and SafeBreach; works on document infrastructure for AI agents.

## Engineering and product

### What the company documents

- Agents read the document as HTML and send back the HTML they want; a model trained for the task writes the matching OOXML for each changed block, then Vespper computes tracked changes and patches the original file. ([source](https://vespper.com/compare/docx-skill))
- The hosted service uses document sessions with three tools, read_document, search_document and edit_document; new edits are tracked by default. ([source](https://vespper.com/llms.txt))
- Live editing streams an agent's edits into a document open in Word or ONLYOFFICE, applied directly or proposed as suggestions the user accepts. ([source](https://vespper.com/llms.txt))
- On their 279-task benchmark with GPT 5.6 Sol, Vespper cost $0.054 per task vs $0.157 for the DOCX skill, with 81.4% vs 78.1% accuracy and 14.6 s vs 51.5 s median latency; the skill did better on headers and footers. ([source](https://vespper.com/compare/docx-skill))
- They chose round-tripping through HTML over low-level SDKs and opinionated MCPs, inspired by infrastructure-as-code reconciliation. ([source](https://vespper.com/blog/launching-vespper-docx-mcp))
- An earlier Vespper launch was a 24/7 AI on-call engineer triggered by alerts. ([source](https://www.ycombinator.com/companies/vespper))

### Concepts behind the product

- **OOXML structure (document.xml, styles, numbering, runs):** The format their reconciler hides from agents.
- **Reconciliation (desired state vs current state):** Their design borrows it from infrastructure as code.
- **Word tracked changes (w:ins, w:del):** Edits come back as native revisions.
- **MCP sessions and tools:** How agents connect.

### Hard problems worth understanding

- Lossless round-tripping of styles, lists and tables
- Tracked-change management (their lowest-scoring category after headers)
- Image insertion (not yet supported)
- Security for sensitive documents (SOC 2 in progress, self-hosting for enterprise)

### Engineering assumptions (inferred, not confirmed by the company)

- Integration examples and SDKs (TypeScript and Python) are likely maintained by the two founders alongside the model work.

## Learning resources

- [Launching Vespper DOCX MCP](https://vespper.com/blog/launching-vespper-docx-mcp) (article): The problem, alternatives, reconciler and evaluation in depth.
- [Vespper vs the DOCX skill](https://vespper.com/compare/docx-skill) (article): Benchmark by task type and how the reconciler differs from scripts.
- [Vespper llms.txt guides](https://vespper.com/llms.txt) (docs): Index of their guides: sessions, formatting, tracked changes, Word add-in.
- [Vespper examples on GitHub](https://github.com/vespperhq/examples) (code): Open-source integration templates.
- [python-docx documentation](https://python-docx.readthedocs.io/) (docs): The low-level library they compare against.

## Practical projects

### Beginner: Inspect a .docx

- **Build:** Unzip a Word file, print document.xml paragraphs with their runs, and count tokens of XML vs visible text.
- **You would learn:** OOXML basics
- **Why it relates:** The problem their blog describes

### Intermediate: Suggestion-mode chat for docx-editor

- **Build:** Run their EigenPal docx-editor example, have an agent propose edits, and show them as suggestions the user accepts before they apply.
- **You would learn:** MCP sessions, review flows
- **Why it relates:** Their suggestion mode and open-source examples

### Advanced: Tracked-change diff

- **Build:** Given an original and edited paragraph, emit w:ins/w:del runs that preserve the original run formatting.
- **You would learn:** Diffing, OOXML revisions
- **Why it relates:** Their reconciler's tracked changes

## Questions worth discussing

- In suggestion mode, what happens if the user edits the document between the agent's suggestion and accepting it?
- How do you evaluate the reconciler separately from the agent?
- Which integration (Word, ONLYOFFICE, docx-editor) do customers use most?
- What is next after image insertion?

## Not verified

- Customer names
- Funding beyond YC

## Sources

- [https://vespper.com/](https://vespper.com/)
- [https://vespper.com/about](https://vespper.com/about)
- [https://vespper.com/blog/launching-vespper-docx-mcp](https://vespper.com/blog/launching-vespper-docx-mcp)
- [https://vespper.com/compare/docx-skill](https://vespper.com/compare/docx-skill)
- [https://vespper.com/llms.txt](https://vespper.com/llms.txt)
- [https://www.ycombinator.com/companies/vespper](https://www.ycombinator.com/companies/vespper)
