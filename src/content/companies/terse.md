---
title: "Terse"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "terse"
generator: "job-garden: managed"
---

# Terse

## At a glance

- **Website:** [https://useterse.ai/](https://useterse.ai/)

## Overview

- **What it does:** Open-source infrastructure for agents and multiplayer apps: Durable Actors are serverless functions that keep their own state.
- **The problem:** Agents and shared apps need state that survives restarts, which stateless functions do not give.
- **Customers:** Developers building agents, chat rooms and collaborative documents.
- **Industry:** Developer tools
- **Location:** New York on its site; San Francisco on its YC profile
- **Size:** 2 on its YC profile
- **Funding:** Y Combinator, Fall 2026
- **Hiring:** No roles found on its site.
- **Products:**
  - Durable Actors runtime (MIT)
  - Terse Cloud
  - TypeScript SDK

## Important links

- **Website:** [https://useterse.ai/](https://useterse.ai/)
- **Documentation:** [https://docs.useterse.ai](https://docs.useterse.ai)
- **Blog:** [https://useterse.ai/blog](https://useterse.ai/blog)
- **Demo:** [https://useterse.ai/demo](https://useterse.ai/demo)
- **YC profile:** [https://www.ycombinator.com/companies/useterse](https://www.ycombinator.com/companies/useterse)

## People

- [Thomas Karatzas](people/thomas-karatzas) — CEO and co-founder: Seven years at Apple as a staff engineer, working on Siri and Apple Intelligence.
- [Olivier Simard-Morissette](people/olivier-simard-morissette) — CTO and co-founder: Previously principal software engineer at Pigeon and senior engineer at Squarespace and The New York Times.

## Engineering and product

### What the company documents

- Every Actor has its own SQLite database and by default handles one call at a time. ([source](https://useterse.ai/))
- A durable execution engine can be built from persisted state plus an alarm, with the Actor's database as the journal. ([source](https://useterse.ai/blog/build-a-durable-execution-engine))
- The runtime is MIT-licensed and can be self-hosted. ([source](https://useterse.ai/blog))

### Concepts behind the product

- **Durable execution:** Functions that survive crashes and long waits.
- **Actor model:** One owner per piece of state, one message at a time.

### Hard problems worth understanding

- Exactly-once effects outside the system
- Placing and waking many small databases

### Engineering assumptions (inferred, not confirmed by the company)

- An external call that finished before its result was journaled probably has to be handled by idempotency in the step itself.

## Learning resources

- [Building a durable execution engine with Durable Actors](https://useterse.ai/blog/build-a-durable-execution-engine) (article): The design in working code.
- [Durable coding agent example](https://useterse.ai/examples/durable-coding-agent) (code): An agent loop inside an Actor.
- [What is durable execution](https://temporal.io/blog/what-is-durable-execution) (article): The established view of the same problem.

## Practical projects

### Advanced: Crash test for a journal

- **Build:** Run a workflow with an external call, kill it at random points and count duplicated or lost effects.
- **You would learn:** Idempotency, journaling, recovery
- **Why it relates:** Their durable execution post

## Questions worth discussing

- How should a step behave when the outside call succeeded but the result was never written?
- Where do Actors run in relation to their database?
- What was hardest in the multiplayer canvas demo?

## Not verified

- Location of the team; the site and the YC profile differ

## Sources

- [https://useterse.ai/](https://useterse.ai/)
- [https://useterse.ai/blog](https://useterse.ai/blog)
- [https://useterse.ai/blog/build-a-durable-execution-engine](https://useterse.ai/blog/build-a-durable-execution-engine)
- [https://www.ycombinator.com/companies/useterse](https://www.ycombinator.com/companies/useterse)
