# Narrative

> How you tell the story — from elevator pitch to deep dive.

---

## The Narrative Stack

### 1. Tagline (5 words)

**Visa payments. No card required.**

### 2. Tweet (280 chars)

Visa Pay API lets any digital wallet issue Visa payment tokens — tap-to-pay, e-commerce, A2A — without a physical card. Four endpoints. One webhook. VisaNet acceptance from day one. Built on Pismo. This is what non-card payments look like.

### 3. Elevator Pitch (30 seconds)

"Building a digital wallet and want Visa acceptance? Normally that's a 12-month card program negotiation. Visa Pay API cuts that to weeks. You enroll your users, we provision Visa tokens — device tokens for tap-to-pay, ecommerce tokens for online. When a transaction hits, Visa calls your webhook. You approve or decline. We handle everything else: Pismo infrastructure, PCI compliance, VisaNet connectivity. No physical card. Just API calls."

### 4. One-Pager (2 minutes read)

**The problem:** Getting Visa acceptance for a digital wallet used to mean issuing physical cards. That meant a BIN from Visa, a sponsor bank, a core banking system, PCI compliance infrastructure, and 12–18 months of enterprise onboarding. Most fintechs couldn't do it. Those that could were locked into card-centric architectures that don't match how people actually pay today.

**The shift:** Payments are going non-card. NFC tap-to-pay, e-commerce tokens, A2A schemes — these are where transaction volume is growing, especially in emerging markets. But the infrastructure to support them was built for issuers of plastic, not builders of apps.

**The solution:** Visa Pay API. A developer platform built on Pismo infrastructure that gives digital wallets native Visa payment credentials — without a physical card. Developers enroll users via REST API, receive tokens (DEVICE for NFC, ECOM for online, SCAN coming soon), and handle transaction authorization via a simple webhook. Visa handles the VisaNet connectivity. Pismo handles the core banking and PCI credentialization. Developers handle their users' approval logic.

**The result:** Any wallet can be a Visa wallet. Faster to integrate, developer-friendly, emerging-market ready.

### 5. Full Story (10 minutes)

See VISION.md and THESIS.md for the complete strategic narrative.

---

## Story Arc

### The Setup (Problem)

Digital wallets are eating the world. But most of them can't offer Visa acceptance because Visa's traditional integration path was built for banks issuing plastic cards — not developers building apps. The result: a fragmented payments landscape where digital-first products are second-class citizens on the world's most accepted payment network.

### The Shift (Insight)

Visa realized the future isn't cards — it's credentials. A token provisioned to a phone is more secure, more flexible, and more developer-accessible than a physical card ever was. With the acquisition of Pismo, Visa now has the core banking infrastructure to expose this as an API.

### The Solution (Product)

Visa Pay API. Four workflows: authenticate, enroll, manage, authorize. Clean REST endpoints. A sandbox you can test in today. A webhook model that puts you in control of authorization decisions. Token types for every payment surface: NFC, online, scan-to-pay.

### The Stakes (Why Now)

NFC hardware is ubiquitous. Emerging markets are growing fastest. A2A rails are proving that non-card payments scale. The window to establish the developer-standard for Visa token provisioning is now — before alternatives entrench.

### The Invitation (CTA)

Register on Visa Developer Platform. Request a sandbox Organization. Call `/v1/enroll`. Your first Visa token provisions in under 2 seconds.

---

## Audience-Specific Narratives

### For Developers

Four endpoints. One webhook. Sandbox BIN: `48953700`. Basic auth to start, OpenID for production. Enrollment is async — poll `current_enrollment_status` until `COMPLETED`. Authorization webhook: 3-second window, respond with a 2-char ISO 8583 code. DEVICE tokens need device certs (HCE); ECOM tokens are simpler. Replenish HCE tokens before key expiration to prevent declines. Start here: `POST https://api.bra01-pci.sandbox.visapay.visa.com/pay-by-wallet/v1/enroll`.

### For Business / Investors

Visa Pay API monetizes the gap between wallet operators who want global Visa acceptance and the complexity of traditional card issuance. Revenue model: per-enrollment + per-transaction fees. Moats: Visa network license, Pismo infrastructure, PCI abstraction, VisaNet connectivity. TAM is every digital wallet globally that wants Visa acceptance without issuing plastic.

### For End Users

You don't interact with this directly. But when your wallet app supports tap-to-pay at any Visa terminal worldwide — or your e-commerce checkout has a Visa credential that works anywhere — that's Visa Pay API working underneath.

### For Media

"Visa is opening its payment network to developers for the first time as a clean API — no physical card required. Any fintech can now provision Visa tap-to-pay tokens via a REST call. This is the Stripe-ification of Visa's core network."

---

## Key Messages

### Must Always Say

- No physical card required
- Built on Pismo — enterprise-grade infrastructure with developer-grade API
- Token types for every payment surface: NFC, e-commerce, scan-to-pay

### Never Say

- "We're replacing cards" (we're expanding beyond them, not fighting them)
- "Simple" (it's developer-friendly, but the underlying system is complex — be honest)
- Anything implying you bypass Visa compliance requirements (you still need VDP registration, mTLS in production, etc.)

### Proof Points

- Sandbox BIN ready to use immediately: `48953700`
- Enrollment completes in 1–2 seconds
- Authorization webhook: target 800–1000ms response time
- STIP fallback (N0 code) for system malfunction — you're never left stranded

---

## Analogies That Work

| Concept | Analogy |
|---------|---------|
| Visa Pay API | "It's like Stripe for Visa credentials — instead of processing card payments, you're issuing the payment credential itself" |
| Pismo tenant | "It's like a dedicated instance of core banking software, provisioned for your wallet in minutes" |
| Authorization webhook | "Visa calls you — not the other way around. Like a reverse proxy for payment decisions." |
| Token lifecycle | "Like managing OAuth tokens, but for payment credentials on the Visa network" |

---

## Objections & Responses

| Objection | Response |
|-----------|----------|
| "Why not just issue cards?" | Cards are declining in relevance in the markets growing fastest. Visa Pay tokens work everywhere cards do, plus digital-only contexts like in-app, NFC, and emerging A2A schemes. |
| "Isn't this just Pismo with a wrapper?" | Pismo is the infrastructure. Visa Pay API is the product — the developer experience, the BIN relationships, the VisaNet connectivity, and the PCI abstraction. They're not the same thing. |
| "What about the 3-second auth window?" | Use the `/v1/simulate` endpoint to load-test your webhook before going live. Target 800–1000ms in your implementation. The N0 STIP code is your safety net for malfunction scenarios. |
| "How do we handle compliance?" | Pismo handles PCI DSS credentialization on your behalf. You still need VDP registration and regional payment compliance, but you don't need to build PCI infrastructure. |
