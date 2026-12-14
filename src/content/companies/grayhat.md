---
title: "Grayhat"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "grayhat"
generator: "job-garden: managed"
---

# Grayhat

## At a glance

- **Website:** [https://grayhat.studio](https://grayhat.studio)
- **Careers:** [https://grayhat.studio/careers](https://grayhat.studio/careers)

## Overview

- **What it does:** Grayhat (Grayhat Developers Pvt Ltd) is a design, engineering and AI delivery studio that builds software for clients worldwide, from startup apps to full enterprise systems. Recent work centres on self-hosted ERPs built on ERPNext and Frappe with an AI layer on top, alongside web platforms, games and its own open-source tools and products.
- **The problem:** Businesses running on spreadsheets, chat conversations or ageing custom systems need one maintainable platform, often on their own infrastructure, and want AI over their own data without sending it to outside clouds.
- **Customers:** Clients in Pakistan, the Gulf, the UK, Australia and North America, from agencies and startups to textile and aviation businesses (the site lists them on its clients page).
- **Industry:** Software services: enterprise systems/ERP, AI applications, web platforms and games
- **Location:** Islamabad (DHA Phase 2), Pakistan
- **Size:** 17 people on the public team page (December 2026), including the CEO, a director, an engineering manager, a project manager, six software engineers, QA, design, finance and three commission-based business partners.
- **Funding:** Not stated; established 2022.
- **Hiring:** The careers page lists past roles (Software Engineer 1 DevOps, Product Designer, Marketing Specialist, Junior QA Analyst), all closed as of December 2026; roles are full-time and on-site.
- **Products:**
  - Client ERPs on ERPNext/Frappe, e.g. a textile brokerage ERP rebuilt from a nine-year-old custom system, and an air-gapped aviation procurement ERP with a self-hosted AI chat and OCR/LLM modules for supplier RFQs
  - Work Stack: a self-hosted LibreChat setup with a local model and agents for Outline, Plane and ERPNext (companion to their IAAI-27 paper)
  - VidXP: an open-source, local-first video search engine (speech, scene and action search) usable by AI agents
  - Disjoint: a spatial virtual space that runs as a Discord Activity
  - Open-source Frappe apps: access grants, Restic backups, overtime management

## Important links

- **Website:** [https://grayhat.studio/](https://grayhat.studio/)
- **Careers:** [https://grayhat.studio/careers](https://grayhat.studio/careers)
- **GitHub:** [https://github.com/grayhatdevelopers](https://github.com/grayhatdevelopers)
- **Blog:** [https://grayhat.studio/blog](https://grayhat.studio/blog)
- **Contact:** [https://grayhat.studio/contact](https://grayhat.studio/contact)
- **Product:** [https://grayhat.studio/disjoint](https://grayhat.studio/disjoint)
- **LinkedIn:** [https://www.linkedin.com/company/grayhatpk/](https://www.linkedin.com/company/grayhatpk/)

## People

- [Saad Ahmed Bazaz](people/saad-ahmed-bazaz) — Chief Executive Officer: CEO since Grayhat's start in 2022. First author of 'A Multilingual Python Programming Language' (arXiv 2025) and of the IAAI-27 experience report 'Create Your Own Work Stack: Deploying Self-Hosted AI and Tooling in a Tech Startup'; co-author of Grayhat's automated dubbing and facial synchronization research (DeepDub).

## Engineering and product

### What the company documents

- The aviation procurement ERP is deployed fully on-premises in an air-gapped environment, with a self-hosted ChatGPT-like AI layer over organizational data and OCR/LLM modules that read incoming documents and help operators prepare supplier RFQs; no dependence on external cloud services. ([source](https://grayhat.studio/projects/aviation-procurement-erp))
- The textile ERP replaced a custom system in development for nine years; it was rebuilt in five months on ERPNext and Frappe, starting with reverse-engineering the legacy workflows, permissions, reports and business rules, and is self-hosted on the client's infrastructure. ([source](https://grayhat.studio/projects/textile-industry-erp))
- Work Stack runs LibreChat with a router agent and tool agents for Outline, Plane and ERPNext over MCP servers, on a local model (llama.cpp behind LiteLLM); each person signs in to each tool as themselves so the model only sees what that person can see. ([source](https://github.com/grayhatdevelopers/work-stack))
- frappe_access_grants lets chosen roles see past a Frappe User Permission on chosen document types by generating managed User Permission rows, with time-limited Access Requests; CI tests against a pinned ERPNext image on Frappe v16. ([source](https://github.com/grayhatdevelopers/frappe_access_grants))
- VidXP is a local-first video search engine (speech, sound, scene and action search, actor grouping) shipped as a desktop app, a PyPI package and a container, with a connection for AI agents. ([source](https://github.com/grayhatdevelopers/vidxp))
- The tech radar lists React, Next.js, Node.js and TypeScript as Adopt for production web work. ([source](https://grayhat.studio/tech-radar))
- The site publishes machine-readable llms.txt pages and a versioned public API for team, jobs and projects. ([source](https://grayhat.studio/research))

### Concepts behind the product

- **ERPNext and the Frappe framework:** The base of their recent ERP projects and open-source apps.
- **Model Context Protocol (MCP):** How Work Stack's agents reach Outline, Plane and ERPNext.
- **Local LLM serving (llama.cpp, LiteLLM):** Their AI layers run on the client's own hardware.
- **Row-level permissions in ERPs:** Frappe User Permissions decide what each user, and an AI acting for them, may see.
- **Document OCR and extraction for procurement:** Used to prepare supplier RFQs from incoming documents.
- **Legacy system migration:** The textile ERP began by reverse-engineering nine years of business rules.

### Hard problems worth understanding

- Giving an AI chat access to ERP data without exposing records a user should not see.
- Running useful models in air-gapped environments on limited GPUs.
- Reproducing years of undocumented business rules when replacing a legacy system.
- Keeping self-hosted stacks (backups, upgrades) maintainable for clients without cloud services.
- Small team spread across client work, research and its own products.

### Engineering assumptions (inferred, not confirmed by the company)

- The AI layer on client ERPs probably reuses the Work Stack pattern (LibreChat, local model, MCP connection to ERPNext), given the same team built both.
- Permissions are likely the hardest part of putting chat over ERP data, which may be why they built and published an access-grants module.
- Air-gapped deployments imply local models sized to client hardware and offline update procedures.

## Learning resources

- [Work Stack (companion to 'Create Your Own Work Stack', IAAI-27)](https://github.com/grayhatdevelopers/work-stack) (code): Their reference setup for self-hosted AI over company tools, with per-user permissions.
- [Frappe Access Grants](https://github.com/grayhatdevelopers/frappe_access_grants) (code): Shows how they handle role-based visibility in ERPNext.
- [ERP for Aviation Procurement (project page)](https://grayhat.studio/projects/aviation-procurement-erp) (article): Their air-gapped ERP with an AI layer and OCR/LLM RFQ modules.
- [ERP for Textile Brokerage (project page)](https://grayhat.studio/projects/textile-industry-erp) (article): How they approach a legacy-to-ERPNext rebuild.
- [A Multilingual Python Programming Language](https://arxiv.org/abs/2510.09591) (paper): The CEO's research paper, listed on their research page.
- [VidXP](https://github.com/grayhatdevelopers/vidxp) (code): Their most-starred open-source project: local video search for people and AI agents.

## Practical projects

### Beginner: Frappe app with a custom permission rule

- **Build:** Install Frappe/ERPNext with Docker, create a small custom app with two doctypes, and restrict records per user with User Permissions; then add a role that may see all of one doctype.
- **You would learn:** Frappe doctypes, roles and User Permissions.
- **Why it relates:** Grayhat's ERP work and its access-grants module live in this layer.

### Intermediate: Permission-aware chat over ERPNext

- **Build:** Connect a local model to ERPNext through its REST API or an MCP server, signing in as the asking user so answers only use records that user can read; test with two users of different roles.
- **You would learn:** Tool calling, MCP, and enforcing permissions through the data source rather than the prompt.
- **Why it relates:** Mirrors Work Stack and the AI layer on their aviation ERP.

### Advanced: Offline RFQ drafter from supplier documents

- **Build:** Run OCR and a local LLM on sample quotes and part lists, extract part numbers, quantities and prices into an RFQ doctype, and flag low-confidence fields for an operator, all without network access.
- **You would learn:** Document extraction, confidence handling, and air-gapped model deployment.
- **Why it relates:** Their aviation procurement ERP uses OCR/LLM modules to prepare supplier RFQs on-premises.

## Questions worth discussing

- How does the AI layer on a client ERP decide what a given user may see: the user's own session, or filtering after retrieval?
- Which local models have worked in the air-gapped deployment, and on what hardware?
- How did you capture the legacy textile system's business rules before rebuilding them?
- Is Work Stack's setup what clients get, or only Grayhat's internal stack?
- How do you split engineers between client projects and open-source work like VidXP?

## Not verified

- No personal LinkedIn, GitHub or website for the CEO is linked from Grayhat's pages.
- Whether any engineering role will reopen is unknown; all listed roles are closed.
- Project cost and team-size figures on project pages are the studio's own estimates.

## Sources

- [https://grayhat.studio/](https://grayhat.studio/)
- [https://grayhat.studio/llms.txt](https://grayhat.studio/llms.txt)
- [https://grayhat.studio/team](https://grayhat.studio/team)
- [https://grayhat.studio/careers](https://grayhat.studio/careers)
- [https://grayhat.studio/research](https://grayhat.studio/research)
- [https://grayhat.studio/research/publications](https://grayhat.studio/research/publications)
- [https://grayhat.studio/clients](https://grayhat.studio/clients)
- [https://grayhat.studio/tech-radar](https://grayhat.studio/tech-radar)
- [https://grayhat.studio/disjoint](https://grayhat.studio/disjoint)
- [https://grayhat.studio/projects/aviation-procurement-erp](https://grayhat.studio/projects/aviation-procurement-erp)
- [https://grayhat.studio/projects/textile-industry-erp](https://grayhat.studio/projects/textile-industry-erp)
- [https://github.com/grayhatdevelopers](https://github.com/grayhatdevelopers)
- [https://github.com/grayhatdevelopers/work-stack](https://github.com/grayhatdevelopers/work-stack)
- [https://github.com/grayhatdevelopers/frappe_access_grants](https://github.com/grayhatdevelopers/frappe_access_grants)
- [https://github.com/grayhatdevelopers/vidxp](https://github.com/grayhatdevelopers/vidxp)
