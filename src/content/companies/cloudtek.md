---
title: "Cloudtek"
date: 2026-12-14
tags:
  - company
  - job-outreach
draft: false
company_id: "cloudtek"
generator: "job-garden: managed"
---

# Cloudtek

## At a glance

- **Website:** [https://cloudtek.biz/](https://cloudtek.biz/)
- **Careers:** [https://cloudtek.biz/careers.html](https://cloudtek.biz/careers.html)

## Overview

- **What it does:** Cloudtek is an AI-first software engineering company that builds AI agents and AI features into business workflows, and the software around them: enterprise applications, systems integration, modernization, project rescue and dedicated engineering teams. It is also building Voxistry, its own AI workforce platform.
- **The problem:** AI pilots that work as demos but never reach daily use, and software projects that have stalled or lost their vendor. Cloudtek's answer is one workflow at a time, tested on the client's own past cases, with a person approving the steps that matter.
- **Customers:** Mostly US companies since 2016, plus enterprise clients in Pakistan. Published project work includes a US futures trading platform (four engineers for four years), a US helicopter tour operator's booking system, MākuSafe, PreSonus, Ring a Doctor and ArborNote.
- **Industry:** Software services and AI agents; project experience in healthcare, industrial safety, professional audio, automotive operations, media, trading technology and aviation
- **Location:** Engineering base in Islamabad (I-10/3), Pakistan; US office in Venus, Texas
- **Size:** Not stated on the site.
- **Funding:** Not stated; a services company building its own product.
- **Hiring:** The careers page says there are no open roles right now and invites people to write to the careers team to be considered when one opens. Voxistry's careers page describes areas of work (agent and team design, live operations, enterprise control) but lists no confirmed openings.
- **Products:**
  - Voxistry: an AI workforce platform (Agent Studio, Team Canvas, Workflow Studio, Workroom) where AI agents, business-system actions and human approvals run in one process; voice agents for ViciDial contact-center campaigns offered through pilots
  - AI Agent Sprint: four weeks, one workflow, one working agent measured on 20 to 50 of the client's past cases
  - Project Rescue Audit: a two-week fixed-scope review ending in fix, rebuild or stop
  - Team Augmentation Trial and dedicated teams
  - AgentOps Care: monitoring and monthly re-runs of the test set for live agents

## Important links

- **Website:** [https://cloudtek.biz/](https://cloudtek.biz/)
- **Careers:** [https://cloudtek.biz/careers.html](https://cloudtek.biz/careers.html)
- **Product:** [https://www.voxistry.com/](https://www.voxistry.com/)
- **Blog:** [https://cloudtek.biz/blogs.html](https://cloudtek.biz/blogs.html)
- **Contact:** [https://cloudtek.biz/contact.html](https://cloudtek.biz/contact.html)
- **LinkedIn:** [https://www.linkedin.com/company/cloudtek-pvt-ltd/](https://www.linkedin.com/company/cloudtek-pvt-ltd/)

## People

- [Faaiz Jamali](people/faaiz-jamali) — Founder & CEO: Named as Founder & CEO and reviewer of Cloudtek's AI pilot readiness checklist. Cloudtek's offer pages promise clients a direct line to the founder if something is not working.

## Engineering and product

### What the company documents

- Agents are built for one workflow at a time; the client supplies 20 to 50 real past cases with the right answer, which become the test set; results are reported case by case, and the test set is handed over so it can be re-run after any change. ([source](https://cloudtek.biz/services/ai-ml.html))
- Their own engineering uses AI to draft requirements, designs, code and tests, with four named human approval points (scope, merge, release, hand-off); an AI review is advice, never the approval, and AI never approves its own output. ([source](https://cloudtek.biz/services/ai-ml.html))
- Voxistry has 9,000+ commits in four months and 5,000+ automated tests; its web chat and voice agents are live with customers. ([source](https://cloudtek.biz/services/ai-ml.html))
- Their example workflow: an AI worker reads an inbound order email, the system checks ERP stock through an integration layer, the AI drafts the reply with the shortage flagged, and a person approves with one click saved to an audit trail. ([source](https://cloudtek.biz/))
- Voxistry is organized as Agent Studio (define an AI role, its knowledge, permitted tools and handoff rules), Team Canvas (coordinate agents), Workflow Studio (map AI tasks, system actions, conditions and human decisions) and Workroom; it records execution so an attempted action can be told apart from a completed change. ([source](https://www.voxistry.com/workflows))
- Voxistry adds AI voice agents to selected ViciDial campaigns without replacing the dialer: lead and disposition fields are mapped, supervisors can monitor and take over, and each call's disposition must reach the ViciDial record. ([source](https://www.voxistry.com/integrations/vicidial/))
- Voxistry's AI performance features test agent responses, action boundaries and handoffs against defined criteria and compare configurations before wider rollout. ([source](https://www.voxistry.com/ai-performance/))
- The four-engineer, four-year engagement with a US futures trading platform used Node.js and React with APIs and microservices. ([source](https://cloudtek.biz/case-studies/futures-trading-platform.html))

### Concepts behind the product

- **Evaluation sets from past cases:** Every Cloudtek agent engagement starts and ends with a test set of the client's real examples.
- **Human-in-the-loop approval and audit trails:** Both their services and Voxistry put a named person on the decisions that matter and record each action.
- **Tool permissions and action boundaries for agents:** Agent Studio defines which tools an agent may call and when it must hand off.
- **Workflow orchestration with exceptions:** Workflow Studio maps normal paths, exceptions and recovery; an attempted action is not a completed one.
- **Voice agents in contact centers:** Voxistry's ViciDial integration targets BPO call capacity.

### Hard problems worth understanding

- Getting agents from demo to daily use inside clients' existing systems.
- Verifying that an agent's action actually landed in the destination system (a CRM record, a ViciDial disposition).
- Keeping agent quality stable across prompt and model changes; re-running test sets monthly and after each change.
- Live voice latency and clean transfers to human agents on dialer campaigns.
- Running a services business and an in-house product with the same engineers.

### Engineering assumptions (inferred, not confirmed by the company)

- Voxistry is probably model-agnostic: Cloudtek says it uses whichever model passes the client's test set at a sensible cost and is not tied to one provider.
- Voice agents on ViciDial likely run on a real-time speech pipeline (speech-to-text, model, text-to-speech) bridged into SIP or Asterisk, since ViciDial is Asterisk-based.
- The integration layer for client systems (ERPs, CRMs) is likely built per engagement, with Voxistry connections reused where they exist.

## Learning resources

- [Machine learning and AI development services (Cloudtek)](https://cloudtek.biz/services/ai-ml.html) (article): Their full method: use case, evaluation on past cases, production, AgentOps care, and how their own engineers use AI.
- [An AI pilot readiness checklist for enterprise teams](https://cloudtek.biz/insights/ai-pilot-readiness.html) (article): Reviewed by the CEO; shows what they ask of a workflow before building.
- [Your First AI Agent: A 30-Day Pilot Playbook (Voxistry)](https://www.voxistry.com/resources/ai-workforce-playbook/) (article): Shadow mode, suggestion mode, exception library and pilot scorecard as Voxistry runs them.
- [Voxistry ViciDial integration](https://www.voxistry.com/integrations/vicidial/) (docs): The concrete integration boundaries of their voice agent product.
- [How to choose an enterprise software development partner](https://cloudtek.biz/insights/choose-software-development-partner.html) (article): Their buyer guide on delivery ownership, integration planning and handover, the services half of their business.

## Practical projects

### Beginner: Order email to approved reply

- **Build:** Read a sample order email with an LLM into structured items, check them against a small stock table in code, draft a reply that flags shortages, and require a click to approve before 'sending'; log every step.
- **You would learn:** Structured extraction, deterministic checks around a model, and an approval step with an audit log.
- **Why it relates:** This is the example workflow on Cloudtek's homepage.

### Intermediate: Agent test harness on past cases

- **Build:** Collect 30 labelled examples of one task, run an agent over them, report pass/fail per case, then change the prompt or model and compare runs side by side.
- **You would learn:** Building evaluation sets and regression testing for LLM agents.
- **Why it relates:** Cloudtek's AI Agent Sprint and AgentOps Care are built on exactly this re-runnable test set.

### Advanced: Voice agent with human takeover

- **Build:** Build a phone voice agent (speech-to-text, LLM, text-to-speech) for one call task, with a rule that transfers to a person and writes a call outcome record at the end.
- **You would learn:** Real-time voice pipelines, turn-taking latency, and handoff design.
- **Why it relates:** Voxistry adds voice agents to ViciDial campaigns with supervisor takeover and disposition records.

## Questions worth discussing

- How do you check that an agent's action really completed in the client's system, not just that the call was made?
- What does a Voxistry deployment share between clients, and what is built per engagement?
- How are the 20 to 50 past cases turned into a test set when the 'right answer' is a judgement call?
- How do engineers split time between client work and Voxistry?
- What has been hardest about running voice agents on ViciDial campaigns?

## Not verified

- Company size: third-party directories estimate 51-200 employees; the site gives no number.
- No personal LinkedIn, GitHub or website for Faaiz Jamali was found on Cloudtek's or Voxistry's pages.
- Whether Voxistry is a separate legal entity is not stated; the site calls it Cloudtek's own product.

## Sources

- [https://cloudtek.biz/](https://cloudtek.biz/)
- [https://cloudtek.biz/about.html](https://cloudtek.biz/about.html)
- [https://cloudtek.biz/careers.html](https://cloudtek.biz/careers.html)
- [https://cloudtek.biz/products/voxistry.html](https://cloudtek.biz/products/voxistry.html)
- [https://cloudtek.biz/services/ai-ml.html](https://cloudtek.biz/services/ai-ml.html)
- [https://cloudtek.biz/offers/ai-agent-sprint.html](https://cloudtek.biz/offers/ai-agent-sprint.html)
- [https://cloudtek.biz/offers/project-rescue-audit.html](https://cloudtek.biz/offers/project-rescue-audit.html)
- [https://cloudtek.biz/offers/voxistry-pilot.html](https://cloudtek.biz/offers/voxistry-pilot.html)
- [https://cloudtek.biz/case-studies.html](https://cloudtek.biz/case-studies.html)
- [https://cloudtek.biz/case-studies/futures-trading-platform.html](https://cloudtek.biz/case-studies/futures-trading-platform.html)
- [https://cloudtek.biz/insights/ai-pilot-readiness.html](https://cloudtek.biz/insights/ai-pilot-readiness.html)
- [https://www.voxistry.com/](https://www.voxistry.com/)
- [https://www.voxistry.com/about/](https://www.voxistry.com/about/)
- [https://www.voxistry.com/careers/](https://www.voxistry.com/careers/)
- [https://www.voxistry.com/contact-centers/](https://www.voxistry.com/contact-centers/)
- [https://www.voxistry.com/security/](https://www.voxistry.com/security/)
