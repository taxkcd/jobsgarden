---
title: "Hue"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "hue"
generator: "job-garden: managed"
---

# Hue

## At a glance

- **Website:** [https://hue.run/](https://hue.run/)

## Overview

- **What it does:** Hue builds simulated environments ("worlds") for testing AI agents: stateful clones of the apps an agent works in, such as Gmail, Slack, Salesforce, Notion and QuickBooks, filled with realistic data either generated from a description or reconstructed from an agent's production traces. Teams run their agent against a world, review its trace and the changes it made, score runs and compare agent versions.
- **The problem:** Agents now send emails, update CRMs and issue refunds, but there is no safe place to test them: you cannot experiment on a user's live inbox, mock APIs are not representative, and sandbox tenants start empty. Reproducing a production failure and verifying the fix is hard because the environment must also answer queries the original run never made.
- **Customers:** Teams building agents that act across several tools (cross-tool agents). No named customers on the public pages.
- **Industry:** Developer tools / AI infrastructure: agent evaluation and simulation
- **Location:** San Francisco
- **Size:** Team size: 2 (YC company page).
- **Funding:** Y Combinator Fall 2026 batch. No round size is published.
- **Hiring:** No open roles listed on the YC jobs tab or the website.
- **Products:**
  - Generated worlds: describe an organization (for example a 40-person software company after a Series B) and Hue fills the simulated apps with months of history in minutes
  - Worlds from traces: OpenTelemetry traces rebuild the app state a real run saw, at a given checkpoint time
  - Simulated apps: about 30 connectors exposed as APIs and MCP servers (Gmail, Slack, Notion, Salesforce, Jira, GitHub, Datadog, Zendesk, Google Drive and others)
  - Runs and evaluations: isolated, resettable world instances per attempt, evaluators that score runs, eval sets built from saved cases
  - Classifiers: advisory analysis of production traces (findings, intents, request answers, trace checks)
  - TypeScript and Python SDKs and a project-data MCP server

## Important links

- **Website:** [https://hue.run/](https://hue.run/)
- **YC profile:** [https://www.ycombinator.com/companies/hue](https://www.ycombinator.com/companies/hue)
- **Documentation:** [https://docs.hue.run/](https://docs.hue.run/)
- **Blog:** [https://hue.run/company](https://hue.run/company)
- **Demo:** [https://www.youtube.com/watch?v=tvGNnKpd8oE](https://www.youtube.com/watch?v=tvGNnKpd8oE)
- **Product:** [https://app.hue.run/](https://app.hue.run/)
- **LinkedIn:** [https://www.linkedin.com/company/hue-intelligence](https://www.linkedin.com/company/hue-intelligence)

## People

- [Aneesh Kethini](people/aneesh-kethini) — Founder & CEO: Previously the second AI product manager at Datadog, where he built and launched Datadog's AI SRE agent; before that a quantitative trader at SIG. At Datadog, replaying incidents for the AI SRE meant archiving incidents with their metrics, logs and traces, and simulating telemetry the original agent had never queried.
- [Josh Le](people/josh-le) — Founder & CTO: Engineer previously at Apple, Gusto, August (where he built frontier legal agents for long-horizon legal tasks), Wayfair, SendBlue and Sixtyfour; a KP fellow.

## Engineering and product

### What the company documents

- Agent replays: a case from production is rerun with an updated agent inside a reconstruction of its environment; the environment must simulate data the original agent never queried, and tool calls must stay consistent (if the agent changes something, later calls see the change). ([source](https://hue.run/why-were-building-hue))
- Worlds from traces are built only from what OpenTelemetry traces record: the owner is resolved from agent root spans (user id or entity namespace/id), each tool call must be its own span, and a world at a time holds only records some trace placed there or app responses prove the account could see; a creation timestamp alone is not proof. ([source](https://docs.hue.run/worlds/from-traces.md))
- Hue never fetches data from the customer's apps and worlds never hold app credentials; evidence is not moved between users; a checkpoint instance's starting state stays fixed as new evidence arrives; start_instance takes a model id, a UTC time and an idempotency key and returns unavailable while the world prepares. ([source](https://docs.hue.run/worlds/from-traces.md))
- Each run gets its own isolated world instance that keeps every change and can be reset; the agent runs in the customer's own process while Hue hosts the simulated apps it calls, exposed as APIs and MCP servers. ([source](https://hue.run/))
- Classifiers read production traces and are advisory, never scoring a run: findings (e.g. a tool error with no later success), intents, request answers and versioned trace checks, each linked to the traces behind it. ([source](https://docs.hue.run/classifiers/overview.md))
- SDKs in TypeScript and Python; concepts are worlds, apps, traces, runs and evaluations (eval sets, evaluators); a project-data MCP server is offered. ([source](https://docs.hue.run/))

### Concepts behind the product

- **OpenTelemetry tracing for agents:** Worlds from traces are rebuilt from spans; the owner and app evidence come from span attributes.
- **Stateful API simulation / service virtualization:** Hue's apps must keep state across calls, unlike static mocks.
- **Agent evaluation (evals, evaluators, eval sets):** Runs in worlds are scored and compared across agent versions.
- **Synthetic data generation:** Generated worlds need months of realistic, internally consistent records.
- **Model Context Protocol (MCP):** Simulated apps and Hue's project data are exposed over MCP.
- **Point-in-time reconstruction:** A checkpoint world holds only what evidence shows existed at that time.

### Hard problems worth understanding

- Answering queries a new agent version makes that the original run never made, without inventing inconsistent data.
- Keeping simulated apps faithful to the real APIs' edge cases across about 30 connectors.
- Resolving which user or entity a trace belongs to when spans disagree.
- Generating months of realistic cross-app history quickly.
- Telling a real agent improvement from noise when comparing runs.

### Engineering assumptions (inferred, not confirmed by the company)

- Generated worlds probably use LLMs to write consistent multi-app history (threads, tickets, CRM records) from a seed description.
- Answering queries the original agent never made likely needs a mix of recorded evidence and generated, consistent filler data, which is where fidelity is hardest.
- Each simulated app likely re-implements the real API's semantics (pagination, errors, permissions) to keep agents' behaviour realistic.

## Learning resources

- [Why we're building Hue](https://hue.run/why-were-building-hue) (article): The founders' explanation of agent replays and the unqueried-state problem.
- [Building worlds from traces](https://docs.hue.run/worlds/from-traces.md) (docs): Exactly how traces become a world, with the rules for evidence and owners.
- [Hue concepts](https://docs.hue.run/concepts.md) (docs): The vocabulary: worlds, apps, traces, runs, evaluations.
- [Hue launch demo](https://www.youtube.com/watch?v=tvGNnKpd8oE) (video): Shows a world being generated and an agent run against it.
- [YC Launch: Hue, simulations for AI agents](https://www.ycombinator.com/launches/WWw-hue-simulations-for-ai-agents) (article): Their framing of why mocks and empty sandboxes fail.
- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (docs): The span conventions agent traces follow, which Hue reads to rebuild state.

## Practical projects

### Beginner: Trace a small agent with OpenTelemetry

- **Build:** Write a small agent that calls two tools (for example a fake inbox and a calendar) and emit an OpenTelemetry span per tool call with the request and response as attributes.
- **You would learn:** Agent tracing, span structure and what a trace does and does not capture.
- **Why it relates:** Hue's worlds from traces need each tool call on its own span with content.

### Intermediate: Stateful fake Gmail with reset

- **Build:** Implement a small stateful fake of a mail API (list, read, send, label) backed by a snapshot that can be reset per run, and run the same agent task against it several times.
- **You would learn:** Stateful simulation, isolation per run and consistency of later calls after a change.
- **Why it relates:** Hue gives each run an isolated world that keeps every change and can be reset.

### Advanced: Replay a recorded run with a changed agent

- **Build:** From recorded traces, rebuild the state the agent saw at a checkpoint, then run a modified agent that asks for data the original never read, and generate consistent filler for those gaps.
- **You would learn:** Point-in-time reconstruction, gap filling and comparing runs.
- **Why it relates:** This is the unqueried-state problem their launch essay names.

## Questions worth discussing

- When an updated agent queries data the original run never read, how do you decide what the world returns?
- How do you keep a simulated app faithful to the real API's edge cases, and how do you notice drift?
- How do you compare two agent versions when runs are not deterministic?
- Which apps were hardest to simulate statefully, and why?
- How do customers usually instrument their agents so that traces carry enough to rebuild a world?

## Not verified

- The homepage shows the names Y Combinator, Hexagon, Clay, Vercel, Robinhood and Town; whether these are investors, customers or past employers was not confirmed.
- No GitHub organization or personal sites for the founders were found.
- Whether a seed round beyond YC has been raised is not published.

## Sources

- [https://hue.run/](https://hue.run/)
- [https://hue.run/why-were-building-hue](https://hue.run/why-were-building-hue)
- [https://www.ycombinator.com/companies/hue](https://www.ycombinator.com/companies/hue)
- [https://www.ycombinator.com/launches/WWw-hue-simulations-for-ai-agents](https://www.ycombinator.com/launches/WWw-hue-simulations-for-ai-agents)
- [https://docs.hue.run/](https://docs.hue.run/)
- [https://docs.hue.run/worlds/from-traces.md](https://docs.hue.run/worlds/from-traces.md)
- [https://docs.hue.run/classifiers/overview.md](https://docs.hue.run/classifiers/overview.md)
