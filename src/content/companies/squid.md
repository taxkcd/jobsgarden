---
title: "Squid"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "squid"
generator: "job-garden: managed"
---

# Squid

## At a glance

- **Website:** [https://squid.energy/](https://squid.energy/)
- **Careers:** [https://squid.energy/jobs](https://squid.energy/jobs)

## Overview

- **What it does:** Squid builds a model repository for power-system planning: it imports electricity network models from the specialist tools utilities already use (PowerFactory, PSS/E, IPSA, CYME, ETAP), plus GIS layers, spreadsheets and studies, and resolves them into one versioned, governed model. Engineers and AI agents then validate, query, analyse and publish from that model, with scenarios, assumptions and evidence attached. Its YC tagline is 'AI agents for power grid planning'.
- **The problem:** Grid plans start from an engineering model but are assembled across queues, spreadsheets, studies and reports, so they drift away from the network that produced them. Models live in specialist tools, evidence in decks and spreadsheets, and assumptions in people's heads, which makes planning cycles slow, leaves teams asking which version is right, and makes decisions hard to defend while electrification makes the grid the bottleneck.
- **Customers:** Electricity network operators. National Grid DSO (National Grid Electricity Distribution) is the launch customer; the website says Squid is launching with Northern Powergrid and further European network operators.
- **Industry:** Energy software / power-system planning, grid data infrastructure, AI agents for engineering
- **Location:** London, United Kingdom (Squid Labs Ltd in the UK, Squid Group, Inc. in the US)
- **Size:** 5 people per the YC company page (team size 5).
- **Funding:** Y Combinator Winter 2026; the website also lists 20VC, Leap Forward Ventures and 33East as backers. Founded 2026. No round size published.
- **Hiring:** No open roles are listed on the Squid jobs page, the YC jobs page or its Rippling board. The jobs page invites people with deep experience in power systems, utility planning, enterprise software or energy data infrastructure to get in touch even when nothing fits.
- **Products:**
  - Model repository: import and resolve network models and context into one CIM (CGMES) based model, with every version, scenario and source kept and any two versions diffable
  - Model control: asset resolution across formats, topology and parameter checks, scenarios that branch and merge against an approved baseline, with engineer approval
  - Model interfaces: exchange approved models, query the network, and publish public, shared or private views (for example National Grid DSO's FlexPortal)
  - Planning agents: AI plans a study, assembles the approved model and assumptions, calls an approved analysis engine (for example AC load flow), compares options and returns a replayable result for engineer review
  - CIM Explorer: a visual, interactive interface over a distribution network's CIM model for non-specialists

## Important links

- **Website:** [https://squid.energy/](https://squid.energy/)
- **Careers:** [https://squid.energy/jobs](https://squid.energy/jobs)
- **YC profile:** [https://www.ycombinator.com/companies/squid](https://www.ycombinator.com/companies/squid)
- **LinkedIn:** [https://www.linkedin.com/company/squid-energy/](https://www.linkedin.com/company/squid-energy/)

## People

- [Conor Jones](people/conor-jones) — Co-founder & CEO: Previously at Octopus Energy, BCG and National Grid, per his YC founder profile. Quoted in the National Grid DSO announcement on CIM Explorer turning complex network models into a visual interface.
- [George Kolokotronis](people/george-kolokotronis) — Co-founder & CTO: Former Head of Tech at Octopus Energy, previously at AWS, studied at Cambridge; describes himself as a repeat energy/cleantech founder, per his YC founder profile.

## Engineering and product

### What the company documents

- Squid imports PowerFactory, PSS/E, IPSA, CYME and ETAP exports, GIS layers, spreadsheets and studies, and resolves and validates them against CIM (CGMES): schema, CGMES profile, topology, units and duplicate records. ([source](https://squid.energy/))
- Every model version, scenario and source is kept without overwriting the approved baseline; any two versions can be diffed, and scenarios branch and merge back after approval. ([source](https://squid.energy/))
- Model control shows what was supplied, what Squid inferred, what changed and what still needs an engineer (inferred topology connections, parameter conflicts for review, source coverage). ([source](https://squid.energy/))
- For analysis, an agent plans study cases, assembles the approved model and assumptions, calls an approved analysis engine (AC load flow, N-1, thermal and voltage checks), compares options and returns a replayable, cited result for engineer review; AI plans the study and the solver does the physics. ([source](https://squid.energy/))
- Squid contributes to the GB CIM Advisory Group and runs its own programme benchmarking AI agents on real power-system engineering tasks. ([source](https://squid.energy/))
- It operates at the planning layer, not the control layer, never writes to OT, SCADA or ADMS, and states ISO 27001:2022 and SOC 2 Type I and II certification. ([source](https://squid.energy/security))
- Its CIM Explorer turns National Grid Electricity Distribution's network model into a visual, interactive interface for local authorities, developers, flexibility providers and consumer groups. ([source](https://theenergyst.com/national-grid-dso-partners-with-squid-to-improve-accessibility-of-electricity-network-data/))
- The product runs in the browser and centres a workspace on a live, versioned grid model with evidence and assumptions attached. ([source](https://www.ycombinator.com/launches/PHP-squid-ai-powered-grid-planning-in-your-browser))

### Concepts behind the product

- **CIM / CGMES (IEC 61970/61968):** The common standard Squid resolves every model into and contributes to through the GB CIM Advisory Group.
- **Power flow (AC load flow) and N-1 contingency analysis:** The physics the analysis engine runs for each study case.
- **Thermal and voltage limits, network constraints and reinforcement:** What a planning study checks and what options release capacity.
- **Connection queues and flexibility markets:** The planning questions customers ask: which projects can connect, and where flexibility is needed.
- **Data versioning and lineage:** The repo model of versions, diffs, branches and audit trails.
- **Tool-using LLM agents with human approval:** Agents plan and run studies but engineers approve results.

### Hard problems worth understanding

- Each vendor format models the network differently, so lossless conversion to one CIM model is hard.
- Source data is often incomplete or inconsistent, so inferred topology and parameters must stay visible and reviewable.
- Agent results have to be reproducible and defensible to regulators and engineers.
- Utilities are regulated and security-conscious, so deployment, access control and auditability carry as much weight as features.

### Engineering assumptions (inferred, not confirmed by the company)

- The 'repo' framing suggests a Git-like data model for network objects: content-addressed versions, object-level diffs and merge conflict resolution on a CIM graph.
- Approved analysis engines are probably the utilities' own tools (PowerFactory, PSS/E) driven through their APIs, possibly alongside open-source solvers; the site does not name the engine.
- Resolving duplicate assets across formats and GIS likely needs entity matching on names, coordinates and electrical parameters, with a human review queue.
- The agent benchmark presumably scores agents on tasks with known solver answers, such as finding a constraint or comparing reinforcement options.

## Learning resources

- [ENTSO-E: CIM for grid models exchange (CGMES)](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/) (docs): The CGMES standard Squid validates every imported model against.
- [pandapower documentation](https://pandapower.readthedocs.io/en/latest/) (docs): An open-source Python power-flow library: the quickest way to learn load flow, contingencies and network models by code.
- [pypowsybl (PowSyBl) documentation](https://pypowsybl.readthedocs.io/en/stable/) (docs): Open-source grid analysis that reads CGMES and runs load flow and security analysis, close to Squid's import-then-solve flow.
- [National Grid DSO partners with Squid to improve accessibility of electricity network data](https://theenergyst.com/national-grid-dso-partners-with-squid-to-improve-accessibility-of-electricity-network-data/) (article): Describes CIM Explorer and what the launch customer wanted from it.
- [Squid on Launch YC: AI-powered grid planning in your browser](https://www.ycombinator.com/launches/PHP-squid-ai-powered-grid-planning-in-your-browser) (article): The founders' own framing of the problem, the product and who they want to work with.

## Practical projects

### Beginner: Load flow on a test network

- **Build:** Load an IEEE test case in pandapower, run an AC power flow, then add a load and list lines and buses that break thermal or voltage limits.
- **You would learn:** Power flow basics and what a network constraint is.
- **Why it relates:** The study the Squid agent runs through an analysis engine.

### Intermediate: Diff two versions of a grid model

- **Build:** Export a CGMES or pandapower network, change a few lines and transformers, and write a tool that reports added, removed and changed objects by ID and parameter.
- **You would learn:** Network data models, object identity and versioning.
- **Why it relates:** Squid's repository keeps every version and diffs any two.

### Advanced: Agent that compares reinforcement options

- **Build:** Give an LLM tools to modify a pandapower network and run N-1 load flows; ask which of three reinforcements releases the most capacity, and have it return a cited, replayable result.
- **You would learn:** Tool-using agents where the solver, not the model, does the physics.
- **Why it relates:** Mirrors 'AI plans the study, the solver does the physics'.

## Questions worth discussing

- How do you resolve the same asset arriving from PowerFactory, GIS and a spreadsheet, and how is an inferred value shown to the engineer?
- What does a merge conflict look like between two scenarios of a network model, and who resolves it?
- Which analysis engines do the agents call today, and how do you make a study replayable across engine versions?
- What tasks are in your agent benchmark, and where do agents still fail on power-system work?
- What did the National Grid DSO FlexPortal deployment teach you about publishing models to non-specialists?

## Not verified

- The analysis engine behind the agent studies is not named.
- The benchmark programme's tasks and results are not published.
- The National Grid DSO announcement page refused a scripted fetch, so its contents were not read directly.
- A third-party magazine says Octopus Energy is a customer; no primary source confirms it.
- Funding amounts from 20VC, Leap Forward Ventures and 33East are not published.

## Sources

- [https://squid.energy/](https://squid.energy/)
- [https://squid.energy/jobs](https://squid.energy/jobs)
- [https://squid.energy/security](https://squid.energy/security)
- [https://www.ycombinator.com/companies/squid](https://www.ycombinator.com/companies/squid)
- [https://www.ycombinator.com/launches/PHP-squid-ai-powered-grid-planning-in-your-browser](https://www.ycombinator.com/launches/PHP-squid-ai-powered-grid-planning-in-your-browser)
- [https://theenergyst.com/national-grid-dso-partners-with-squid-to-improve-accessibility-of-electricity-network-data/](https://theenergyst.com/national-grid-dso-partners-with-squid-to-improve-accessibility-of-electricity-network-data/)
