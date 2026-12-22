---
title: "Magic Hour"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "magic-hour"
generator: "job-garden: managed"
---

# Magic Hour

## At a glance

- **Website:** [https://magichour.ai/](https://magichour.ai/)

## Overview

- **What it does:** Magic Hour is a browser-based creative platform and API for generating and editing video, images and audio: 100+ tools including text-to-video, image-to-video, face swap, lip sync, talking photos, image editing, voice and music generation. Developers use the same capabilities through a REST API, official SDKs, a CLI and a hosted MCP server.
- **The problem:** Video creation is hard and most people never start; the idea came from a founder spending up to a day making a video for his parents' hot pot business. For developers, generation is slow and paid, so integrations must avoid losing or duplicating jobs.
- **Customers:** Creators, professionals and businesses making video content (the about page says 5.8M+ creators use it), and developers building media generation into their apps.
- **Industry:** Generative AI media / creator tools, developer API
- **Location:** San Francisco (YC profile)
- **Size:** Team size: 2 (YC profile).
- **Funding:** Y Combinator Winter 2024 batch; founded 2023. No round amount found.
- **Hiring:** No careers page found (magichour.ai/careers does not list roles); no jobs on the YC page.
- **Products:**
  - Web app with editor, templates and presets (video, image and audio tools)
  - REST API at api.magichour.ai with SDKs for Python, Node.js, Go and Rust
  - Hosted creation MCP server and plugins for ChatGPT, Claude and Cursor
  - Magic Hour CLI and agent skills for Codex and Claude Code
  - Integration guides for 25+ agent frameworks and workflow platforms (LangChain, CrewAI, PydanticAI, Mastra, n8n, Zapier, Make and others)

## Important links

- **Website:** [https://magichour.ai/](https://magichour.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/magic-hour](https://www.ycombinator.com/companies/magic-hour)
- **Documentation:** [https://docs.magichour.ai/](https://docs.magichour.ai/)
- **GitHub:** [https://github.com/magichourhq](https://github.com/magichourhq)
- **Blog:** [https://magichour.ai/blog](https://magichour.ai/blog)
- **LinkedIn:** [https://www.linkedin.com/company/magichour/](https://www.linkedin.com/company/magichour/)

## People

- [Runbo Li](people/runbo-li) — Co-founder & CEO: Previously a senior data scientist at Meta, working on zero-to-one consumer social products at NPE (New Product Experimentation). Started Magic Hour from hacking together AI video tools after Stable Diffusion came out; early versions reached over 500 million people on social.
- [David Hu](people/david-hu) — Co-founder & CTO: Previously a full-stack engineer at Skillz, leading multiple product development teams from Series B to IPO, working from the user interface down to infrastructure. Has known Runbo since 1997; their families both immigrated to Pennsylvania.

## Engineering and product

### What the company documents

- Generation runs in the background: a create request returns a project ID to save before waiting; completion is read by polling the project or by webhook, and output files come as signed download URLs with an expiry that is refreshed by reading the project again. ([source](https://docs.magichour.ai/integration/overview.md))
- Live submissions should carry a UUID in an Idempotency-Key header saved before submitting, and the returned id and credits_charged saved on the job, so a retry does not create and charge a second project. ([source](https://docs.magichour.ai/integration/adding-api-to-your-app.md))
- In the MCP tools, calling the creation tool again can spend credits a second time; the docs show recovering a project by ID, estimating credits before a render, and handling insufficient_credits errors with credits_required and credit_shortfall fields. ([source](https://docs.magichour.ai/integration/mcp-tools.md))
- The SDKs distinguish create() (submit and return an ID) from generate() (submit, wait and download); a sample server lets developers test the SDK without credits. ([source](https://docs.magichour.ai/integration/overview.md))
- Public repositories include the hosted MCP server (Python), SDKs in Python, TypeScript, Go and Rust, a Go CLI, agent skills and the MDX docs. ([source](https://github.com/magichourhq))
- The docs are built on Mintlify and expose an llms.txt index for agents, plus a separate API Docs MCP that searches documentation without an API key. ([source](https://docs.magichour.ai/))

### Concepts behind the product

- **Idempotency keys for paid async APIs:** A retried create call would otherwise start and charge a second generation.
- **Async job patterns: polling vs webhooks:** Generations take time; their docs teach both and recovery by project ID.
- **Model Context Protocol (MCP):** They run a hosted MCP server so assistants like Claude and ChatGPT can create media.
- **SDK generation from OpenAPI:** They ship and maintain SDKs in four languages plus a CLI.
- **Diffusion-based video and image generation:** The core of the product's media tools.

### Hard problems worth understanding

- Keeping 25+ framework guides, four SDKs, a CLI and an MCP server correct as the API changes.
- Preventing double charges when agents or networks retry slow generation calls.
- Recovering jobs when a client times out before receiving the project ID.
- Cost and latency of serving many generative models to millions of creators.

### Engineering assumptions (inferred, not confirmed by the company)

- With two founders, SDKs and many framework guides are probably generated or kept in sync from one OpenAPI spec.
- Most generation is likely orchestrated across third-party and open-source models, since the YC launch says they take the best open-source models and tune their settings.
- Job state is likely kept per project so that MCP, SDK and web app all read the same project record.

## Learning resources

- [Magic Hour integration overview](https://docs.magichour.ai/integration/overview.md) (docs): How the async API, create vs generate and recovery by project ID work.
- [Adding the API to your app: safe retries with idempotency keys](https://docs.magichour.ai/integration/adding-api-to-your-app.md) (docs): Their production pattern for submitting once and recovering.
- [Magic Hour MCP tools](https://docs.magichour.ai/integration/mcp-tools.md) (docs): Credit estimates, insufficient-credit handling and project recovery in MCP.
- [magic-hour-mcp on GitHub](https://github.com/magichourhq/magic-hour-mcp) (code): The hosted MCP server's source.
- [LangChain integration guide](https://docs.magichour.ai/integration/langchain.md) (docs): One example of the many agent-framework guides they maintain.
- [Magic Hour about page](https://magichour.ai/about) (article): The founders' story and the product's scale.

## Practical projects

### Beginner: Submit-once client for a slow paid API

- **Build:** Write a small client for a mock generation API that saves a request key before submitting, stores the returned project ID, and on restart checks the existing project instead of submitting again.
- **You would learn:** Idempotency keys and durable job state.
- **Why it relates:** This is the pattern Magic Hour's docs ask integrators to follow.

### Intermediate: MCP server for a mock media API

- **Build:** Build an MCP server with estimate, create and get-project tools over a mock async API, including a recover-by-ID path and a clear insufficient-credits error.
- **You would learn:** MCP tool design, async jobs behind tools and error shapes agents can act on.
- **Why it relates:** Mirrors their hosted creation MCP and its recovery guidance.

### Advanced: Docs example checker

- **Build:** Extract code samples from a set of framework guides and run them nightly against a sample server, reporting which guides break after an SDK change.
- **You would learn:** Docs-as-code testing and CI for many integrations.
- **Why it relates:** They maintain guides for 25+ frameworks plus SDKs and a credit-free sample server to test against.

## Questions worth discussing

- How are the four SDKs and the CLI kept in sync with the API: generated from one spec or hand-written?
- How do you test the framework guides when an SDK or framework changes?
- What happens on the server when two requests arrive with the same Idempotency-Key but different inputs?
- How do you choose which models back each tool, and how often do they change?
- How much API traffic now comes through MCP and agents compared with direct integrations?

## Not verified

- The 5.8M+ creators and 500M+ reach figures are the company's own.
- Funding beyond YC was not found.
- Which underlying generation models are used for each tool was not checked.

## Sources

- [https://magichour.ai/about](https://magichour.ai/about)
- [https://www.ycombinator.com/companies/magic-hour](https://www.ycombinator.com/companies/magic-hour)
- [https://docs.magichour.ai/](https://docs.magichour.ai/)
- [https://docs.magichour.ai/llms.txt](https://docs.magichour.ai/llms.txt)
- [https://docs.magichour.ai/integration/overview.md](https://docs.magichour.ai/integration/overview.md)
- [https://docs.magichour.ai/integration/adding-api-to-your-app.md](https://docs.magichour.ai/integration/adding-api-to-your-app.md)
- [https://docs.magichour.ai/integration/mcp-tools.md](https://docs.magichour.ai/integration/mcp-tools.md)
- [https://docs.magichour.ai/integration/langchain.md](https://docs.magichour.ai/integration/langchain.md)
- [https://github.com/magichourhq](https://github.com/magichourhq)
