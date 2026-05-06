# Thesis

> Why this wins — the investment/value case.

---

## The Core Thesis

Digital payments are bifurcating: physical cards are declining in relevance while digital credentials (tokens) provisioned to wallets, wearables, and apps are growing fast. Visa's strategic bet (via the Pismo acquisition) is that the future of Visa acceptance is tokenized, non-card, and developer-accessible. Visa Pay API is the execution of that bet — a clean API layer over Pismo infrastructure that lets any developer-grade wallet access Visa payment rails. The moat is not the API itself; it's the combination of Visa's global acceptance network + Pismo's multi-tenant banking infrastructure + the regulatory/compliance abstraction that neither can be replicated quickly by competitors.

---

## Market Opportunity

### Total Addressable Market (TAM)

Global digital payments volume exceeds $10T annually. Digital wallet penetration is growing fastest in emerging markets (Asia-Pacific, Latin America, MEA) where smartphone-first consumers have leapfrogged physical cards entirely. Any wallet that wants global Visa acceptance is a potential customer.

### Serviceable Market (SAM)

Digital wallet operators and fintech developers building payment products who need Visa-network credentials. Concentrated in markets where Pismo infrastructure is deployed: Brazil (primary), expanding to other regions. Thousands of active fintech wallet programs globally.

### Initial Target (SOM)

Wallet developers already registered on Visa Developer Platform (VDP) who need a faster, API-first path to Visa token provisioning — replacing the traditional card issuance program onboarding that takes 6–18 months.

---

## Competitive Landscape

### Direct Competitors

| Competitor | What They Do | How We're Different |
|------------|--------------|---------------------|
| Traditional Visa card issuance programs | Full card program onboarding via sponsor banks | Visa Pay API is 10x faster to integrate, no physical card required, webhook-first architecture |
| Marqeta | Card-issuing API for physical/virtual cards | Marqeta issues cards; Visa Pay API issues non-card Visa tokens natively on VisaNet |
| Galileo / i2c | Processor APIs with Visa card programs | Legacy architecture; not designed for HCE token provisioning or webhook auth model |

### Indirect Competitors

| Alternative | Why People Use It | Why We Win |
|-------------|-------------------|------------|
| Build your own Pismo + Visa integration | Full control | Visa Pay API abstracts the complexity; developers shouldn't need to know ISO 8583 |
| Domestic A2A schemes only (UPI, PIX) | Free, fast, no card needed | No global acceptance; Visa Pay layered on top adds cross-border and merchant acceptance |

---

## Moats & Defensibility

### What makes this hard to copy:

- **Visa network access** — Only Visa (and Visa-certified programs) can provision Visa tokens to VisaNet; this is a licensed, regulated capability
- **Pismo multi-tenancy** — Pismo's core banking infrastructure provisioned per-client is years of engineering; not replicated by a new entrant quickly
- **PCI abstraction** — Handling PCI DSS credentialization on behalf of clients (no PCI compliance required on the developer side) is a massive legal/technical moat
- **VisaNet connectivity** — BIN relationships, settlement infrastructure, authorization routing — these are contract-heavy, multi-year relationships

### What gets stronger with scale:

- More Pismo tenants → lower per-tenant infrastructure cost → more competitive pricing
- More transaction volume → richer fraud signal → better authorization intelligence
- More enrolled wallets → stronger network effect for merchant acceptance

---

## Business Model

### How We Make Money

- Per-enrollment fees (one-time token provisioning)
- Per-transaction fees (authorization processing)
- Platform/program setup fees (Organization + BIN configuration)
- Premium support / enterprise SLA tiers

### Unit Economics

| Metric | Value |
|--------|-------|
| CAC | Low — VDP developer funnel, self-serve sandbox |
| LTV | High — sticky once VisaNet-connected; switching cost is enormous |
| Payback | Fast — transaction fee model; revenue starts at first live transaction |

### Path to Profitability

Transaction volume is the driver. Once a wallet is live, each enrolled user generates ongoing authorization fee revenue. The key metric is enrolled users × transaction frequency × average transaction value.

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Pismo infrastructure outage | Low | High | Multi-tenant isolation; Pismo SLA contractual; event streaming for recovery |
| 3-second auth timeout causing declines | Medium | High | Sandbox simulation testing; STIP fallback (N0 code); Visa Advice services |
| Regulatory changes per market | Medium | Medium | Data localization handled at Pismo tenant provisioning level |
| Developer onboarding friction | Medium | Medium | Self-serve sandbox (Basic Auth), full developer docs, simulate endpoint |
| Competitor API surface | Low | Medium | Visa network access is not replicable; moat is regulatory + infrastructure |

---

## Why This Team

Visa brings network access, regulatory licensing, and settlement infrastructure. Pismo brings the core banking multi-tenancy and API-first architecture. The combination is unique: no other company has both Visa's VisaNet relationships and Pismo's developer-accessible infrastructure at global scale.

---

## The Ask

**What success looks like in:**
- 6 months: Production-ready developer documentation, sandbox fully testable end-to-end, first live wallet integrations processing real transactions
- 12 months: Multiple wallet clients live in Brazil; SCAN token type launched; SDK guides for major platforms published
- 24 months: Multi-region expansion; self-serve enrollment for VDP-registered developers; 10M+ enrolled tokens across all clients
