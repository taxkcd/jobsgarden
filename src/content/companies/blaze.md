---
title: "Blaze"
date: 2026-12-22
tags:
  - company
  - job-outreach
draft: false
company_id: "blaze"
generator: "job-garden: managed"
---

# Blaze

## At a glance

- **Website:** [https://blaze.money/](https://blaze.money/)
- **Careers:** [https://blaze.money/careers](https://blaze.money/careers)

## Overview

- **What it does:** Blaze is an agentic finance platform: an AI CFO for small businesses, founders, property managers and short-term rental operators. It connects bank accounts, books and business platforms, then categorizes and reconciles transactions, pays bills, follows up on receivables, drafts owner statements and forecasts cash. Money only moves on the owner's approval, in stablecoins or through bank rails.
- **The problem:** Lean teams cannot afford a finance function (the YC launch puts it at $10,000-20,000 a month), so bills are paid late, unused subscriptions pile up and runway problems surface late; the work is not hard but is constant and spread across many tools.
- **Customers:** Founders and startups, small businesses and solopreneurs, property managers and short-term rental managers; earlier, digital nomads and expats sending money across borders.
- **Industry:** Fintech: payments, cross-border money movement and AI finance agents
- **Location:** Remote across time zones, with Mexico City (CDMX) as home base (careers page).
- **Size:** Team size: 5 (YC jobs page)
- **Funding:** Y Combinator Summer 2024 (S24); founded 2023. The website has an investors page; no round size was found.
- **Hiring:** The careers page lists a Founding Engineer (CDMX / Remote / Full-time, full-stack, React Native, Expo, $80K-150K + 1-2% equity) and an In-House Content Creator (contract). The YC jobs page lists one role: a commission-based Sales Intern, remote across the Americas.
- **Products:**
  - Blaze AI CFO: chat-based finance agent in the dashboard (cash, runway, bills, receivables, forecasts, reconciliation, duplicate detection)
  - Blaze CLI with Agent Mode (npx @blaze-money/cli) and a built-in MCP server exposing 74 tools for Claude Desktop, Cursor, Claude Code and Codex
  - Skills marketplace: reviewed finance workflows added to the AI CFO (e.g. short-term rental owner statements, vendor spend watch)
  - Owner statements and owner portal for short-term rental managers (Guesty and Airbnb data)
  - Global accounts and cross-border payments: USDC on/off-ramps across 80+ currencies, payment links, checkout widget and hosted checkout, API and TypeScript SDK

## Important links

- **Website:** [https://blaze.money/](https://blaze.money/)
- **YC profile:** [https://www.ycombinator.com/companies/blaze-2](https://www.ycombinator.com/companies/blaze-2)
- **Careers:** [https://blaze.money/careers](https://blaze.money/careers)
- **Documentation:** [https://docs.blaze.money/](https://docs.blaze.money/)
- **Blog:** [https://blaze.money/blog](https://blaze.money/blog)
- **GitHub:** [https://github.com/blaze-xyz](https://github.com/blaze-xyz)
- **LinkedIn:** [https://www.linkedin.com/company/useblazeapp](https://www.linkedin.com/company/useblazeapp)
- **Contact:** [https://blaze.money/contact](https://blaze.money/contact)

## People

- [Faiyam Rahman](people/faiyam-rahman) — Co-founder & CEO: Full-stack engineer with a bachelor's in mathematics from Duke and a master of engineering from Cornell Tech. The company story says the founders started Blaze after travelling post-covid and running into payment friction with friends in Bali, Mexico, India and Portugal.
- [Luc Succès](people/luc-succ-s) — Co-founder & CTO: Two-time VC-backed founder: Often, a keyboard app that reached #1 on the App Store with over 400k downloads, and Seasons, a high-end menswear rental service scaled to $1M ARR. Led teams at Artsy and Spotify; has lived and worked in over 50 countries.

## Engineering and product

### What the company documents

- Agent Mode is a multi-turn Claude tool-use loop over read and write tools that mirror the CLI (balance, customers, transfers, payment links, FX quotes, bills, bank insights, contacts); a confirmation gate shows recipient, amount and fees and waits for an explicit yes before any money-movement tool runs. ([source](https://docs.blaze.money/guides/agent-mode))
- The final guarantee is server-side: an API key without the PAYOUTS_WRITE scope is rejected by the API whatever the model intends, so a read-only key cannot move money. ([source](https://docs.blaze.money/guides/agent-mode))
- The agent keeps a persistent memory file for recurring payment patterns (e.g. 'pay my rent') and logs each completed payment for deduplication; it never retries after a network error and warns on the same recipient and amount within 24 hours. ([source](https://docs.blaze.money/guides/agent-mode))
- Duplicate detection has a backward-looking scan (tunable window_days, amount_tolerance_percent, min_amount_cents) and a read-only pre-check before a payment that errs toward flagging so a human decides. ([source](https://docs.blaze.money/guides/ai-cfo/duplicate-detection))
- Bill payment runs a duplicate pre-check and shows a Confirm payment card; opt-in auto-pay fires only if the amount is under the lesser of 1% of balance or $500, the payee cleared a 24-hour new-payee hold and no duplicate is flagged. ([source](https://docs.blaze.money/guides/ai-cfo/bill-payment))
- The CLI includes an MCP server exposing 74 tools for Claude Desktop, Cursor, Claude Code and Codex. ([source](https://docs.blaze.money/guides/mcp-setup))
- The API supports Idempotency-Key headers on payouts, transfers, payment links and customers (same key with different parameters returns 409), and supports ACH, Same-Day ACH, Fedwire, FedNow, RTP, SEPA, SPEI and PIX rails. ([source](https://docs.blaze.money/idempotency))

### Concepts behind the product

- **Tool-use agents with confirmation gates:** Every money-moving action waits for explicit human approval.
- **Scoped API keys / least privilege:** Safety is enforced by the server, not by the prompt.
- **Idempotency in payment APIs:** Prevents duplicate payouts on retries.
- **Bank reconciliation and categorization:** Core pre-accounting work the AI CFO automates.
- **Model Context Protocol (MCP):** Blaze exposes its tools to external AI assistants through an MCP server.
- **Payment rails (ACH, RTP, FedNow, SEPA, SPEI, PIX):** Speed, cost and reversibility differ by rail and shape how payments are executed.

### Hard problems worth understanding

- Letting an LLM agent act on real money while keeping every action safe, approved and auditable.
- Catching duplicate or unusual payments without blocking legitimate repeats.
- Reconciling bank, accounting and platform data (Plaid, QuickBooks/Xero, Guesty, Airbnb) that rarely line up cleanly.
- Cash-flow forecasting from noisy transaction history.
- Moving money across many countries and rails with different speeds and reversibility.

### Engineering assumptions (inferred, not confirmed by the company)

- Bank data comes through Plaid and accounting data through QuickBooks/Xero connectors, so much of the engineering is likely matching and reconciling records across these sources.
- Stablecoin (USDC) movement is probably handled through a partner (the card program names Bridge as program manager), with Blaze orchestrating on top.
- The Founding Engineer posting mentions React Native and Expo, suggesting a mobile app alongside the web dashboard and CLI.

## Learning resources

- [Agent Mode (Blaze docs)](https://docs.blaze.money/guides/agent-mode) (docs): Their safety model for an LLM agent that moves money: confirmation gate, server-side scopes, memory.
- [Duplicate Detection (Blaze docs)](https://docs.blaze.money/guides/ai-cfo/duplicate-detection) (docs): How they surface candidates, not verdicts, and leave the call to a human.
- [Bill Payment (Blaze docs)](https://docs.blaze.money/guides/ai-cfo/bill-payment) (docs): The guardrails behind opt-in auto-pay.
- [MCP Server Setup (Blaze docs)](https://docs.blaze.money/guides/mcp-setup) (docs): How the CLI exposes 74 tools to AI assistants.
- [YC Launch: Blaze - AI CFO for Businesses](https://www.ycombinator.com/launches/SFs-blaze-ai-cfo-for-businesses) (article): The founders' framing of the problem and the product.
- [Idempotency (Blaze API docs)](https://docs.blaze.money/idempotency) (docs): How the API prevents duplicate payouts on retries.

## Practical projects

### Beginner: Duplicate payment scanner

- **Build:** Take a CSV of bank transactions, group payments by vendor, and flag pairs within N days whose amounts are within a tolerance; print the amount at stake and the reason for each flag.
- **You would learn:** Fuzzy matching on transactions and explaining a flag rather than deciding it.
- **Why it relates:** Mirrors Blaze's duplicate scan with its window, tolerance and minimum amount settings.

### Intermediate: Confirm-before-pay agent on a sandbox

- **Build:** Build a small tool-use agent over a mock payments API with read tools and one write tool; the write tool requires a quote then an explicit 'yes', and the mock server rejects writes from a read-only key.
- **You would learn:** Tool-use loops, human confirmation gates and enforcing safety on the server rather than in the prompt.
- **Why it relates:** The same pattern as Blaze Agent Mode's confirmation gate and PAYOUTS_WRITE scope.

### Advanced: Cash forecast with recurring-pattern detection

- **Build:** From a year of transactions, detect recurring payments and income (period and amount), project a 30-day daily balance, and flag the tightest week against a floor; suggest which bill to move.
- **You would learn:** Time-series pattern detection and simple forecasting on real-world noisy data.
- **Why it relates:** Blaze's 30-day forecast from balances and scheduled bills.

## Questions worth discussing

- How do you decide which actions may ever be auto-approved, and how did you arrive at the 1% / $500 limit?
- When the duplicate pre-check flags a payment and the owner pays anyway, how is that decision remembered for the vendor's next bill?
- How do you test the agent's behaviour before releasing a new model or prompt, given it can move money?
- How do you reconcile Plaid bank data with QuickBooks or Xero records when they disagree?
- How are skills in the marketplace reviewed and monitored once customers run them on a schedule?

## Not verified

- Investors and amounts raised were not found; the site has an investors page that was not read.
- Whether the Founding Engineer role on the careers page is still open: the YC jobs page lists only the Sales Intern role.
- The GitHub organization blaze-xyz is linked from the YC page; its repositories were not reviewed.

## Sources

- [https://blaze.money/](https://blaze.money/)
- [https://blaze.money/about](https://blaze.money/about)
- [https://blaze.money/careers](https://blaze.money/careers)
- [https://www.ycombinator.com/companies/blaze-2](https://www.ycombinator.com/companies/blaze-2)
- [https://www.ycombinator.com/companies/blaze-2/jobs](https://www.ycombinator.com/companies/blaze-2/jobs)
- [https://www.ycombinator.com/launches/SFs-blaze-ai-cfo-for-businesses](https://www.ycombinator.com/launches/SFs-blaze-ai-cfo-for-businesses)
- [https://docs.blaze.money/guides/agent-mode](https://docs.blaze.money/guides/agent-mode)
- [https://docs.blaze.money/guides/ai-cfo/duplicate-detection](https://docs.blaze.money/guides/ai-cfo/duplicate-detection)
- [https://docs.blaze.money/guides/ai-cfo/bill-payment](https://docs.blaze.money/guides/ai-cfo/bill-payment)
- [https://docs.blaze.money/guides/mcp-setup](https://docs.blaze.money/guides/mcp-setup)
- [https://docs.blaze.money/idempotency](https://docs.blaze.money/idempotency)
- [https://docs.blaze.money/resources/payment-rails](https://docs.blaze.money/resources/payment-rails)
