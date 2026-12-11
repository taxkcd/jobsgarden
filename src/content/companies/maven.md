---
title: "Maven"
date: 2026-12-11
tags:
  - company
  - job-outreach
draft: false
company_id: "maven"
generator: "job-garden: managed"
---

# Maven

## At a glance

- **Website:** [https://trymaven.com/](https://trymaven.com/)

## Overview

- **What it does:** Maven is a payments API for AI voice agents and chatbots. A voice agent hands the caller to Maven mid-call; Maven's own voice agent collects the card by speech or keypad, charges it on the merchant's gateway and transfers the caller back. In chat, an embedded iframe card form does the same inside the conversation.
- **The problem:** Voice and chat agents can book, qualify and sell, but taking a card means PCI scope, spoken-digit transcription errors, failed payments mid-call and a different processor per client. Checkout links break the conversation. Maven takes the card data out of the agent's stack entirely.
- **Customers:** Companies building or deploying voice and chat agents where customers pay in conversation: home services, healthcare and dental billing, insurance, collections, restaurants, travel, salons, commerce.
- **Industry:** Fintech / payments infrastructure for AI agents
- **Location:** San Francisco (YC profile)
- **Size:** 2 (YC profile)
- **Funding:** Y Combinator Winter 2026; the website also shows Pear VC among its backers. No round size found.
- **Hiring:** YC jobs page shows 0 roles; no careers page found.
- **Products:**
  - Voice payments: POST /v1/sessions returns a phone number and SIP URI to transfer the caller to; charge or tokenize mode, optional transfer back via a callback number
  - Chat payment widget: a hosted card form mounted inline in a chatbot or web app (Maven.createPayment(...).mount)
  - Integrations: Vapi (one click), Retell (webhook plus JSON schemas), Twilio, and any SIP-capable or Twilio-based platform
  - 25 payment gateways listed (Stripe, Adyen, Authorize.net, Braintree, Fiserv, J.P. Morgan and others) plus card forwarding to the merchant's own PCI-compliant endpoint
  - HMAC-signed webhooks, test mode with sandbox gateways, voice and greeting customization

## Important links

- **Website:** [https://trymaven.com/](https://trymaven.com/)
- **Documentation:** [https://docs.trymaven.com/introduction](https://docs.trymaven.com/introduction)
- **YC profile:** [https://www.ycombinator.com/companies/maven](https://www.ycombinator.com/companies/maven)
- **GitHub:** [https://github.com/MavenPayments](https://github.com/MavenPayments)
- **Demo:** [https://www.youtube.com/watch?v=GZ_e33v4B0c](https://www.youtube.com/watch?v=GZ_e33v4B0c)

## People

- [Brandon Boehme](people/brandon-boehme) — Co-founder: EECS at UC Berkeley; previously at Meta and Amazon (YC profile).
- [Wasi Ahmed](people/wasi-ahmed) — Co-founder: Computer science at UC Berkeley; previously at Amazon (YC profile). Wrote the Launch YC post.

## Engineering and product

### What the company documents

- Voice flow: the merchant's server creates a session (amount, caller, gateway, mode); Maven returns a phone number and SIP URI; the caller is transferred, reads or keys the card, Maven charges it and fires a webhook, then optionally transfers the caller back. ([source](https://docs.trymaven.com/integrations/custom-platform))
- Sessions are matched by caller ID, so the transfer must preserve the original caller's number; platforms that substitute their trunk number make the session silently fail to connect. ([source](https://docs.trymaven.com/integrations/custom-platform))
- Card details are tokenized through VGS (Very Good Security) and then processed on the merchant's gateway; in chat the data goes browser to Maven iframe to VGS to gateway. ([source](https://docs.trymaven.com/introduction))
- Card collection runs a field-by-field state machine with Luhn, brand and expiry validation and retry logic; a GPT-4o-mini agent handles the conversation and falls back to static template messages on timeout or error, and can be switched off for fully deterministic prompts. ([source](https://docs.trymaven.com/voice-settings))
- TTS is pluggable: a default ElevenLabs voice, or the customer's own ElevenLabs, Deepgram or Cartesia key and voice. ([source](https://docs.trymaven.com/voice-settings))
- Webhooks are signed with a Maven-Signature header, HMAC-SHA256 over '{timestamp}.{raw body}' with a per-app rotatable secret, protecting against forgery and replay. ([source](https://docs.trymaven.com/integrations/webhooks))
- Test-mode keys send charges to gateway sandboxes; saying the word 'mango' on a test call completes the session with a synthetic transaction and still runs the webhook and transfer-back. ([source](https://docs.trymaven.com/testing))
- Card forwarding ('webhook' gateway) POSTs the full card data, signed and exactly once, to the merchant's own PCI-compliant endpoint, whose synchronous answer decides the session's outcome. ([source](https://docs.trymaven.com/integrations/card-forwarding))
- Telephony carriers named on the site are Twilio, Telnyx and Jambonz. ([source](https://trymaven.com/))

### Concepts behind the product

- **PCI DSS scope reduction:** The whole product promise is that card data never touches the customer's servers, logs or prompts.
- **Tokenization and vault proxies:** VGS sits between the caller and the gateway so systems handle aliases, not card numbers.
- **DTMF and SIP call transfer:** Keypad entry and transferring a live call to Maven and back are the core telephony moves.
- **Webhook signing and idempotency:** Signed, replay-protected events and exactly-once forwarding keep payments from being forged or duplicated.
- **Constrained speech recognition for digit strings:** Getting a spoken card number, expiry and CVV right needs validation (Luhn, brand) and re-prompting, not free-form transcription.
- **LLM with deterministic fallback:** The conversational agent is wrapped in a state machine and falls back to templates when the model times out.

### Hard problems worth understanding

- Recognising spoken card numbers accurately across accents, line noise and grouping styles.
- Keeping card digits out of transcripts, logs and LLM context while still holding a natural conversation.
- Reliable call transfer and transfer-back across many voice platforms and carriers.
- Supporting 25 gateways with different auth, capture and error semantics behind one API.
- Handling declines and partial input mid-call without dropping the caller.

### Engineering assumptions (inferred, not confirmed by the company)

- Likely runs its own real-time audio pipeline (speech-to-text plus DTMF detection) tuned for digit strings, since the site says generic speech-to-text fails on 16 spoken digits.
- Likely keeps raw card data out of its own application servers too, using VGS as the vault so that most of its stack sits outside cardholder-data scope.
- Likely needs per-gateway adapters behind one charge/tokenize interface, with idempotency on session id to avoid double charges on retries.
- Likely the hardest support issues are telephony ones (caller ID rewriting, SIP transfer quirks per platform) rather than payment ones.

## Learning resources

- [Maven documentation (voice, chat, gateways, API reference)](https://docs.trymaven.com/introduction) (docs): The full integration model: sessions, transfers, widget, webhooks and gateways.
- [Launch YC: Maven - Payments for Voice AI Agents](https://www.ycombinator.com/launches/PQP-maven-payments-for-voice-ai-agents) (article): The founders' framing of the problem, target industries and vision.
- [Maven launch demo video](https://www.youtube.com/watch?v=GZ_e33v4B0c) (video): Shows the mid-call hand-off and card capture as a caller hears it.
- [Twilio \<Pay> TwiML verb](https://www.twilio.com/docs/voice/twiml/pay) (docs): The established keypad-based way to take PCI-compliant payments on a call; a useful baseline to compare Maven against.
- [RFC 4733: RTP Payload for DTMF Digits](https://www.rfc-editor.org/rfc/rfc4733) (paper): How keypad digits travel in a VoIP call, which underlies keypad card entry.
- [Stripe: verify webhook signatures](https://docs.stripe.com/webhooks#verify-events) (docs): The same timestamp-plus-HMAC signing scheme Maven uses for its webhooks.

## Practical projects

### Beginner: Signed webhook receiver

- **Build:** Write a small HTTP endpoint that verifies a 't=...,v1=...' HMAC-SHA256 header over the raw body, rejects stale timestamps and processes each session id only once.
- **You would learn:** HMAC signing, replay protection and idempotent event handling.
- **Why it relates:** Mirrors the Maven-Signature scheme and the exactly-once card forwarding contract.

### Intermediate: Spoken card number parser

- **Build:** Take transcripts of people reading card numbers ('four two four two, forty two...') and turn them into digit strings, validate with Luhn and brand rules, and decide when to re-prompt for one group.
- **You would learn:** Text normalisation, validation and designing a field-by-field collection state machine.
- **Why it relates:** The capture problem Maven says generic speech-to-text gets wrong.

### Advanced: Voice agent payment hand-off

- **Build:** Build a Twilio voice agent that collects an amount, transfers the call to a separate payment leg that takes keypad digits (test cards only) and returns the caller with the result via a webhook, keeping digits out of the agent's logs and LLM context.
- **You would learn:** SIP/phone transfers, DTMF capture, isolating sensitive data from an LLM pipeline.
- **Why it relates:** The same architecture as Maven's voice session, transfer and callback flow.

## Questions worth discussing

- How does the capture pipeline combine speech recognition and keypad input for card numbers, and how do you measure its accuracy per field?
- How do you keep card digits out of the GPT-4o-mini conversation context while it still acknowledges each field?
- Caller ID preservation is the documented failure mode for transfers: what other telephony issues show up most across Vapi, Retell and custom platforms?
- How is the gateway layer built so that adding the next of the 25 gateways is cheap, and how are retries kept idempotent?
- Chat payments came after voice: what changed in the product or customers that led there, and what is next beyond cards?

## Not verified

- The site lists 25 gateways; the docs show setup guides for about ten, so some may be reached through card forwarding or are not yet documented.
- Pear VC appears in the website's 'backed by' strip; no announcement or round details were found.
- Pricing (pay per session, free tier) appears only on third-party listings, not on Maven's own site.
- The GitHub organisation has no public repositories.
- No engineering blog, tech stack or hiring plans are published; Brandon Boehme's own profiles were not found.

## Sources

- [https://trymaven.com/](https://trymaven.com/)
- [https://docs.trymaven.com/introduction](https://docs.trymaven.com/introduction)
- [https://docs.trymaven.com/integrations/custom-platform](https://docs.trymaven.com/integrations/custom-platform)
- [https://docs.trymaven.com/integrations/webhooks](https://docs.trymaven.com/integrations/webhooks)
- [https://docs.trymaven.com/integrations/card-forwarding](https://docs.trymaven.com/integrations/card-forwarding)
- [https://docs.trymaven.com/voice-settings](https://docs.trymaven.com/voice-settings)
- [https://docs.trymaven.com/testing](https://docs.trymaven.com/testing)
- [https://www.ycombinator.com/companies/maven](https://www.ycombinator.com/companies/maven)
- [https://www.ycombinator.com/launches/PQP-maven-payments-for-voice-ai-agents](https://www.ycombinator.com/launches/PQP-maven-payments-for-voice-ai-agents)
- [https://github.com/MavenPayments](https://github.com/MavenPayments)
