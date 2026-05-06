# Vision

---

## The One-Liner

**Visa payment rails for any digital wallet — no plastic required.**

---

## The Problem

**What's broken today:**

Digital wallets wanting to offer Visa-network payments must navigate a labyrinthine process: get a BIN from Visa, set up a core banking system, handle PCI DSS compliance, implement ISO 8583 authorization logic, and manage the full token lifecycle. Each of these is a multi-month enterprise engagement. The result: only the largest fintechs can afford to be "real" Visa payment products. Everyone else issues cards as an afterthought or relies on third-party card programs they don't control.

The physical card is also increasingly irrelevant. Tap-to-pay, e-commerce tokens, and A2A payment schemes are where usage is going — but the infrastructure to enable these use cases was built for physical card issuers, not digital-first wallets.

**Who feels this pain:**

- Digital wallet developers (fintech companies, neobanks, super-apps) who want to offer Visa payment capabilities to their users
- Emerging market operators building A2A payment products who need global acceptance
- Any developer who has tried to read a Visa or Pismo integration guide and given up

---

## The Solution

**What we're building:**

Visa Pay API — a developer platform that gives digital wallets everything they need to issue Visa-format payment tokens, process transactions in real time, and manage token lifecycles. Built on Pismo infrastructure. No physical card required.

Four core capabilities:
1. **Card enrollment** — enroll any digital wallet or A2A account, generate Visa-format tokens (DEVICE for tap-to-pay, ECOM for online, SCAN coming)
2. **Real-time authorization** — Visa Pay calls your webhook with transaction details; you respond approve/decline within 3 seconds
3. **Token lifecycle management** — block, unblock, cancel, replenish — full control over every token per user
4. **PCI abstraction** — Pismo handles PCI DSS credentialization; you don't need to be PCI compliant on your side

**Why this works:**

Pismo is the infrastructure backbone. Each client gets a dedicated Pismo tenant that manages the VisaNet connectivity, token requestor services, and event streaming. The developer-facing API abstracts all of this into four clean endpoints. The authorization model flips the typical polling pattern: Visa calls you, you respond — eliminating the latency and complexity of real-time polling architectures.

---

## The Shift

**Before (status quo):**

Wallet developer wants Visa acceptance → talks to Visa for 6 months → negotiates BIN → finds a sponsor bank → implements ISO 8583 parsing → builds PCI-compliant infrastructure → manages token lifecycle manually → goes live after 12–18 months if lucky.

**After (our world):**

Wallet developer registers on VDP → gets Pismo tenant + Program ID → calls `/v1/enroll` → tokens provisioned → webhook registered → live on VisaNet. Developer docs, sandbox environment, simulation endpoint. Fast path to production.

---

## Why Now

**What changed that makes this possible/urgent:**

1. **Pismo's scale** — Pismo reached global deployment scale (acquired by Visa in 2023), enabling multi-tenant core banking infrastructure that makes this economically viable
2. **NFC ubiquity** — Tap-to-pay hardware is now standard on virtually all consumer phones; the demand for digital-first Visa credentials is at an all-time high
3. **Emerging markets acceleration** — Brazil (PIX), India (UPI), UK (FPS) have proven that non-card A2A rails work at scale; wallets in these markets need Visa global acceptance layered on top
4. **Token standards maturity** — EMVCo tokenization specs are stable; HCE is production-proven; the technical foundation is ready for an API-first abstraction layer

---

## The End State

**Where this is going (3-5 years out):**

Any developer can add Visa global acceptance to their app in days, not months. The Visa Pay API becomes the "Stripe for Visa credentials" — the default integration path for digital wallets globally. Token lifecycle management becomes fully automated. The SCAN token type completes the coverage: tap, type, scan — every payment interaction handled. Emerging market wallets operate globally. Physical cards become optional, then rare.

---

## Quick Reference

| Question | Answer |
|----------|--------|
| What do you do? | Enable digital wallets to process Visa payments via API, without physical cards |
| For whom? | Fintech wallet developers, neobanks, super-apps — anyone building digital payment products |
| Why does it matter? | Eliminates 12–18 months of Visa integration complexity; brings any wallet to VisaNet in weeks |
| Why will you win? | Pismo infrastructure + Visa network = the only fully integrated, API-first path to Visa credentials at scale |
