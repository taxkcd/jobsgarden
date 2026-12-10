---
title: "Springshare"
date: 2026-12-10
tags:
  - company
  - job-outreach
draft: false
company_id: "springshare"
generator: "job-garden: managed"
---

# Springshare

## At a glance

- **Website:** [https://www.springshare.com/](https://www.springshare.com/)
- **Careers:** [https://www.springshare.com/company/careers](https://www.springshare.com/company/careers)

## Overview

- **What it does:** Springshare makes a suite of SaaS tools for libraries (LibApps), including LibGuides for subject guides, LibAnswers/LibChat for patron questions across chat, SMS, email and social, LibCal for scheduling, and LibConnect for patron marketing. It has built library software since 2007.
- **The problem:** Libraries need to publish guides, answer patron questions on many channels, schedule rooms and events, and reach patrons, usually with small staffs and strict patron-privacy expectations.
- **Customers:** Academic, public, school and special libraries; the site cites 7,500 institutions in 106 countries and 250,000 librarian users.
- **Industry:** Library software / edtech SaaS
- **Location:** Miami, FL (Springshare LLC); fully remote team per the careers page
- **Funding:** Privately owned by founder Slaven Zivkovic (Library Technology Guides); no outside funding found.
- **Hiring:** HN job post (Dec 2026): AI/ML Developer, full-time or contract, remote with at least 6 hours overlap with US Eastern time; Python, Docker/Podman, Linux, AWS; LLMs, RAG, agentic AI. Careers page: Senior Full Stack Software Engineer, remote, limited to applicants in FL, NY, MA, PA, KY, TX, CA or WA.
- **Products:**
  - LibGuides: subject guides and content management for libraries
  - LibAnswers/LibChat: multichannel patron help desk (chat, SMS, email, forms, social) with FAQs and a rule-based chatbot
  - LibCal: scheduling for events, appointments, rooms and equipment lending
  - LibConnect / LibConnect Pro: email marketing and CRM; Pro adds segmentation and automation from ILS data, including Premium Notices (ILS notices by SMS)
  - LibInsight, LibWizard, LibStaffer, LibMaps: analytics, forms and surveys, staff scheduling, wayfinding

## Important links

- **Website:** [https://www.springshare.com/](https://www.springshare.com/)
- **Careers:** [https://www.springshare.com/company/careers](https://www.springshare.com/company/careers)
- **Blog:** [https://blog.springshare.com](https://blog.springshare.com)
- **Product:** [https://www.springshare.com/libanswers/](https://www.springshare.com/libanswers/)
- **LinkedIn:** [https://www.linkedin.com/company/springshare/](https://www.linkedin.com/company/springshare/)

## People

- [Slaven Zivkovic](people/slaven-zivkovic) — Founder & CEO: Founded Springshare in January 2007; the company describes him as an ed-tech entrepreneur. Library Technology Guides lists him as owner, CEO and President of the privately held company.

## Engineering and product

### What the company documents

- Web stack named on the careers page: Linux, nginx, PHP, MySQL, Redis, Elasticsearch and ElastiCache on the back end; JavaScript, Angular and HTML5 on the front end. ([source](https://www.springshare.com/company/careers))
- AI/ML role stack: Python, Docker or Podman, Linux and AWS; work covers adding AI features to their SaaS tools and building internal AI tools, with LLMs, RAG and agentic AI named. ([source](https://news.ycombinator.com/item?id=50737649))
- The LibAnswers chatbot is rule-based, not AI-based, so libraries control the patron experience; all channels feed one inbox; an API exposes FAQ content to third-party discovery layers; PII scrubbing and encryption are offered. ([source](https://www.springshare.com/libanswers/))
- Premium Notices sends ILS notices (holds, due dates) by SMS; a patron's reply becomes a LibAnswers ticket in a designated queue with the original notice attached. ([source](https://blog.springshare.com/2026/11/library-notices-your-patrons-can-respond-to))
- LibAnswers has Patron ILS Lookup during chats and tickets, rule-based ticket routing (Automated Workflows), and SMS keyword auto-replies; Springshare states it will never sell, share or distribute patron information. ([source](https://blog.springshare.com/2026/06/answering-patrons-faster-than-ever-five-libanswers-features-that-beat-ai))

### Concepts behind the product

- **Retrieval-augmented generation (RAG):** Answers grounded in each library's FAQs and guides rather than model memory.
- **Multi-tenant SaaS data isolation:** Thousands of institutions share the platform; one library's content must not leak into another's answers.
- **PII redaction:** Patron questions contain personal data that libraries expect to stay private.
- **Help desk ticket routing and triage:** LibAnswers routes questions to queues; classification can assist.
- **ILS integration:** Notices and patron lookups tie questions to holds and loans in the library system.

### Hard problems worth understanding

- Adding LLM answers while keeping librarian control and the 'rule-based by design' promise patrons and libraries rely on.
- Evaluating answer quality per library when each has different policies, hours and collections.
- Keeping patron data out of third-party model providers while still using hosted LLMs.
- Linking free-text SMS replies to the right hold or loan record across many ILS vendors.

### Engineering assumptions (inferred, not confirmed by the company)

- LLM features would likely need to run without sending patron data for model training, given the company's public privacy stance and existing PII scrubbing.
- A RAG assistant for LibAnswers could plausibly draw on a library's own FAQs and LibGuides, which already feed search through Elasticsearch and an FAQ API.
- Ticket routing and suggested replies are natural AI candidates because rule-based workflows and macros already exist to plug into.

## Learning resources

- [Library Notices That Your Patrons Can Respond To](https://blog.springshare.com/2026/11/library-notices-your-patrons-can-respond-to) (article): How SMS notice replies become LibAnswers tickets with context attached.
- [Answering Patrons Faster Than Ever: Five LibAnswers Features That Beat AI](https://blog.springshare.com/2026/06/answering-patrons-faster-than-ever-five-libanswers-features-that-beat-ai) (article): Their current non-AI automation and their stated position on AI and patron data.
- [LibAnswers product page](https://www.springshare.com/libanswers/) (docs): Channels, rule-based chatbot, integrations and privacy features in one place.
- [Springshare vendor profile (Library Technology Guides)](https://www.librarytechnology.org/vendor/springshare) (article): Ownership, history and acquisitions (QuestionPoint 2019, CareerShift 2024, Pathrise assets 2025).
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.)](https://arxiv.org/abs/2005.11401) (paper): The original RAG paper, the technique named in their AI/ML job post.

## Practical projects

### Beginner: FAQ retrieval with citations

- **Build:** Index a set of library-style FAQs with embeddings and BM25, and answer a question by returning the best matching FAQs with links. Compare keyword versus semantic results on 30 test questions.
- **You would learn:** Hybrid search, evaluation with a small labelled set.
- **Why it relates:** LibAnswers FAQs are the knowledge base a RAG feature would draw on.

### Intermediate: Grounded answer drafter with PII scrubbing

- **Build:** Redact names, card numbers and phone numbers from an incoming question, retrieve relevant FAQs, and have an LLM draft a reply that cites them or says it does not know. A staff member approves before sending.
- **You would learn:** RAG prompting, refusal on missing context, PII redaction.
- **Why it relates:** Suggested replies for LibAnswers tickets under their privacy rules.

### Advanced: Ticket triage agent

- **Build:** Classify incoming tickets (including SMS replies to notices) into queues and attach the likely related record from a mock ILS via tool calls. Measure routing accuracy against rule-based workflows.
- **You would learn:** Tool-using agents, classification evaluation, comparing with rule baselines.
- **Why it relates:** Routing patron replies to the right queue and hold record.

## Questions worth discussing

- How do you plan to keep the librarian in control once LLM answers sit next to the rule-based chatbot?
- Would RAG retrieve from each library's own FAQs and LibGuides only, and how is tenant isolation enforced in retrieval?
- How are SMS replies to notices matched to the original notice today: by thread, phone number or notice ID?
- Where would LLM inference run given the commitment never to share patron information?
- How would you evaluate answer quality across thousands of libraries with different policies?

## Not verified

- Employee count not stated.
- No hiring manager or engineering leader named publicly; the HN post names no contact person.
- Slaven Zivkovic's earlier career (reported co-founder of Docutek) not confirmed from a fetched source; no LinkedIn link from a company page.
- No public API documentation page found.

## Sources

- [https://www.springshare.com/](https://www.springshare.com/)
- [https://www.springshare.com/company](https://www.springshare.com/company)
- [https://www.springshare.com/company/careers](https://www.springshare.com/company/careers)
- [https://www.springshare.com/libanswers/](https://www.springshare.com/libanswers/)
- [https://news.ycombinator.com/item?id=50737649](https://news.ycombinator.com/item?id=50737649)
- [https://blog.springshare.com/2026/11/library-notices-your-patrons-can-respond-to](https://blog.springshare.com/2026/11/library-notices-your-patrons-can-respond-to)
- [https://blog.springshare.com/2026/06/answering-patrons-faster-than-ever-five-libanswers-features-that-beat-ai](https://blog.springshare.com/2026/06/answering-patrons-faster-than-ever-five-libanswers-features-that-beat-ai)
- [https://www.librarytechnology.org/vendor/springshare](https://www.librarytechnology.org/vendor/springshare)
- [https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
