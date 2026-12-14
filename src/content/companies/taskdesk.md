---
title: "Taskdesk"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "taskdesk"
generator: "job-garden: managed"
---

# Taskdesk

## At a glance

- **Website:** [https://taskdesk.dev/](https://taskdesk.dev/)
- **Careers:** [https://taskdesk.dev/careers](https://taskdesk.dev/careers)

## Overview

- **What it does:** Taskdesk is open-source (MIT), self-hosted software that runs background AI agents (Claude Code, Codex, Antigravity, OpenRouter or local models) on your own server with your tools, logins and connectors. Agents work until the task is done and bring the person only what needs them, as approval or question cards on web, desktop, phone, WhatsApp, Slack or email.
- **The problem:** Coding and task agents stop when the laptop closes, need constant watching, and cannot safely use real accounts: handing an agent passwords, card numbers or payment rights is risky. Taskdesk keeps agents running on a server and keeps secrets and approvals out of the agent's reach.
- **Customers:** Individual developers and small teams who already use Claude Code or Codex and want agents to run in the background with their own accounts; the team runs its own company on it (bots ship releases, review pull requests and sort the inbox).
- **Industry:** Developer tools / AI agent infrastructure, open source
- **Location:** Sauerbier & Gutberlet GmbH, Dossenheim near Heidelberg, Germany (legal notice); team fully remote.
- **Size:** Small team; GitHub shows two main contributors (the managing directors) and a handful of others. Hiring three people.
- **Funding:** No funding announcement found.
- **Hiring:** Three remote roles (US or anywhere, as employees with a local contract): Software Engineer (full-time, $76k-98k), Student Software Engineer (part-time, $22-27/h), Open Source Developer Advocate (part-time, $38-54/h), per taskdesk.dev/careers and the December 2026 HN Who is hiring post.
- **Products:**
  - Taskdesk server: Node/TypeScript service that drives agent sessions through the Claude Agent SDK, Codex SDK or ACP, with schedules, connectors and a private network
  - Apps: web (React), desktop (Electron), iPhone (Swift) and Android (Kotlin), with the same features on each
  - Bots: long-running agents given an outcome, a budget and a level of autonomy, reporting only what is new
  - Password manager and vault integration (own vaults, 1Password, Bitwarden, KeePass): Taskdesk types logins, one-time codes and cards so the agent never sees them
  - Taskdesk Cloud: hosted server capacity, announced as coming soon

## Important links

- **Website:** [https://taskdesk.dev/](https://taskdesk.dev/)
- **Careers:** [https://taskdesk.dev/careers](https://taskdesk.dev/careers)
- **Documentation:** [https://taskdesk.dev/docs/](https://taskdesk.dev/docs/)
- **GitHub:** [https://github.com/taskdeskdev/taskdesk](https://github.com/taskdeskdev/taskdesk)
- **Product:** [https://taskdesk.dev/security](https://taskdesk.dev/security)
- **Blog:** [https://taskdesk.dev/changelog/](https://taskdesk.dev/changelog/)
- **Demo:** [https://www.youtube.com/watch?v=nbkH8ISpltU](https://www.youtube.com/watch?v=nbkH8ISpltU)
- **LinkedIn:** [https://www.linkedin.com/company/taskdeskapp](https://www.linkedin.com/company/taskdeskapp)

## People

- [Janik Sauerbier](people/janik-sauerbier) — Managing director (co-founder): Managing director of Sauerbier & Gutberlet GmbH, which publishes Taskdesk. His GitHub profile lists Entrepreneurship & Computer Science with CDTM, TUM, UC Berkeley, University of Mannheim and Seoul National University. Posted Taskdesk's roles in the December 2026 HN Who is hiring thread; second-largest contributor to the repository.
- [Tim Gutberlet](people/tim-gutberlet) — Managing director (co-founder): Managing director of Sauerbier & Gutberlet GmbH. His GitHub profile lists co-founder of InsurMagic and Computer Science & Economics at the University of Oxford. Largest contributor to the Taskdesk repository.

## Engineering and product

### What the company documents

- Apps (web, desktop, phone) talk to a Node service that drives agent sessions through the Claude Agent SDK, Codex SDK or ACP; agents report back through Taskdesk MCP tools such as ask_user and report_done, which become cards in the apps. After each stop an orchestrator decides whether to continue, answer the agent itself, or ask the person. ([source](https://github.com/taskdeskdev/taskdesk))
- Stack: TypeScript and Node on Linux for the server; React web app, Electron desktop, Swift iPhone and Kotlin Android apps; pnpm and Vite; Baileys for WhatsApp; Ubuntu 24.04 recommended. ([source](https://github.com/taskdeskdev/taskdesk))
- Agents never see passwords, one-time codes or card numbers: Taskdesk fills them itself (login_fill, login_otp, card_fill), only on the item's own site, rechecking the page address just before typing. On-request vaults seal the token to the user's device keys so the server cannot open them alone. ([source](https://taskdesk.dev/docs/security-model.html))
- Approvals for running jobs on a Mac are signed by the paired iPhone's Secure Enclave key (Face ID) or Touch ID, last at most 24 hours and are checked against the Mac's own clock, so a compromised server cannot create or extend them. ([source](https://taskdesk.dev/docs/security-model.html))
- Each person on a shared server gets their own Linux user started through a root wrapper; incognito tasks run with their own uid, empty home and no connectors. Agents reach Taskdesk only through their task's MCP endpoint on loopback with a per-task token. The docs say normal tasks are not sandboxed and a prompt injection can still misuse what an agent can reach. ([source](https://taskdesk.dev/docs/security-model.html))
- The private network uses a pinned Headscale with its own relay and STUN, a userspace tailscaled on the server, and a Go tsnet node with a loopback proxy on each device (no system VPN or root); join codes work for one device and expire after 30 minutes. ([source](https://taskdesk.dev/docs/mesh.html))
- Supply-chain rule: no dependency younger than 3 days, every version pinned; Mac and Windows apps signed, Linux packages from a signed repository; no telemetry or analytics. ([source](https://taskdesk.dev/security))
- Ships about twice a week in the open; recent betas added per-connector approval, task tokens for MCP requests in server mode, Codex cost attribution per account, and scheduled runs that survive restarts. ([source](https://taskdesk.dev/changelog/))

### Concepts behind the product

- **Model Context Protocol (MCP):** Connectors and Taskdesk's own tools (ask_user, report_done) are MCP servers.
- **Secure Enclave and device-bound keys:** Approvals and sealed vault tokens rely on keys the server never holds.
- **WireGuard, Tailscale and Headscale:** The private network that keeps the app off the public internet.
- **Prompt injection and least privilege:** The stated threat: agents run with full access, so the boundary is what they can reach.
- **Linux user isolation:** Multi-person servers separate people by Unix user, not containers.
- **Agent orchestration loops:** Deciding after each agent stop whether to continue, answer or escalate.

### Hard problems worth understanding

- Letting agents act with real accounts while a prompt injection can still steer them.
- Making approvals unforgeable by a compromised server.
- Keeping long-running agent sessions, schedules and connectors reliable across restarts and engine changes.
- Simple self-hosting (install, update, backup) on any Linux server.
- Feature parity across web, desktop, iPhone and Android with a small team.

### Engineering assumptions (inferred, not confirmed by the company)

- The orchestrator that decides whether to continue or ask the person is probably itself a model call with rules around budget and autonomy level.
- Moving a task to another engine when quota runs out likely needs a portable representation of the conversation and memory across Claude Code, Codex and others.
- Keeping feature parity across five clients with a small team suggests most logic lives on the server and the apps are thin.

## Learning resources

- [Taskdesk security model](https://taskdesk.dev/docs/security-model.html) (docs): The clearest statement of what they protect, how approvals are signed and where the limits are.
- [The Taskdesk network](https://taskdesk.dev/docs/mesh.html) (docs): Detailed design of the Headscale-based private network and its trade-offs.
- [taskdeskdev/taskdesk on GitHub](https://github.com/taskdeskdev/taskdesk) (code): The whole product is public; the README architecture diagram and server/ are the place to start.
- [Taskdesk: hand it over, it gets done](https://www.youtube.com/watch?v=nbkH8ISpltU) (video): The team's own film of the product in use.
- [Model Context Protocol](https://modelcontextprotocol.io/) (docs): The protocol behind their connectors and agent tools.
- [Changelog](https://taskdesk.dev/changelog/) (article): Shows what they ship each week and what is currently being worked on.

## Practical projects

### Beginner: An MCP ask_user tool

- **Build:** Write a small MCP server with ask_user and report_done tools that an agent such as Claude Code can call, and show the questions as cards on a web page where a person answers them.
- **You would learn:** MCP tool definitions and how an agent hands control back to a person.
- **Why it relates:** Taskdesk's cards come from its own MCP tools ask_user and report_done.

### Intermediate: Secret fill without exposure

- **Build:** Give a browser-automation agent a login_fill tool that takes only a site name, checks the current page's origin, and types the password from a local vault so it never appears in the agent's context or logs.
- **You would learn:** Origin checks, keeping secrets out of model context, and audit logging.
- **Why it relates:** Mirrors Taskdesk's login_fill design where the agent never sees the secret.

### Advanced: Device-signed approvals

- **Build:** Build a server that queues approval requests and a client that signs grants with a key held in a platform authenticator (WebAuthn), with expiry checked by the executing machine; show that a tampered server cannot forge or extend a grant.
- **You would learn:** Public-key signatures, WebAuthn, and threat modelling a compromised server.
- **Why it relates:** Taskdesk's computer guard accepts only grants signed by the phone's Secure Enclave.

## Questions worth discussing

- How does the orchestrator decide, after an agent stops, whether to continue, answer it itself or ask the person?
- When a task moves to another engine on quota exhaustion, what state goes with it and what is lost?
- Since normal tasks are not sandboxed, which prompt-injection cases worry you most, and what comes after per-connector approval?
- How do you keep five clients at feature parity with a small team: shared code, or a thin-client rule?
- What does a typical week look like for the Software Engineer between server work, apps and community pull requests?

## Not verified

- No funding or investor information was found.
- Founders' LinkedIn profiles were not looked up; backgrounds come from their GitHub bios only.
- Usage numbers beyond GitHub stars (about 134 on 2026-12-14) were not found; the site has a live stats page not read.

## Sources

- [https://taskdesk.dev/](https://taskdesk.dev/)
- [https://taskdesk.dev/careers](https://taskdesk.dev/careers)
- [https://taskdesk.dev/careers-software-engineer.html](https://taskdesk.dev/careers-software-engineer.html)
- [https://taskdesk.dev/security](https://taskdesk.dev/security)
- [https://taskdesk.dev/legal.html](https://taskdesk.dev/legal.html)
- [https://taskdesk.dev/docs/](https://taskdesk.dev/docs/)
- [https://taskdesk.dev/docs/security-model.html](https://taskdesk.dev/docs/security-model.html)
- [https://taskdesk.dev/docs/mesh.html](https://taskdesk.dev/docs/mesh.html)
- [https://taskdesk.dev/changelog/](https://taskdesk.dev/changelog/)
- [https://github.com/taskdeskdev/taskdesk](https://github.com/taskdeskdev/taskdesk)
- [https://news.ycombinator.com/item?id=50841946](https://news.ycombinator.com/item?id=50841946)
