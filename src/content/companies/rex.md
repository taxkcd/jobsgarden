---
title: "Rex"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "rex"
generator: "job-garden: managed"
---

# Rex

## At a glance

- **Website:** [https://www.rex.inc/](https://www.rex.inc/)
- **Careers:** [https://www.ycombinator.com/companies/rex-inc/jobs](https://www.ycombinator.com/companies/rex-inc/jobs)

## Overview

- **What it does:** Rex is a managed AI service for accounts receivable and order-to-cash in large companies. Its agents work collections, customer AP portals, disputes, cash application and the shared AR inbox inside the customer's own ERP, CRM and email, while Rex finance experts oversee the work and the customer's team keeps the judgment calls.
- **The problem:** Order-to-cash is heavily outsourced because the work needs context and judgment: a PO number that does not match, a lump-sum payment that covers some of 14 open invoices, 30-40 customer portals each with its own login and validation rules. AR automation tools organise the work but people still do it, so headcount grows with revenue.
- **Customers:** Enterprise finance teams; the named customer is Synthesia (AR inbox, PO reconciliation, customer portals and collections on NetSuite and Salesforce). YC page says they are live with pre-IPO tech companies and manage over $500M in receivables from Fortune 100 buyers.
- **Industry:** Fintech / enterprise finance operations (accounts receivable, order-to-cash)
- **Location:** San Francisco and London (founded 2026)
- **Size:** YC lists a team size of 2 (the two founders); the company page calls it a small team in London and San Francisco
- **Funding:** Y Combinator Summer 2026 batch. Won the Vercel AI Accelerator (first of 2,500 applicants, April 2026); selected for Deloitte and NVIDIA's Adopt 100 programme. No priced round found.
- **Hiring:** YC lists two jobs: Founding AI Engineer (Enterprise Finance Operations), full-time in person in London, $150K-$250K and 0.1%-1% equity, around 2-3 years of experience with LLMs, agents and tool use; and Finance Operator in Residence (order-to-cash). The YC hiring note says they are hiring across the board.
- **Products:**
  - Agents for collections, disputes and deductions, cash application, customer portal submissions (Coupa, SAP Ariba, Tungsten, Basware and 130+ portals), AR inbox triage, customer setup and order/PO readiness
  - Agent operating procedures: the customer's SOPs, approval rules and authority limits encoded as editable procedures, backtested against past work before they run
  - Finance context layer: one view of each account built from ERP, CRM, inbox, portal and bank history
  - Mission Control: live view of what each agent is doing, with a decision trace per action and KPIs/SLAs (DSO, response time) agreed up front
  - Compass: order-to-cash process mapping and diagnostics

## Important links

- **Website:** [https://www.rex.inc/](https://www.rex.inc/)
- **YC profile:** [https://www.ycombinator.com/companies/rex-inc](https://www.ycombinator.com/companies/rex-inc)
- **Careers:** [https://www.ycombinator.com/companies/rex-inc/jobs](https://www.ycombinator.com/companies/rex-inc/jobs)
- **Blog:** [https://www.rex.inc/blog](https://www.rex.inc/blog)
- **Product:** [https://www.rex.inc/platform](https://www.rex.inc/platform)
- **Documentation:** [https://www.rex.inc/trust](https://www.rex.inc/trust)
- **LinkedIn:** [https://www.linkedin.com/company/rex-ai-inc/](https://www.linkedin.com/company/rex-ai-inc/)

## People

- [Merlin Kafka](people/merlin-kafka) — Co-founder & CEO: Four years as CPO at Sequence (a16z-backed billing, CPQ and order-to-cash platform for SaaS) taking it from zero to Series A and 100+ customers. Before that led product at Tessian (Sequoia-backed enterprise AI email security, acquired by Proofpoint). Studied industrial engineering at Cambridge and product design in Glasgow. Writes the Rex blog.
- [Lewis Blackwood](people/lewis-blackwood) — Co-founder & CTO: Founding engineer and engineering lead at Sequence (a16z). Earlier an early engineer at GoCardless (YC S11), co-founder of Personably (backed by Global Founders Capital), and also worked at Tiney. Studied economics at Cambridge.

## Engineering and product

### What the company documents

- All inference uses Anthropic's Claude models through AWS Bedrock, server-side inside Rex's infrastructure and scoped to one tenant per request; Rex does not train, fine-tune or host its own models. ([source](https://www.rex.inc/trust))
- Autonomy is earned per action type: new procedures start supervised (emails and credits surfaced for approval), graduate once they meet an accuracy bar, and judgment-heavy work stays gated. ([source](https://www.rex.inc/blog/rex-launch-yc))
- Changes to a procedure are backtested against past work before they run in production, and each approved exception refines the procedure. ([source](https://www.rex.inc/trust))
- Every agent and operator action is logged with a decision trace: action, procedure step, why, data used, approval rule and result. ([source](https://www.rex.inc/trust))
- Each customer runs in an isolated tenant; hosted on AWS with VPC isolation; enterprise SSO and SCIM through WorkOS; AES-256 at rest and TLS 1.2+ in transit; portal credentials kept in Rex or a 1Password vault. ([source](https://www.rex.inc/security))
- Infrastructure is defined as code; SOC 2 Type II completed with Oneleet (pentesting, tooling) and Constellation as auditor. ([source](https://www.rex.inc/blog/rex-achieves-soc-2-type-ii))
- Every agent touchpoint is traced in Braintrust (about 120k traces a month); evals are built from real product examples and gate model swaps; cheaper models run some parts and stronger ones others. ([source](https://www.braintrust.dev/customers/rex))
- Negative feedback on an agent-drafted email starts a Cursor cloud agent that reads traces through the Braintrust MCP and proposes a fix as a PR by morning. ([source](https://www.braintrust.dev/customers/rex))
- At Synthesia, Rex completed 22,000 actions autonomously in its first four months, works SAP Ariba, Coupa and Taulia portals, and proposes an action within a minute of an email arriving. ([source](https://www.rex.inc/customers/synthesia))
- The public site serves Markdown to agents (Accept: text/markdown, llms.txt) and a Streamable HTTP MCP server with rex_search and rex_get_page tools. ([source](https://www.rex.inc/mcp))

### Concepts behind the product

- **Order-to-cash and DSO:** The process Rex runs and the headline metric (days sales outstanding) it reports against.
- **Cash application and remittance matching:** Matching lump-sum or short payments to open invoices is a core agent task.
- **Human-in-the-loop graduated autonomy:** Each action type earns autonomy only after proving accuracy.
- **LLM evals and tracing:** Their stack uses traced runs and evals from real cases to change prompts and models safely.
- **Context graphs / decision traces:** The founders' thesis: captured reasoning behind decisions becomes the agents' memory.
- **Multi-tenant isolation and enterprise auth (SSO, SCIM):** Enterprise finance buyers require it before procurement.

### Hard problems worth understanding

- Earning trust to act on real money: deciding when an agent's proposal is safe to run without review.
- Operating 130+ customer portals reliably, each with its own login, validation and failure modes.
- Capturing tacit, per-customer knowledge that was never written down and turning it into procedures.
- Swapping or mixing models without changing outcomes, measured by evals.
- Supporting several ERPs (SAP, NetSuite, Dynamics, Workday, Oracle Fusion) and entities at once.

### Engineering assumptions (inferred, not confirmed by the company)

- Portal agents likely drive buyer portals through browser automation, since many AP portals (Ariba, Coupa) have no usable supplier API and the case study mentions timeouts and validation rules.
- The finance context layer is probably a per-tenant store joining ERP records, email threads and portal state by customer and invoice, which the agents query as tools.
- Backtesting a procedure probably means replaying historical cases through the agent and comparing proposed actions with what the team actually did.

## Learning resources

- [How Rex automates order-to-cash for finance teams (Braintrust case study)](https://www.braintrust.dev/customers/rex) (article): The most detailed public account of their engineering loop: tracing, evals for model swaps, overnight agent investigations.
- [Trust & control](https://www.rex.inc/trust) (docs): How supervised autonomy, backtesting, decision traces and the model policy work.
- [Context graphs in finance operations](https://www.rex.inc/blog/context-graphs-in-finance-operations) (article): The CEO's thesis behind the finance context layer.
- [The knowledge gap in enterprise AI](https://www.rex.inc/blog/the-knowledge-gap-in-enterprise-ai) (article): Four kinds of enterprise knowledge and how agents can learn the tacit part from operators.
- [How Synthesia transformed order-to-cash into an AI-native operation](https://www.rex.inc/customers/synthesia) (article): A concrete deployment: inbox, portals, NetSuite and Salesforce, with numbers.
- [Context graphs: AI's trillion-dollar opportunity (Foundation Capital)](https://foundationcapital.com/context-graphs-ais-trillion-dollar-opportunity/) (article): The investor essay Rex cites for the systems-of-context idea.

## Practical projects

### Beginner: Remittance-to-invoice matcher

- **Build:** Given a list of open invoices and a payment with a short remittance note, match the payment to invoices with rules (exact amount, subset of invoices, reference in note) and flag short pays with the difference.
- **You would learn:** Cash application basics, partial payments, why matching needs tolerances and an exception list.
- **Why it relates:** Rex's cash application agents match low-signal payments and flag deductions and underpayments.

### Intermediate: AR inbox triage agent with an eval set

- **Build:** Label 50 synthetic AR emails (remittance, dispute, PO, portal issue, promise to pay), build an LLM agent that classifies each and drafts the next action with tool calls to a fake ERP, and score it on the labelled set while swapping two models.
- **You would learn:** Tool-using agents, building evals from real-looking cases, comparing models by measured outcome.
- **Why it relates:** Rex's first product is the AR inbox, and its evals gate model swaps.

### Advanced: Graduated-autonomy policy with backtesting

- **Build:** Wrap the triage agent in a policy layer: each action type starts as 'needs approval', logs a decision trace, and graduates to automatic once its approval rate on replayed historical cases passes a threshold; changing a procedure reruns the backtest first.
- **You would learn:** Human-in-the-loop design, audit logs, offline replay as a safety check before production.
- **Why it relates:** Rex's supervised-to-graduated autonomy, decision traces and procedure backtesting.

## Questions worth discussing

- How do you decide that an action type has earned autonomy for one account, and who can revoke it?
- When a procedure change is backtested on past work, how do you score cases where the team's past decision was itself wrong?
- How do the portal agents cope with portals that time out or change their forms, and how is a failed submission detected?
- What does the eval set look like for the AR inbox, and how often does a model swap change outcomes in practice?
- How is per-customer tacit knowledge captured today: from approved exceptions, operator interviews, or both?

## Not verified

- No funding round beyond Y Combinator found.
- Team size beyond the YC listing of 2 not stated; the site mentions finance experts, applied AI engineers and forward-deployed engineers as roles.
- Finance Operator in Residence job details not read.
- Exact application stack (languages, frameworks, database) not published; the Vercel accelerator and WorkOS pages suggest Vercel hosting for parts of it.

## Sources

- [https://www.rex.inc/](https://www.rex.inc/)
- [https://www.rex.inc/company](https://www.rex.inc/company)
- [https://www.rex.inc/platform](https://www.rex.inc/platform)
- [https://www.rex.inc/trust](https://www.rex.inc/trust)
- [https://www.rex.inc/security](https://www.rex.inc/security)
- [https://www.rex.inc/enterprise](https://www.rex.inc/enterprise)
- [https://www.rex.inc/cash-application](https://www.rex.inc/cash-application)
- [https://www.rex.inc/customers/synthesia](https://www.rex.inc/customers/synthesia)
- [https://www.rex.inc/blog/rex-launch-yc](https://www.rex.inc/blog/rex-launch-yc)
- [https://www.rex.inc/blog/rex-achieves-soc-2-type-ii](https://www.rex.inc/blog/rex-achieves-soc-2-type-ii)
- [https://www.rex.inc/blog/rex-wins-vercel-ai-accelerator](https://www.rex.inc/blog/rex-wins-vercel-ai-accelerator)
- [https://www.rex.inc/blog/ai-shoring-operational-finance](https://www.rex.inc/blog/ai-shoring-operational-finance)
- [https://www.rex.inc/mcp](https://www.rex.inc/mcp)
- [https://www.ycombinator.com/companies/rex-inc](https://www.ycombinator.com/companies/rex-inc)
- [https://www.ycombinator.com/companies/rex-inc/jobs/z3eroAv-founding-ai-engineer-enterprise-finance-operations](https://www.ycombinator.com/companies/rex-inc/jobs/z3eroAv-founding-ai-engineer-enterprise-finance-operations)
- [https://www.ycombinator.com/launches/S1S-rex-turn-enterprise-order-to-cash-into-an-autonomous-operation](https://www.ycombinator.com/launches/S1S-rex-turn-enterprise-order-to-cash-into-an-autonomous-operation)
- [https://www.braintrust.dev/customers/rex](https://www.braintrust.dev/customers/rex)
- [https://workos.com/blog/how-rex-went-from-zero-to-enterprise-ready-in-weeks](https://workos.com/blog/how-rex-went-from-zero-to-enterprise-ready-in-weeks)
