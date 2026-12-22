---
title: "Tilo"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "tilo"
generator: "job-garden: managed"
---

# Tilo

## At a glance

- **Website:** [https://tilo.so/](https://tilo.so/)

## Overview

- **What it does:** An open-source, AI-native Linux operating system where agents and people work on one computer: every app publishes typed actions that agents call and people press as buttons.
- **The problem:** Computer-use agents drive apps through screens built for people; Tilo gives agents the same checked actions as users, on shared live state, with attribution and undo.
- **Customers:** Developers and early adopters; not stated.
- **Industry:** Developer tools, operating systems, AI infrastructure
- **Location:** San Francisco (YC); founders studied at TUM in Munich
- **Size:** 2 (YC profile)
- **Funding:** Y Combinator, Fall 2026 batch
- **Hiring:** No open roles listed on YC (0 jobs).
- **Products:**
  - Tilo OS (early alpha, AGPL-3.0)
  - About fifty native apps (Writer, Sheets, Notes, Photos, Maps and more)
  - tilo-session to run alongside GNOME or KDE
  - Browser version

## Important links

- **Website:** [https://tilo.so/](https://tilo.so/)
- **Product:** [https://tilo.so/os](https://tilo.so/os)
- **Documentation:** [https://tilo.so/docs](https://tilo.so/docs)
- **GitHub:** [https://github.com/tilo-os/tilo](https://github.com/tilo-os/tilo)
- **YC profile:** [https://www.ycombinator.com/companies/tilo](https://www.ycombinator.com/companies/tilo)
- **Demo:** [https://tilo.coffee](https://tilo.coffee)

## People

- [Xaver Emmerling](people/xaver-emmerling) — Founder and CEO: Started programming at 12 and studied computer science through TUM's early admission program at 15; won the Bavarian state final of Jugend debattiert. Wants a desktop his 90-year-old grandmother could use without help.
- [Quinten Wolff](people/quinten-wolff) — Founder and CTO: Studied computer science through TUM's early admission program from age 14; built a patent workflow automation platform as lead of AI workflow development at BDPE, a Munich patent litigation firm.

## Engineering and product

### What the company documents

- Every app publishes typed actions that agents call and people press as buttons, so both work on the same live state. ([source](https://tilo.so/os))
- Each action's kind is derived: a view is a read, a verb or field edit is undoable, and an effect reaching outside the document is 'outside'; the kind decides undo and confirmation. ([source](https://tilo.so/docs/developers/task-permissions/))
- An agent is an ordinary member: scripts, agents and accessibility tools invoke the same checked action, and workspace grants decide whether an action is allowed, needs asking first, or is denied. ([source](https://tilo.so/docs/developers/task-permissions/))
- Hiding a pane is presentation, not authorization or data isolation; actions and effects must enforce their own requirements. ([source](https://tilo.so/docs/developers/task-permissions/))
- The developer guide recommends tests in TestApp that change a role while the app is open and check the pane disappears, invoke refuses and the resource is unchanged. ([source](https://tilo.so/docs/developers/task-permissions/))
- Changes are logged under their author's name and can be reverted in one click; files, workspaces and windows sync peer-to-peer over Iroh. ([source](https://tilo.so/os))
- Agents call app actions over MCP, and irreversible actions require permission. ([source](https://www.ycombinator.com/companies/tilo))

### Concepts behind the product

- **Capability and permission checks on actions, not UI:** Their core security rule.
- **Model Context Protocol (MCP):** How agents reach app actions.
- **Operation logs and undo:** Every change is attributed and reversible.
- **Peer-to-peer sync (Iroh):** How workspaces move between devices.

### Hard problems worth understanding

- Who confirms an outside action an agent triggers in a shared workspace
- Keeping people and several agents consistent on one live state
- Bringing ordinary Linux and Windows apps into a typed-action world

### Engineering assumptions (inferred, not confirmed by the company)

- The code samples (ActionKind, #\[action\]) indicate the apps and framework are written in Rust.

## Learning resources

- [Task permissions (developer guide)](https://tilo.so/docs/developers/task-permissions/) (docs): Action kinds, grants, panes and how to test permissions.
- [Build a Tilo app](https://tilo.so/docs/developers/) (docs): How apps publish actions.
- [Tilo OS overview](https://tilo.so/os) (article): The product as a whole: apps, history, sync.
- [Model Context Protocol specification](https://modelcontextprotocol.io/) (docs): The protocol agents use to call Tilo actions.
- [Iroh](https://www.iroh.computer/) (docs): The peer-to-peer library behind Tilo's sync.

## Practical projects

### Beginner: Typed actions over MCP

- **Build:** A tiny notes app whose create/edit/delete actions are exposed both as buttons and as MCP tools.
- **You would learn:** MCP servers, typed actions
- **Why it relates:** Tilo's one-action-for-both design

### Intermediate: Action kinds with undo and confirmation

- **Build:** Classify each action as read, undoable or outside; keep an attributed log with undo, and require confirmation for outside actions.
- **You would learn:** Operation logs, permission models
- **Why it relates:** Tilo's action kinds

### Advanced: Permission tests across roles

- **Build:** Change a member's role mid-session and assert the UI hides the pane, the action refuses and data is unchanged, for both a person and an agent.
- **You would learn:** Authorization testing
- **Why it relates:** Their TestApp guidance

## Questions worth discussing

- When an agent's action reaches outside the workspace, who gets the 'ask first' prompt?
- How are actions exposed over MCP, and how does an agent learn which ones it may call?
- How do you handle two agents editing the same live state?
- Which parts of the system are you looking for contributors on?

## Not verified

- Programming language (Rust inferred from code samples)
- Benchmark numbers against computer-use agents

## Sources

- [https://tilo.so/](https://tilo.so/)
- [https://tilo.so/about](https://tilo.so/about)
- [https://tilo.so/os](https://tilo.so/os)
- [https://tilo.so/docs](https://tilo.so/docs)
- [https://tilo.so/docs/developers/](https://tilo.so/docs/developers/)
- [https://tilo.so/docs/developers/task-permissions/](https://tilo.so/docs/developers/task-permissions/)
- [https://www.ycombinator.com/companies/tilo](https://www.ycombinator.com/companies/tilo)
