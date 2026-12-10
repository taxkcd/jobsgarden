---
title: "Lab0"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "lab0"
generator: "job-garden: managed"
---

# Lab0

## At a glance

- **Website:** [https://lab0.ai/](https://lab0.ai/)
- **Careers:** [https://lab0.ai/careers](https://lab0.ai/careers)

## Overview

- **What it does:** Lab0 builds AI agents for enterprise software implementations, mainly ERP. Agents read, draft, configure and test under the lead of consultants, and a person approves every change before it reaches production.
- **The problem:** Enterprise software takes months to go live after the sale; each deal carries weeks of custom forward-deployed or solution-architect work that is rebuilt for every customer.
- **Customers:** Enterprises, Big Four firms and systems integrators (many in the Middle East, per their site); system integrators can deliver under their own brand. The YC launch names Adobe and a couple of system integrators.
- **Industry:** Enterprise software / ERP implementation automation (AI agents)
- **Location:** Bengaluru, India (roles listed as onsite)
- **Size:** Team size: 10 (YC company page)
- **Funding:** Y Combinator, Spring 2026 batch (YC company page). Round amount not stated.
- **Hiring:** YC jobs page lists: Member of Technical Staff (MTS): Agent Harness (Bengaluru, onsite); Forward Deployed Engineer (FDE): Enterprise Implementations (Bengaluru, onsite); Founding Product Marketer (AI-native) (Bengaluru); Founding GTM (AI-native) (Bengaluru).
- **Products:**
  - Implementation: a new rollout from requirements through cutover
  - Modernization: moving legacy systems to current platforms (e.g. Oracle EBS to Fusion, SAP ECC to S/4HANA)
  - Application management: running the system after go-live (release testing, tickets, access reviews)
  - AI activation: enabling vendors' own AI agents and features with approval gates and baseline tests

## Important links

- **Website:** [https://lab0.ai/](https://lab0.ai/)
- **YC profile:** [https://www.ycombinator.com/companies/lab0](https://www.ycombinator.com/companies/lab0)
- **Careers:** [https://lab0.ai/careers](https://lab0.ai/careers)
- **GitHub:** [https://github.com/lab0-ai/](https://github.com/lab0-ai/)
- **LinkedIn:** [https://www.linkedin.com/company/lab0-hq](https://www.linkedin.com/company/lab0-hq)
- **Product:** [https://lab0.ai/how-lab0-works](https://lab0.ai/how-lab0-works)

## People

- [Lakshya Gupta](people/lakshya-gupta) — Co-founder & CTO: IIT Bombay computer science graduate. Before Lab0 he was an early engineer at Emergent Labs, where he worked on scaling its agent platform. At Lab0 he describes his work as building the agent harness for ERP implementations.
- [Onkar Borade](people/onkar-borade) — Co-founder & CEO: IIT Bombay computer science graduate. He worked on the implementation side at Oracle, where he saw the implementation team grow larger than the development team, which led to Lab0.
- [Sujay Srivastava](people/sujay-srivastava) — Co-founder: Quantum computing graduate of IIT Madras. He previously built an AI startup for banking and financial services, where each rollout was a custom project.

## Engineering and product

### What the company documents

- They are building a durable agent runtime with checkpoints, retries, cancellation and recovery: long-running tasks must survive failures without repeating destructive actions. ([source](https://www.ycombinator.com/companies/lab0/jobs/kXEBDal-member-of-technical-staff-mts-agent-harness))
- Specialised agents (discovery, planning, configuration, testing, change request) share a semantic layer for each client and platform; context and memory link requirements, decisions, changes and test evidence across agents and sessions. ([source](https://www.ycombinator.com/companies/lab0/jobs/kXEBDal-member-of-technical-staff-mts-agent-harness))
- The engineering team builds CLIs, connectors, API wrappers and browser automation for enterprise platforms, plus evals, traces, approval gates and recovery tools, and deploys to cloud, self-hosted and on-prem environments. ([source](https://www.ycombinator.com/companies/lab0/jobs/kXEBDal-member-of-technical-staff-mts-agent-harness))
- Agents start read-only and a person grants write access per chat; high-risk operations need approval of the exact call; every write is prepared, journaled and checked by reading it back where the platform allows; dry runs on ServiceNow and SAP. ([source](https://lab0.ai/how-lab0-works))
- Testing includes ServiceNow ATF tests written and run on the instance, Salesforce Apex tests, Oracle API tests, and browser tests each run with a video, a trace and an explanation of the outcome. ([source](https://lab0.ai/how-lab0-works))
- Connections only to approved systems with encrypted credentials and allowlisted URLs; changes go to a test or sandbox environment first and promotion to production stays with the customer; an enforced spend limit caps model cost. ([source](https://lab0.ai/enterprise-security))
- The config agent writes connectors and workflows in languages such as ABAP and X++; Lab0 open-sourced xppc-macos, a compatibility layer that runs Microsoft's X++ compiler on Apple Silicon via Mono. ([source](https://github.com/lab0-ai/xppc-macos))

### Concepts behind the product

- **Durable execution:** Lets a multi-hour agent task checkpoint and resume after a crash without redoing work.
- **Idempotency and exactly-once side effects:** Retrying an agent step must not post a configuration change or journal entry twice in a live ERP.
- **Human-in-the-loop approval gates:** Their product grants write access per chat and needs approval of high-risk calls.
- **ERP change management (update sets, transports, sandboxes):** Changes move test to production through platform-native mechanisms.
- **Agent evals and tracing:** Proving an agent's configuration is correct needs test evidence and traces a consultant can review.

### Hard problems worth understanding

- Recovering a long-running agent task mid-way when some ERP writes succeeded and others did not, without duplicating or losing changes.
- Giving one agent harness consistent tools across platforms with very different APIs, permission models and change mechanisms (ABAP, X++, ServiceNow update sets, Salesforce metadata).
- Keeping context across sessions and agents so a test or change request traces back to the original requirement and decision.
- Running the same backend in cloud, self-hosted and on-prem customer environments.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely records each external side effect (an ERP write) with an idempotency key or journal entry so a resumed task can tell which writes already happened; this is inferred from the 'no repeated destructive actions' requirement, not documented.
- Likely keeps a per-platform metadata model (configuration objects, data models, APIs) as the 'semantic layer', since agents must reason over very different systems like Oracle Fusion and ServiceNow.

## Learning resources

- [Lab0 launch on YC: AI FDE for enterprise software](https://www.ycombinator.com/launches/QQr-lab0-ai-fde-for-enterprise-software) (article): The founders' own statement of the problem, product and backgrounds.
- [Lab0 (YC P26) Launch Video](https://www.youtube.com/watch?v=UDrqfnYWlLI) (video): Demo of the product from the launch post.
- [How Lab0 works](https://lab0.ai/how-lab0-works) (docs): Their own description of agents, approvals, journaled writes and testing per platform.
- [The definitive guide to Durable Execution (Temporal)](https://temporal.io/blog/what-is-durable-execution) (article): Explains the crash-proof execution model behind the durable agent runtime they are building.
- [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (article): How to keep long-running agents making steady progress across many context windows.
- [lab0-ai/xppc-macos](https://github.com/lab0-ai/xppc-macos) (code): Their open-source X++ compiler layer; shows the platform tooling the config agent depends on.

## Practical projects

### Intermediate: Crash-safe agent task runner

- **Build:** Build a small runner that executes an agent's tool calls as steps, journals each side effect with an idempotency key, and resumes after a killed process without repeating completed writes. Test it by killing the process at random points.
- **You would learn:** Durable execution, idempotency, checkpointing and recovery semantics.
- **Why it relates:** Mirrors their requirement that long-running tasks survive failures without repeating destructive actions.

### Intermediate: Approval-gated write proxy

- **Build:** Put a proxy in front of a sandbox API (e.g. a ServiceNow developer instance) that allows reads freely, queues writes for human approval of the exact call, then executes and reads back the result to verify it.
- **You would learn:** Permission scoping, human-in-the-loop design and read-back verification.
- **Why it relates:** Matches their read-only-by-default chats, exact-call approval and journaled, read-back writes.

### Advanced: Requirement-to-test traceability graph

- **Build:** Model requirements, design decisions, configuration changes and test results as a linked graph, and have an agent generate and run tests for a requirement while recording evidence. Query it to show what a change affects.
- **You would learn:** Context and memory design for agents, evidence trails and test generation.
- **Why it relates:** Matches their per-client semantic layer linking requirements, decisions, changes and test evidence.

## Questions worth discussing

- How does the runtime decide whether a step that crashed mid-write is safe to retry when the target ERP has no idempotency support?
- What does the semantic layer for a client and platform hold, and how is it kept in sync when the customer changes their configuration outside Lab0?
- How do you evaluate a configuration agent's output before it reaches a consultant: platform tests, read-back checks, or separate evals?
- What changes in the harness when it runs on-prem versus in your cloud, for example model access and tracing?
- How do the discovery, planning, config, testing and change-request agents hand work to each other?

## Not verified

- Funding amount and investors beyond Y Combinator not found.
- No personal website, GitHub profile, talks or podcasts found for Lakshya Gupta or the other founders.
- Technology stack (languages, frameworks, model providers) not stated publicly.
- Customer names other than Adobe (from the YC launch) not confirmed.

## Sources

- [https://lab0.ai/](https://lab0.ai/)
- [https://lab0.ai/careers](https://lab0.ai/careers)
- [https://lab0.ai/how-lab0-works](https://lab0.ai/how-lab0-works)
- [https://lab0.ai/enterprise-security](https://lab0.ai/enterprise-security)
- [https://www.ycombinator.com/companies/lab0](https://www.ycombinator.com/companies/lab0)
- [https://www.ycombinator.com/launches/QQr-lab0-ai-fde-for-enterprise-software](https://www.ycombinator.com/launches/QQr-lab0-ai-fde-for-enterprise-software)
- [https://www.ycombinator.com/companies/lab0/jobs/kXEBDal-member-of-technical-staff-mts-agent-harness](https://www.ycombinator.com/companies/lab0/jobs/kXEBDal-member-of-technical-staff-mts-agent-harness)
- [https://www.ycombinator.com/companies/lab0/jobs/cKpMEsc-forward-deployed-engineer-fde-enterprise-implementations](https://www.ycombinator.com/companies/lab0/jobs/cKpMEsc-forward-deployed-engineer-fde-enterprise-implementations)
- [https://github.com/lab0-ai/](https://github.com/lab0-ai/)
- [https://github.com/lab0-ai/xppc-macos](https://github.com/lab0-ai/xppc-macos)
- [https://www.youtube.com/watch?v=UDrqfnYWlLI](https://www.youtube.com/watch?v=UDrqfnYWlLI)
- [https://temporal.io/blog/what-is-durable-execution](https://temporal.io/blog/what-is-durable-execution)
- [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
