---
title: "Keythorn"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "keythorn"
generator: "job-garden: managed"
---

# Keythorn

## At a glance

- **Website:** [https://keythorn.com/](https://keythorn.com/)

## Overview

- **What it does:** Keythorn is building insurance for AI agents. It stress tests a company's agents, monitors them, and turns the findings into a risk profile; companies use the profile to fix their agents and get through enterprise procurement, and Keythorn uses it to place AI liability coverage. The website describes three steps: assess AI systems technically, certify them against recognized standards, and place coverage.
- **The problem:** Companies ship AI agents, chatbots and autonomous workflows into production faster than insurers can evaluate them. Each agent makes decisions that carry liability, so enterprise deals stall on liability questions and regulated industries stay closed, while carriers have no in-house way to assess the risk.
- **Customers:** Two sides: companies deploying AI (agents, chatbots, autonomous workflows) that need coverage to close enterprise deals and enter regulated industries, and insurance carriers that want to write an AI line they cannot evaluate in-house. The site offers a waitlist; no named customers were found.
- **Industry:** Insurtech / AI liability insurance, AI agent security and evaluation
- **Location:** San Francisco, California
- **Size:** 3 employees (a16z speedrun profile); the website lists two co-founders and one member of technical staff.
- **Funding:** Backed by a16z speedrun (Residency 007), Okta co-founder Frederic Kerrest, insurance executives and cybersecurity researchers, per the speedrun profile. Founded 2026. No round size published.
- **Hiring:** No open roles listed. The website's 'Work with us' section invites people to discuss roles and describes the work as foundational: how AI gets measured, priced and trusted.
- **Products:**
  - AI risk assessment: technical stress testing and monitoring of a company's agents, producing a risk profile
  - Certification of AI systems against recognized standards
  - AI liability coverage for companies deploying AI (placement described as upcoming: 'will place coverage')
  - For insurance carriers: sourcing, assessment and technical underwriting of AI risk on the carrier's paper, with early capacity partners

## Important links

- **Website:** [https://keythorn.com/](https://keythorn.com/)
- **Accelerator profile:** [https://speedrun.a16z.com/companies/keythorn](https://speedrun.a16z.com/companies/keythorn)
- **LinkedIn:** [https://www.linkedin.com/company/keythorn](https://www.linkedin.com/company/keythorn)

## People

- [Casey Tewey](people/casey-tewey) — Co-founder & CEO: MIT '25. Played varsity baseball at MIT, was tech lead at Chromatic, and chaired MIT's entrepreneurship board, per the speedrun profile.
- [Michael Wong](people/michael-wong) — Co-founder & CTO: Studied CS at MIT (MIT '25), did ML research and swam varsity. Previously founded a YC company that raised $2M+ and grew to $300K ARR, per the speedrun profile.
- [Philip Li](people/philip-li) — Member of Technical Staff: MIT '24, per the Keythorn website.

## Engineering and product

### What the company documents

- Keythorn stress tests AI agents, monitors them, and turns the findings into a risk profile used both for fixing agents and for placing coverage. ([source](https://speedrun.a16z.com/companies/keythorn))
- The company assesses AI systems technically and certifies them against recognized standards before coverage is placed; it describes this as technical underwriting rather than legacy assumptions. ([source](https://keythorn.com/))
- For carriers it offers to source, assess and technically underwrite AI risk on the carrier's paper. ([source](https://keythorn.com/))
- The speedrun profile tags the company AI Agents, Insurtech and Cybersecurity. ([source](https://speedrun.a16z.com/companies/keythorn))

### Concepts behind the product

- **Prompt injection and agent hijacking:** The most common way a deployed agent is made to take harmful actions; central to any stress test.
- **AI red teaming and evaluation harnesses:** How an agent's failure modes are measured repeatably before a risk can be priced.
- **Underwriting, frequency and severity:** How insurers turn measured failures into a price and coverage limits.
- **Runtime monitoring and observability for LLM agents:** Continuous evidence that the risk profile still holds after deployment.
- **AI risk frameworks (NIST AI RMF, AIUC-1):** The standards a certification step is measured against.

### Hard problems worth understanding

- Little historical loss data exists for AI agent failures, so pricing has to lean on technical testing.
- Agents change with every model, prompt or tool update, so an assessment can go stale quickly.
- Test results have to map to losses an insurer and a buyer both accept as meaningful.

### Engineering assumptions (inferred, not confirmed by the company)

- Stress testing likely means automated red teaming of customer agents: prompt injection, jailbreaks, tool misuse, data leakage and unsafe actions, run as repeatable test suites.
- Monitoring probably means ingesting production traces or logs from deployed agents to track failure rates over time, which would feed pricing and renewals.
- 'Recognized standards' plausibly includes AIUC-1, the NIST AI RMF and ISO/IEC 42001; the site does not name them.
- A risk profile that drives pricing needs failure frequency and severity estimates per agent and use case, so the engineering likely mixes evaluation harnesses with actuarial-style modelling.

## Learning resources

- [AIUC-1: the technical standard for AI agents](https://www.aiuc-1.com/) (docs): A certification standard for agents built around technical testing and tied to insurance; shows what 'certify against recognized standards' can look like in practice.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) (docs): The US reference framework for AI risk that buyers and procurement teams ask about.
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) (docs): A shared list of the failure classes a stress test of an LLM agent would cover.
- [AgentDojo: evaluating prompt injection attacks and defenses for LLM agents](https://arxiv.org/abs/2406.13352) (paper): A benchmark environment for attacking tool-using agents; close to what technical stress testing of agents involves.
- [What if AI goes rogue? This startup wants to write the insurance policy](https://www.thestar.com.my/tech/tech-news/2025/07/31/what-if-ai-goes-rogue-this-startup-wants-to-write-the-insurance-policy) (article): Explains the AI agent insurance market Keythorn is entering and why insurers and buyers want it.
- [Munich Re aiSure: insurance for AI performance](https://www.munichre.com/en/solutions/for-industry-clients/insure-ai.html) (article): An established reinsurer's AI cover; useful for how a carrier frames AI risk on its own paper.

## Practical projects

### Beginner: Prompt injection test suite for a toy agent

- **Build:** Build a small tool-using agent (email or file tools in a sandbox) and a script that runs a fixed set of injection and jailbreak cases against it, recording pass or fail per case.
- **You would learn:** How agents fail under adversarial input and how to make tests repeatable.
- **Why it relates:** Mirrors the stress testing step Keythorn runs on customer agents.

### Intermediate: Risk profile from test results

- **Build:** Run the suite across two or three agent configurations, group failures by category and severity, and generate a one-page risk profile with failure rates and the worst cases.
- **You would learn:** Turning raw evaluation results into a report a non-engineer can act on.
- **Why it relates:** Keythorn turns what it finds into a risk profile used for fixes and procurement.

### Advanced: Toy pricing model for agent liability

- **Build:** Assign each failure category an assumed loss size, combine measured failure rates with a usage volume to estimate expected annual loss, and show how a premium and a deductible change as the agent is hardened.
- **You would learn:** Frequency and severity modelling, and the link between technical test results and a price.
- **Why it relates:** Connects to Keythorn's technical underwriting of AI risk for carriers.

## Questions worth discussing

- What does a stress test cover today, and how do you keep it current as a customer changes models, prompts or tools?
- How do you turn test and monitoring results into numbers a carrier will accept for pricing without loss history?
- Which standards do you certify against, and how much of the assessment is automated versus manual review?
- What does monitoring a deployed agent look like technically: traces, logs, or an SDK in the customer's stack?
- Which kinds of agent failures do buyers and procurement teams worry about most in practice?

## Not verified

- The site does not name the standards used for certification or the carriers it works with.
- The CTO's earlier YC company is not named on the speedrun profile and was not identified.
- The company X account linked from the speedrun profile did not load for a script, so it is left out.
- Coverage placement is described in the future tense ('will place coverage'); whether policies have been bound is not stated.
- No press coverage, blog, documentation or talks by Keythorn were found.

## Sources

- [https://keythorn.com/](https://keythorn.com/)
- [https://speedrun.a16z.com/companies/keythorn](https://speedrun.a16z.com/companies/keythorn)
- [https://speedrun.a16z.com/companies/keythorn/casey-tewey](https://speedrun.a16z.com/companies/keythorn/casey-tewey)
- [https://speedrun.a16z.com/companies/keythorn/michael-wong](https://speedrun.a16z.com/companies/keythorn/michael-wong)
