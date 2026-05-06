# Roadmap

> What ships when — for the Visa Pay API docs and platform.

---

## Current State (as of May 6, 2026)

**Docs version:** v0.0.0 (pre-release — content complete, version workflow not yet run)
**Source doc version:** v1.4 (effective March 2026, updated April 2026)
**Infrastructure:** Hub running on :4200, Mintlify site configured, sandbox BIN active

**What exists (38 pages complete):**
- Getting Started: 4 pages (introduction, core-concepts, getting-started, going-to-production)
- API Reference: 17 pages (auth, enrollment variants ×5, tokens, authorization, processing-codes, sandbox, simulate, errors, settlement, disputes, api-objects, api-keys)
- SDK Guides — Headless: 9 pages (overview, initialization, enrollment-tap-to-pay, enrollment-ecommerce, payments-tap-to-pay, payments-ecommerce, device-binding, replenishment, error-handling)
- SDK Guides — UI: 8 pages (overview, initialization, tap-to-pay, ecommerce, cdcvm, customization, error-handling, migrate-from-headless)
- Mintlify site config (`mint.json`) with Visa branding and SDK Guides tab
- Ingest/rewrite/version/build/PDF scripts in TypeScript
- Staging: `visa-pay-api.extracted.md` (4,120 lines from v1.4 PDF)
- `noncarddocs` repo connected to GitHub (`raccoondu/noncarddocs`)
- All pages rewritten to Stripe documentation quality (code-first, action-oriented headers, 30-40% prose reduction)
- Pismo references removed/minimized per user feedback
- Mermaid diagrams used throughout

**What's remaining:**
- `versions.json` still at `0.0.0` — version workflow never run
- `changelog.md` — empty
- PDF export not yet generated
- Site not yet built/deployed

---

## Current Phase

```
[x] Phase 1: Ingest & Rewrite
    └─ PDF v1.4 extracted → staged → rewritten to MDX
    └─ All core API reference pages complete
    └─ Error audit completed (20 issues identified and fixed)

[x] Phase 2: SDK Guides
    └─ Headless SDK: 9 pages (init, enrollment, payments, device-binding, replenishment, errors)
    └─ UI SDK: 8 pages (init, tap-to-pay, ecommerce, CDCVM, customization, migration, errors)
    └─ Conceptual depth added after initial Stripe pass was too terse

[x] Phase 2.5: Quality & Restructure (user feedback)
    └─ Stripe-quality rewrite of all 38 pages
    └─ Merged intro+product-overview, prerequisites+quickstart
    └─ Core Concepts rewritten as VisaNet fundamentals
    └─ Pismo references removed/minimized
    └─ Mermaid diagrams replacing ASCII
    └─ Conceptual depth restored after terse pass

[ ] Phase 3: Version & Publish  ← CURRENT
    └─ Run version workflow (bump to v1.0.0)
    └─ Build Mintlify site
    └─ Generate PDF export: pdf/docs-v1.0.0-{date}.pdf
    └─ Create git tag: docs-v1.0.0

[ ] Phase 4: Production Readiness
    └─ mTLS documentation
    └─ OpenID authentication deep dive
    └─ Event streaming / settlement SFTP guide
    └─ Device binding section (3 new endpoints in v1.4, not yet documented)
    └─ SCAN token type docs (when launched by Visa)
```

---

## Milestones

### Immediate (this sprint)

| Priority | Item | Status |
|----------|------|--------|
| High | Run version workflow → v1.0.0 | Not started |
| High | Build and deploy Mintlify site | Not started |
| High | Generate PDF export | Not started |
| Medium | Document device binding endpoints (added in v1.4) | Not started |
| Medium | Write settlement/SFTP section | Not started |
| Low | Algolia/Pagefind search integration | Not started |

### v1.0.0 Launch — What Ships

- Complete getting-started (4 pages) ✅
- API reference (17 pages) ✅
- SDK guides — headless (9 pages) + UI (8 pages) ✅
- Stripe-quality rewrite applied ✅
- Mintlify site live — pending
- PDF export generated — pending
- Changelog and versions.json updated — pending
- Git tag `docs-v1.0.0` created — pending

### Post-Launch

| Milestone | Focus |
|-----------|-------|
| v1.1.0 | SCAN token type documentation (when Visa launches) |
| v1.2.0 | Device binding endpoints (3 new in v1.4 source) |
| v1.3.0 | Event streaming and error recovery guide |
| v2.0.0 | Multi-region docs (when non-Brazil regions go live) |

---

## Known Gaps in Current Documentation

These items are in the v1.4 source PDF but not yet in the MDX content:

1. **Device Binding section** — 3 new endpoints added in v1.4, not yet documented in MDX
2. **Token Requestor Data updates** — v1.4 added expiration date to Token and Token Requestor Data objects; verify MDX reflects this
3. **Settlement file handling** — separate section in v1.4 source, not yet published
4. **SDK Guides** — explicitly flagged `NEEDS_CONTENT` in `sdk-guides/overview.mdx`
5. **Full Payload Authorization Webhook document** — referenced in authorization.mdx but delivered separately by Visa rep; not in this repo

---

## Dependencies

### Blockers

- SDK guide content requires decision on which languages to support first (TypeScript, Python, Java, Go?)
- Device binding endpoint documentation requires obtaining full API spec from Visa

### External Dependencies

- Visa VDP: client registration and Program ID provisioning (controlled by Visa)
- Pismo: tenant provisioning and BIN configuration (controlled by Pismo/Visa)
- SCAN token type: not yet available; documentation pending Visa launch
- Payload Authorization Webhook document: separate Visa-controlled document

### Internal Dependencies

- `scripts/build-site.ts` — needs to be run to verify Mintlify build works end-to-end
- `scripts/export-pdf.ts` — needs Puppeteer/pdf-lib setup before PDF export works

---

## Success Metrics

### v1.0.0 Launch Goals

| Metric | Target |
|--------|--------|
| Pages published | 10+ (all current MDX files) |
| NEEDS_CONTENT items resolved | SDK guides written |
| Broken internal links | 0 |
| PDF generated | Yes — `pdf/docs-v1.0.0-{date}.pdf` |

### 30-Day Goals

| Metric | Target |
|--------|--------|
| Developer feedback received | First round from Visa client team |
| Version bumps applied | At least 1 patch based on feedback |
| Device binding docs | Published |

### 90-Day Goals

| Metric | Target |
|--------|--------|
| SDK guides | TypeScript + Python complete |
| Settlement guide | Published |
| SCAN token docs | If launched by Visa |

---

## Updates Log

### 2026-05-06
- Roadmap updated to reflect actual progress
- All content phases complete (Phases 1, 2, 2.5)
- Phase 3 (Version & Publish) is current priority
- Kanban tasks created for remaining v1.0.0 work

### 2026-05-05
- Stripe-quality rewrite of all 38 pages
- Error audit: 20 issues found and addressed
- User feedback applied: page merges, Pismo removal, Mermaid diagrams, conceptual depth restored
- SDK guides written: headless (9 pages) + UI (8 pages)
- Conceptual depth added back to SDK and API reference pages

### 2026-05-04
- Session init: full codebase audit complete
- Discovered: docs site at v0.0.0, staging extraction complete, SDK guides missing
- Identified: 5 content gaps vs v1.4 source PDF
