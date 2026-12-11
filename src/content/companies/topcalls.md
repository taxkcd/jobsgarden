---
title: "Topcalls"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "topcalls"
generator: "job-garden: managed"
---

# Topcalls

## At a glance

- **Website:** [https://www.topcalls.ai/](https://www.topcalls.ai/)
- **Careers:** [https://www.topcalls.ai/careers](https://www.topcalls.ai/careers)

## Overview

- **What it does:** Topcalls runs inbound and outbound phone calling with AI voice agents as a managed service and a self-serve platform: agents qualify leads, follow up, reactivate dormant contacts and book appointments in up to 78 languages, and every call comes back with a recording, transcript, summary and outcome synced to the customer's CRM. It also offers a REST Voice API, a browser dialer, an MCP server and a CLI.
- **The problem:** Sales teams lose leads to slow follow-up, missed callbacks and hours of repetitive qualification calls; Topcalls takes that calling load off people and hands back qualified conversations and clean CRM records.
- **Customers:** Businesses that spend time on the phone: sales teams, brokerages (its site features a Gulf brokerage case study and content for forex/CFD brokers), insurance, mortgage, real estate, recruiters, home services, healthcare and e-commerce. Markets named in its sales-rep posting: the United States, Latin America, the GCC and Europe.
- **Industry:** AI voice agents / conversational AI for sales calling (B2B SaaS)
- **Location:** Fully remote team (careers page).
- **Size:** Small, early-stage team (careers page: "Small team, no bureaucracy"); exact headcount not published.
- **Funding:** Not published on its own pages.
- **Hiring:** Careers page lists AI/ML Engineer, Full-Stack Developer (TypeScript, React, real-time voice infrastructure), Growth Marketer, AI Enthusiast / Prompt Engineer, Sales Development Rep and Customer Success Manager, all fully remote, with early-stage equity; it also invites a CV with what you would work on if no role fits. A December 2026 Hacker News posting adds a commission-only independent sales rep role.
- **Products:**
  - AI voice agents for outbound campaigns (lead lists, dispatch hours, retries) and inbound answering on attached numbers
  - Voice API: REST endpoints for calls, campaigns, leads, phone numbers and webhooks
  - Crews: several specialised agents that hand one live call to each other along defined paths
  - Browser dialer for people placing calls by hand ($29 monthly seat)
  - MCP server with 20 tools (11 read, 9 change) for Claude, ChatGPT, Cursor, Codex and others
  - Topcalls CLI (npm package @topcalls/cli) exposing the same tools as commands
  - Integrations flows, voice cloning, knowledge bases and call analytics

## Important links

- **Website:** [https://www.topcalls.ai/](https://www.topcalls.ai/)
- **Careers:** [https://www.topcalls.ai/careers](https://www.topcalls.ai/careers)
- **Documentation:** [https://docs.topcalls.ai/](https://docs.topcalls.ai/)
- **Product:** [https://www.topcalls.ai/mcp](https://www.topcalls.ai/mcp)
- **Product:** [https://www.topcalls.ai/cli](https://www.topcalls.ai/cli)
- **Blog:** [https://www.topcalls.ai/blog](https://www.topcalls.ai/blog)
- **LinkedIn:** [https://www.linkedin.com/company/topcalls](https://www.linkedin.com/company/topcalls)

## Engineering and product

### What the company documents

- Architecture: customer apps call a REST API on the TopCalls Voice Gateway, which connects phone lines (SIP/PSTN) to AI agents; Topcalls runs SIP trunking, number provisioning, audio streaming, speech recognition, the conversation model, voice synthesis and post-call analysis. ([source](https://docs.topcalls.ai/concepts/overview.md))
- Two conversation modes: Live (default), where one voice model hears and speaks with no separate speech recognition or synthesis step, and Standard (API value "legacy"), a configurable pipeline of speech recognition, a language model and a voice engine, needed for cloned voices, word-for-word opening lines and dashboard crews. Both cost the same per minute. ([source](https://docs.topcalls.ai/guides/live-mode.md))
- Standard campaigns pick among several voice engines (Flash v2.5 by default, Turbo v2.5, Multilingual v2, v3 Conversational, v4 Turbo), listed with their supported languages by GET /v1/models; a language is usable only when both speech recognition and the voice engine handle it. ([source](https://docs.topcalls.ai/guides/voice-engines.md))
- Billing is prepaid US-dollar credit drawn per second: $0.15/min for the AI plus a line price by destination zone ($0.10 Zone 1, $0.20 Zone 2); no subscription or seat fee for AI calling; insufficient credit returns insufficient_quota. ([source](https://docs.topcalls.ai/concepts/credit.md))
- Webhooks: one JSON POST per finished call (call.completed and call.completed.\<disposition>), sent at least 15 seconds after the call once transcript, summary and recording are ready; 10-second timeout, retries at 1, 5, 15, 30 and 60 minutes (6 attempts), 4xx never retried. ([source](https://docs.topcalls.ai/concepts/webhooks.md))
- Crews: each member has its own instructions (up to 8,000 characters), knowledge-base access and tool allowlist; handoffs only follow configured paths, with built-in guards against loops. ([source](https://docs.topcalls.ai/concepts/crew.md))
- MCP server: read-only connections see only the 11 read tools; every tool re-checks the member's role; irreversible tools are marked so AI apps ask first; no tool changes prices, adds credit or changes billing; MCP rate caps (e.g. 10 campaign launches an hour and 30 a day, 20 test calls an hour) are shared by every connected app; activity is logged without the content sent or returned. ([source](https://docs.topcalls.ai/mcp/security.md))
- The CLI asks the server for the tool list each time, prints every result as JSON with documented exit codes (0 done, 1 error or no, 2 wrong command, 3 not logged in), signs in through the browser and refuses a credentials file other users can read. ([source](https://www.topcalls.ai/cli))
- Create-call API: a second request for the same number within 5 seconds returns the first call instead of dialing again; bulk lead import takes up to 2,000 leads in one transaction so a failed import writes nothing. ([source](https://docs.topcalls.ai/llms.txt))
- The platform has placed 76,000+ calls in a single day; engineering roles mention Python, LLMs, speech AI and real-time systems (AI/ML) and TypeScript and React (full-stack). ([source](https://www.topcalls.ai/careers))

### Concepts behind the product

- **Speech-to-speech vs cascaded voice pipelines:** Their Live and Standard modes are exactly this trade-off: latency and naturalness vs control over each part.
- **Turn-taking and barge-in handling:** Interruptions decide whether a phone call feels natural; they write about detecting a barge-in and reacting within ~500 ms.
- **SIP/PSTN telephony and BYOC carriers:** They run trunks, number provisioning and custom carriers under every call.
- **Prepaid metered billing:** Every call draws per second from a credit balance with zones, auto-recharge and spend limits.
- **MCP authorization and tool safety:** Their MCP server separates read-only from write tools, marks irreversible ones and caps spend for AI apps.
- **Reliable webhooks and idempotency:** Call results are pushed with retries, and duplicate call requests are collapsed.
- **Calling compliance (TCPA, consent, do-not-call):** Their block list, calling hours and safety review exist because outbound AI calls are regulated.

### Hard problems worth understanding

- Keeping reply latency low enough for a natural phone rhythm across 78 languages.
- Handling interruptions, voicemail and automated lines reliably on real phone audio.
- Running large outbound volumes inside dispatch hours with retries, concurrency and credit limits.
- Letting outside AI apps act on an account without runaway spending or irreversible mistakes.
- Improving calls automatically from call evidence without regressing what already works.
- Staying inside consent, calling-hour and AI-disclosure rules in several countries.

### Engineering assumptions (inferred, not confirmed by the company)

- Live mode probably runs on a speech-to-speech realtime model, which explains why exact greetings and per-component STT/TTS settings are not available there.
- Per-second billing from a prepaid balance likely needs a hold-and-settle ledger: credit reserved when a call starts and settled when the line closes, with concurrency limits per account.
- Spreading 76,000+ calls a day across dispatch hours and time zones implies a queue/scheduler with per-campaign concurrency and retry state.
- The documentation is written for AI agents as much as people (llms.txt, an agent search endpoint), suggesting MCP and agent integrations are a strategic channel.

## Learning resources

- [Topcalls documentation index (llms.txt)](https://docs.topcalls.ai/llms.txt) (docs): One page listing every concept, guide and API endpoint with a one-line summary; the fastest way to see the whole platform.
- [How TopCalls Works](https://docs.topcalls.ai/concepts/overview.md) (docs): Their own architecture overview and the Live vs Standard conversation modes.
- [AI Agent Spending Limits for Phone Calls Over MCP](https://www.topcalls.ai/blog/ai-agent-phone-call-spending-limits) (article): Explains what AI apps can launch over their MCP server, the hourly and daily caps and what the caps do not cover.
- [Why Interruption Handling Makes AI Calls Feel Natural](https://www.topcalls.ai/blog/ai-call-interruption-handling) (article): Their view of barge-in detection and the first 500 ms after an interruption, a core voice-agent problem.
- [OpenAI Realtime API guide](https://platform.openai.com/docs/guides/realtime) (docs): Background on speech-to-speech models of the kind a single-model Live mode relies on.
- [Pipecat: introduction](https://docs.pipecat.ai/getting-started/introduction) (docs): Open-source framework for cascaded STT-LLM-TTS voice agents, useful to understand a Standard-style pipeline from the inside.

## Practical projects

### Beginner: Call-result webhook receiver

- **Build:** A small server that accepts call.completed JSON payloads, answers 2xx within 10 seconds, stores calls idempotently by call id and routes by disposition (e.g. booked_callback to a calendar task).
- **You would learn:** Webhook design: fast acknowledgement, idempotent processing, retries and replay.
- **Why it relates:** Mirrors Topcalls' documented webhook events, timing and retry schedule.

### Intermediate: Prepaid per-second billing ledger

- **Build:** A ledger that holds credit when a call starts, settles per-second charges by destination zone when it ends, refuses calls on insufficient credit and runs auto-recharge up to a monthly cap.
- **You would learn:** Holds and settlement, race conditions on concurrent calls, and audit trails for money.
- **Why it relates:** Topcalls bills every call per second from a prepaid balance with zones and auto-recharge.

### Advanced: Voice agent with barge-in and a safe MCP control plane

- **Build:** A phone or browser voice agent (Pipecat or a realtime model) that stops speaking on interruption, plus a small MCP server for it with read-only and write tools, confirmation on irreversible actions and hourly rate caps.
- **You would learn:** Turn-taking latency, tool authorization and spend limits for agents acting on real accounts.
- **Why it relates:** Combines their two engineering fronts: natural real-time calls and safe AI-app access through MCP.

## Questions worth discussing

- What decides whether a new customer's campaign should run on Live or Standard, and what would make Standard unnecessary?
- How does the system improve calls from call evidence, and how do you stop a change from making some calls worse?
- How is credit held and settled for many concurrent calls so a balance never goes negative?
- What does the safety review check before a campaign launches, and is it rules, a model, or both?
- Which MCP tools do customers actually use most, and has AI-app access changed how they run campaigns?

## Not verified

- Founders and team members are not named on the company's own pages; no people are listed here.
- Funding, headquarters and legal entity were not found on its pages.
- The 76,000+ calls in one day and 78 languages are the company's own figures.
- The npm package page for @topcalls/cli refuses scripted requests, so it is not linked here.
- The YouTube channel @topcallsai and the X account topcalls_ai are linked from the site but their content was not reviewed.

## Sources

- [https://www.topcalls.ai/](https://www.topcalls.ai/)
- [https://www.topcalls.ai/careers](https://www.topcalls.ai/careers)
- [https://www.topcalls.ai/mcp](https://www.topcalls.ai/mcp)
- [https://www.topcalls.ai/cli](https://www.topcalls.ai/cli)
- [https://www.topcalls.ai/pricing](https://www.topcalls.ai/pricing)
- [https://www.topcalls.ai/specs](https://www.topcalls.ai/specs)
- [https://docs.topcalls.ai/llms.txt](https://docs.topcalls.ai/llms.txt)
- [https://docs.topcalls.ai/concepts/overview.md](https://docs.topcalls.ai/concepts/overview.md)
- [https://docs.topcalls.ai/guides/live-mode.md](https://docs.topcalls.ai/guides/live-mode.md)
- [https://docs.topcalls.ai/guides/voice-engines.md](https://docs.topcalls.ai/guides/voice-engines.md)
- [https://docs.topcalls.ai/concepts/credit.md](https://docs.topcalls.ai/concepts/credit.md)
- [https://docs.topcalls.ai/concepts/webhooks.md](https://docs.topcalls.ai/concepts/webhooks.md)
- [https://docs.topcalls.ai/concepts/crew.md](https://docs.topcalls.ai/concepts/crew.md)
- [https://docs.topcalls.ai/mcp/security.md](https://docs.topcalls.ai/mcp/security.md)
- [https://news.ycombinator.com/item?id=50748941](https://news.ycombinator.com/item?id=50748941)

## People found

Nobody named on the company's own pages.
