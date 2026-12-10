---
title: "MSPilot"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "mspilot"
generator: "job-garden: managed"
---

# MSPilot

## At a glance

- **Website:** [https://mspilot.io/](https://mspilot.io/)
- **Careers:** [https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer](https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer)

## Overview

- **What it does:** MSPilot is an AI control plane for managed service providers (MSPs). It lets an MSP give its small-business clients governed versions of AI tools like ChatGPT, Claude and Gemini, block unsanctioned AI, and build and bill custom AI agents across its whole client base.
- **The problem:** Staff at small businesses use AI tools the IT provider cannot see or control ('shadow AI'), which leaks sensitive data and earns the MSP nothing. MSPilot turns that into a governed, billable service.
- **Customers:** Managed service providers (IT providers) serving small and mid-sized businesses, including regulated industries. Design partners named: Brightworks, CBM, Constructure Technologies, Datatel, Egltech, Integrita Systems, Layer 2 Computers, Blazelink, Solved IT Canada, adidio, Australian Cyber Defence.
- **Industry:** AI infrastructure / IT services (MSP) software, AI governance and security
- **Location:** San Francisco (YC profile). Engineering roles are open in Lviv (Ukraine), Krakow (Poland), San Francisco or fully remote.
- **Size:** 3 (YC profile). The About page lists eight people on the team.
- **Funding:** Backed by Y Combinator (Fall 2025 batch) and Focal Ventures, with 20+ investors (company About page). Amount not stated.
- **Hiring:** YC jobs page: Forward Deployed Engineer (Lviv, Krakow, San Francisco or remote; $70K-$150K, 0.5-1.0% equity); Founding Engineer, AI Infra (Lviv / remote in Ukraine); Founding GTM Specialist (Lviv, Poland or remote); Junior Software Engineer, new grad (SF, Lviv, Krakow or remote); Quality Assurance Engineer (SF, Lviv, Krakow or remote).
- **Products:**
  - Governed AI apps: familiar chat interfaces where the MSP picks the model, guardrails and data policy
  - Shadow AI blocking: discovery of AI apps, sites and extensions with per-tenant allow and block lists on managed devices
  - Data loss protection: real-time inspection of prompts, pastes and uploads for PII, health, card and bank data, credentials and confidential documents
  - Governed MCP connectors: agents reach client data (Google Drive, SharePoint, Slack, Salesforce, Notion, HubSpot, QuickBooks, Dropbox) through a gateway with scoped per-agent permissions and row-level access logs
  - Agent authoring and rollout: author an agent once, deploy it to every client, bill token usage with a markup through the PSA

## Important links

- **Website:** [https://mspilot.io/](https://mspilot.io/)
- **YC profile:** [https://www.ycombinator.com/companies/mspilot](https://www.ycombinator.com/companies/mspilot)
- **Careers:** [https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer](https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer)
- **LinkedIn:** [https://www.linkedin.com/company/mspilot](https://www.linkedin.com/company/mspilot)

## People

- [James Jiang](people/james-jiang) — Co-founder, Customer Success & Account Management: Serial entrepreneur and former Amazon software developer. With Paul Li he previously built EasyCode, a context-aware coding assistant installed by over 1.5M developers in VS Code and JetBrains, and OpenBuilder, an open-source alternative to Lovable built on VS Code.
- [Paul Li](people/paul-li) — Co-founder, Product: Three-time founder whose team page lists CS & BBA at the University of Waterloo (his YC profile also lists Wilfrid Laurier University). He previously shipped coding extensions used by 1.5M developers (EasyCode) and co-founded OpenBuilder.

## Engineering and product

### What the company documents

- Agents reach client data through governed MCP connectors via a gateway; the site states '0 raw records leave the workspace', permissions are scoped per agent and every access is logged down to the row. ([source](https://mspilot.io/))
- Prompts, pastes and file uploads are inspected in real time for PII, health records, card and bank numbers, credentials and confidential documents, with redact, warn or block actions per data type and per client. ([source](https://mspilot.io/))
- Per-tenant isolation, encryption in transit and at rest, immutable exportable audit logs and in-region data residency are claimed. ([source](https://mspilot.io/))
- Workspaces are pushed to devices with existing RMM scripts (Datto, NinjaOne, N-able, Syncro) and billing flows through PSA tools (ConnectWise, HaloPSA, Autotask, Syncro). ([source](https://mspilot.io/))
- Engineering work involves Python or TypeScript with Django, Next.js or React, PostgreSQL (schema design and live migrations), cloud and containers, LLM APIs (Anthropic, OpenAI), AI agents and MCP connectors; Microsoft 365, Entra ID, Teams, Intune and OAuth2/OIDC/SAML are listed as pluses. ([source](https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer))

### Concepts behind the product

- **Model Context Protocol (MCP) and its authorization model:** Governed connectors are how agents reach client data; scopes and token audience decide what an agent can read.
- **Multi-tenancy and tenant isolation:** One MSP serves many clients; one client's data and policy must never leak into another's.
- **Data loss prevention and PII detection:** Real-time redaction of prompts and uploads is a core product promise.
- **LLM gateway / proxy with usage metering:** Model routing, guardrails and token-based billing all sit on the request path.
- **RMM and PSA systems:** MSPs deploy through RMM tools and bill through PSA tools; integrations decide adoption.

### Hard problems worth understanding

- Detecting sensitive data in prompts and files with low latency and few false positives across many document types.
- Defending agents and connectors against prompt injection and excessive agency while keeping them useful.
- Enforcing shadow-AI blocking across browsers and devices without breaking normal work.
- Accurate per-tenant token metering and billing across several model providers.
- Keeping row-level audit logs immutable and exportable at scale.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely a multi-tenant system with two levels of tenancy (MSP, then each client business), because policies, billing and isolation are set per MSP and per client.
- Likely proxies all model calls through its own gateway, since it enforces DLP, picks models per team and meters tokens for marked-up billing.
- Likely relies on a browser extension or device agent deployed by RMM for shadow-AI discovery and blocking, since enforcement is described on managed devices.
- Likely uses OAuth with per-connector scopes for MCP connectors, given the stated per-agent scoped permissions.

## Learning resources

- [MSPilot Forward Deployed Engineer job post](https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer) (docs): The clearest public description of their stack, customer workflow and engineering process.
- [MSPilot product overview](https://mspilot.io/) (docs): Lists the governance, DLP, MCP connector, RMM and PSA features in the company's own words.
- [MCP specification: Authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) (docs): How MCP servers and clients use OAuth 2.1, resource indicators and token audience; core to governed connectors.
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) (docs): Confused deputy, token passthrough and scope minimisation: the attacks a connector gateway must stop.
- [OWASP Top 10 for LLM and Gen AI Applications (2025)](https://genai.owasp.org/llm-top-10/) (article): Prompt injection, sensitive information disclosure and excessive agency map directly to MSPilot's guardrails.
- [Launch YC: OpenBuilder, open-source alternative to Lovable](https://www.ycombinator.com/launches/Ong-openbuilder-open-source-alternative-to-lovable) (article): The founders' previous product and their EasyCode background.

## Practical projects

### Beginner: Prompt redaction proxy

- **Build:** Write a small HTTP proxy in front of an LLM API that detects emails, card numbers and similar patterns in prompts, redacts them, and logs each action. Add per-tenant rules from a config file.
- **You would learn:** Request proxying, PII detection basics and policy configuration.
- **Why it relates:** A minimal version of MSPilot's data loss protection on the model path.

### Intermediate: Multi-tenant MCP connector gateway

- **Build:** Build an MCP server that exposes a read-only tool over a Postgres table, with OAuth tokens scoped per tenant and per agent and an audit log row for every record returned.
- **You would learn:** MCP, OAuth scopes and audience checks, row-level security and audit logging.
- **Why it relates:** Mirrors governed MCP connectors where raw records stay in the workspace and every access is logged.

### Advanced: Metered agent platform with markup billing

- **Build:** Run one agent definition for several tenants, meter tokens per tenant across two model providers, and export invoice lines with a configurable markup. Add prompt-injection tests against its tools.
- **You would learn:** Usage metering, multi-provider routing, billing data models and agent security testing.
- **Why it relates:** Matches MSPilot's model of authoring an agent once, rolling it out to every client and billing usage.

## Questions worth discussing

- Where does DLP inspection run (device, browser, or your gateway), and how do you keep latency low for file uploads?
- How do governed MCP connectors keep raw records inside the workspace while still letting an agent answer questions over them?
- How do you model tenancy between the MSP and each client, and how is isolation tested?
- How do you detect shadow AI on devices that RMM manages, and what happens on unmanaged devices?
- How do you meter tokens per client across providers, and how does that reach ConnectWise or HaloPSA invoices?

## Not verified

- Funding amount and round not found; only 'Y Combinator and Focal Ventures, 20+ investors' is stated.
- Team size differs: YC says 3, the About page lists eight people.
- No public engineering blog, documentation site or GitHub organisation found.
- Years for the founders' previous roles are not stated.
- OpenBuilder source code was not found public; its launch post only said it would be open-sourced.
- Compliance list (SOC 2 Type II, HIPAA, GDPR, PIPEDA, ISO 27001) is stated as alignment; no certification report was found.

## Sources

- [https://mspilot.io/](https://mspilot.io/)
- [https://mspilot.io/about](https://mspilot.io/about)
- [https://www.ycombinator.com/companies/mspilot](https://www.ycombinator.com/companies/mspilot)
- [https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer](https://www.ycombinator.com/companies/mspilot/jobs/36UjX0m-forward-deployed-engineer)
- [https://www.ycombinator.com/founders/693712-james-jiang](https://www.ycombinator.com/founders/693712-james-jiang)
- [https://www.ycombinator.com/founders/690363-paul-li](https://www.ycombinator.com/founders/690363-paul-li)
- [https://www.ycombinator.com/launches/Ong-openbuilder-open-source-alternative-to-lovable](https://www.ycombinator.com/launches/Ong-openbuilder-open-source-alternative-to-lovable)
- [https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices)
- [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
