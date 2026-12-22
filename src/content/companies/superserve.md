---
title: "Superserve"
date: 2026-12-15
tags:
  - company
  - job-outreach
draft: false
company_id: "superserve"
generator: "job-garden: managed"
---

# Superserve

## At a glance

- **Website:** [https://superserve.ai/](https://superserve.ai/)
- **Careers:** [https://superserve.ai/careers](https://superserve.ai/careers)

## Overview

- **What it does:** Virtual machines for long-running AI agents: each agent gets an isolated microVM that can be paused, resumed and forked.
- **The problem:** Cloud infrastructure was built for short requests; agents need machines that keep state, stay isolated and cost little while idle.
- **Customers:** Teams running agents, including Lindy and Phaser, both quoted on the homepage.
- **Industry:** AI agent infrastructure
- **Location:** San Francisco, with a small globally distributed team
- **Size:** 3 people on its YC profile
- **Funding:** Y Combinator, Fall 2026
- **Hiring:** Careers page lists a Software Engineer, Platform role (Senior/Staff), San Francisco or remote, and invites notes from people who do not see their role.
- **Products:**
  - Sandboxes on microVMs
  - Secrets: credentials swapped in at the network edge
  - Memory snapshots and forks
  - TypeScript and Python SDKs, CLI and MCP server

## Important links

- **Website:** [https://superserve.ai/](https://superserve.ai/)
- **Careers:** [https://superserve.ai/careers](https://superserve.ai/careers)
- **Documentation:** [https://docs.superserve.ai](https://docs.superserve.ai)
- **Blog:** [https://superserve.ai/blog/](https://superserve.ai/blog/)
- **GitHub:** [https://github.com/superserve-ai/superserve](https://github.com/superserve-ai/superserve)
- **YC profile:** [https://www.ycombinator.com/companies/superserve](https://www.ycombinator.com/companies/superserve)

## People

- [Pavitra Bhalla](people/pavitra-bhalla) — Founder and CEO: Previously a staff software engineer at Dosu, building code-reasoning agents.

## Engineering and product

### What the company documents

- Sandboxes are isolated environments powered by Firecracker microVMs. ([source](https://docs.superserve.ai))
- Secrets gives the sandbox a stand-in token and swaps in the real credential as the request leaves, only for allowed hosts. ([source](https://superserve.ai/blog/introducing-secrets/))
- Every request made with a secret is logged with method, host, path and status; the audit log keeps 7 days. ([source](https://docs.superserve.ai/secrets/audit.md))
- Egress rules accept IPs, CIDRs and domain patterns; allow rules take precedence over deny rules. ([source](https://docs.superserve.ai/sandbox/networking.md))

### Concepts behind the product

- **MicroVM snapshots:** They make pause, resume and fork possible.
- **Credential brokering:** Keeps keys out of a machine that runs untrusted code.

### Hard problems worth understanding

- Fast restore of full memory state
- Keeping streaming responses working through a credential proxy

### Engineering assumptions (inferred, not confirmed by the company)

- Swapping credentials inside HTTPS requests probably requires a trusted proxy on the host that terminates TLS.

## Learning resources

- [Give agents API access without putting credentials in the sandbox](https://superserve.ai/blog/introducing-secrets/) (article): Explains the threat and the design.
- [Firecracker](https://firecracker-microvm.github.io/) (docs): The virtual machine monitor underneath.
- [Superserve repository](https://github.com/superserve-ai/superserve) (code): The SDKs, CLI and docs.

## Practical projects

### Intermediate: Credential-swapping proxy

- **Build:** A small HTTP proxy that replaces a stand-in token with a real key for one allowed host and logs each request.
- **You would learn:** Proxying, allowlists, audit logs
- **Why it relates:** The same idea as Secrets

## Questions worth discussing

- What happens to open network connections when a sandbox is paused and resumed?
- When a machine is forked, how should two copies share one credential?
- Has anyone asked for a request to wait for a person's approval?

## Not verified

- Whether an approval step for outbound requests exists outside the public docs

## Sources

- [https://superserve.ai/](https://superserve.ai/)
- [https://superserve.ai/careers](https://superserve.ai/careers)
- [https://superserve.ai/blog/introducing-secrets/](https://superserve.ai/blog/introducing-secrets/)
- [https://docs.superserve.ai](https://docs.superserve.ai)
- [https://www.ycombinator.com/companies/superserve](https://www.ycombinator.com/companies/superserve)
