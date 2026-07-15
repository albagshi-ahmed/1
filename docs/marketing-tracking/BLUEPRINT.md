# Salla Marketing Tracking System — A-to-Z Blueprint

**Store:** مسباح السعد (Mesbah Al-Saad) · `mesbahalsaad.com` · Salla Store ID `107444663`
**Channels tracked end-to-end:** Snapchat · Meta (Facebook/Instagram) · TikTok · Google Ads
**Owner:** rvnu (Revenue Agency)
**Status:** Proposed architecture & phased roadmap · v1.0

---

## 1. Objective & guiding principles

Build a tracking system where **every marketing-relevant event, from first ad impression to fulfilled
order, is captured, attributed, deduplicated, and reported** across all four ad channels — with no
signal loss and no single point of failure.

Design principles:

1. **Hybrid by default — client *and* server-side.** Browser pixels capture rich behavioural signal;
   server-side Conversions APIs recover the 20–40% of conversions lost to iOS 14.5+, ad-blockers, and
   cookie-consent rejection. Every conversion is sent through **both** paths and **deduplicated** by a
   shared `event_id`.
2. **Salla-native first, n8n to fill gaps.** Where Salla offers a maintained native integration
   (Meta CAPI, TikTok Events API, GA4), use it — less to maintain. Where native coverage is missing or
   incomplete (Snap CAPI, click-ID reconciliation, cross-channel dedup), n8n handles it.
3. **One event taxonomy, four destinations.** A single canonical event schema is defined once, then
   mapped to each platform's event names/parameters. This keeps channels comparable and prevents drift.
4. **Consent-aware.** Tracking respects a documented consent model (Saudi PDPL + Google Consent Mode v2).
5. **Observable.** Every pipeline emits health signals; failures alert the team in Slack, not silently.
6. **Single source of truth.** All channels + Salla revenue land in one reporting layer (Looker Studio
   via Supermetrics) so paid performance is always reconciled against real Salla orders.

> **Assumptions in this draft** (correct any and the plan adapts):
> Architecture = **Hybrid (client + server-side)**; starting posture = **audit-first** (discover and fix
> whatever exists rather than assume a clean slate); reporting home = **Looker Studio via Supermetrics**.

---

## 2. Architecture at a glance

```
                         ┌──────────────────────────────────────────────┐
                         │                 AD CHANNELS                    │
                         │   Snapchat   Meta   TikTok   Google Ads        │
                         └───────▲───────▲───────▲───────▲────────────────┘
             client pixels        │       │       │       │   server-side CAPIs
        (browser, dedup event_id) │       │       │       │  (event_id dedup, hashed PII)
                         ┌─────────┴───────┴───────┴───────┴───────┐
   ┌─────────────┐       │            CLIENT LAYER                 │
   │  Shopper's  │──────▶│  Salla storefront theme (Twilight)      │
   │   browser   │       │  + GTM container + 4 pixels             │
   └─────────────┘       │  + click-ID capture (fbc/fbclid, ttclid,│
                         │    ScCid, gclid) → cookie + Salla order │
                         └───────────────────┬─────────────────────┘
                                              │  Salla Webhooks (order.created,
                                              │  order.status.updated, cart.abandoned…)
                                              ▼
                         ┌──────────────────────────────────────────┐
                         │            SERVER LAYER (n8n)              │
                         │  Webhook intake → normalize to canonical   │
                         │  event → hash PII → attach click IDs →     │
                         │  fan out to Meta CAPI / TikTok EAPI /      │
                         │  Snap CAPI / GA4 MP + Google Ads EC        │
                         │  → dedup log → Slack alerts on failure     │
                         └───────────────────┬────────────────────────┘
                                              │  daily pulls
                                              ▼
                         ┌──────────────────────────────────────────┐
                         │        REPORTING LAYER (Supermetrics)      │
                         │  4 ad channels + Salla orders → Looker     │
                         │  Studio dashboard (spend, ROAS, CAC, CVR,  │
                         │  match quality, funnel, attribution)       │
                         └────────────────────────────────────────────┘
```

**Component responsibilities**

| Layer | Tool | Responsibility |
|---|---|---|
| Client | Salla theme + GTM | Fire browser pixel events, capture click IDs, generate `event_id` |
| Server | n8n | Receive Salla webhooks, normalize, hash, dedup, dispatch to all 4 CAPIs, alert |
| Ingest | Salla Webhooks API | Push order/cart/customer lifecycle events to n8n |
| Reporting | Supermetrics → Looker Studio / Sheets | Pull spend + conversions per channel, reconcile vs Salla revenue |
| Ops | Slack + Google Drive | Failure alerts, weekly reports, documentation |

---

## 3. Canonical event taxonomy

Define once, map to every channel. These are the full-funnel events that must fire A-to-Z:

| # | Canonical event | Fires when | Client | Server | Key parameters |
|---|---|---|---|---|---|
| 1 | `page_view` | Any page load | ✅ | — | url, referrer |
| 2 | `view_content` | Product page viewed | ✅ | — | content_id, value, currency |
| 3 | `search` | Store search used | ✅ | — | search_string |
| 4 | `add_to_cart` | Item added to cart | ✅ | — | content_id, qty, value |
| 5 | `add_to_wishlist` | Item wishlisted | ✅ | — | content_id, value |
| 6 | `initiate_checkout` | Checkout started | ✅ | — | value, num_items, content_ids |
| 7 | `add_payment_info` | Payment step reached | ✅ | — | value |
| 8 | `purchase` | Order created / paid | ✅ | ✅ | order_id, value, currency, content_ids, PII |
| 9 | `lead` / `complete_registration` | Account created / OTP | ✅ | optional | external_id |
| 10 | `refund` (negative) | Order refunded/returned | — | ✅ | order_id, value |

**Deduplication rule.** For every event fired on both paths (primarily `purchase`), the client and server
send the **same `event_id`** (use the Salla `order_id` for purchases; a UUID stored in the dataLayer for
earlier funnel events). Each platform dedupes on `event_id` + event name within its window (Meta ~48h,
TikTok/Snap similar). This is what prevents double-counting when both pixel and CAPI report the same sale.

**Identity & match quality.** Server events include as many hashed identifiers as available — email,
phone, external_id (Salla customer id) — plus the raw click IDs and browser cookies captured client-side.
Match quality is a first-class KPI (see §9): higher match rate = better attribution and lower CPA.

---

## 4. Per-channel integration blueprint

Each channel gets the same three-part treatment: **client pixel**, **server-side CAPI**, and the
**identifiers** that tie them together.

### 4.1 Meta (Facebook / Instagram)
- **Client:** Meta Pixel via Salla's native Meta integration (Marketing → Facebook) or GTM. Fires the
  standard events (§3) with `eventID` set for dedup.
- **Server:** **Conversions API.** Prefer Salla's native Meta CAPI if enabled (auto-handles `fbp`/`fbc`);
  otherwise n8n posts to the Graph API `/events` endpoint with `action_source=website`,
  `event_source_url`, hashed `em`/`ph`/`external_id`, and the same `event_id`.
- **Identifiers:** `fbp` + `fbc` cookies (client), `fbclid` from ad clicks (persist to cookie → order),
  hashed email/phone.
- **Setup artifacts:** Pixel ID, CAPI access token (System User token), test event code for QA.

### 4.2 TikTok
- **Client:** TikTok Pixel via Salla native (Marketing → TikTok) or GTM, with `event_id` for dedup.
- **Server:** **Events API 2.0** — n8n posts to `/event/track/` with pixel code, hashed email/phone,
  `ttclid`, `ttp` cookie, and matching `event_id`.
- **Identifiers:** `ttclid` (captured from click, persisted), `ttp` cookie, hashed email/phone.
- **Setup artifacts:** Pixel code, Events API access token, TikTok Events Manager test events.

### 4.3 Snapchat
- **Client:** Snap Pixel via Salla native (Marketing → Snapchat) or GTM, with `client_dedup_id`.
- **Server:** **Conversions API** — n8n posts to Snap Marketing API `/conversion` with pixel ID, hashed
  email/phone, `uuid_c1` cookie, `sc_click_id` (ScCid), and `client_dedup_id` = `event_id`.
  *(Snap often lacks full native server-side in Salla — this is the primary channel where n8n does the
  heavy lifting.)*
- **Identifiers:** `ScCid` / `sc_click_id` (from click), `uuid_c1` cookie, hashed email/phone.
- **Setup artifacts:** Snap Pixel ID, CAPI token, Snap Events Manager test tool.

### 4.4 Google Ads
- **Client:** GA4 + Google Ads tags via GTM (or Salla native Google integration). GA4 ecommerce events
  feed both GA4 reporting and Google Ads conversion import.
- **Server:** **GA4 Measurement Protocol** (api_secret + measurement_id) for server events, plus
  **Enhanced Conversions for Web/Leads** — hashed email/phone sent with `gclid` to improve match.
- **Identifiers:** `gclid` / `wbraid` / `gbraid` (from click, persisted), GA4 `client_id`/`session_id`,
  hashed email/phone.
- **Setup artifacts:** GA4 property + measurement ID + MP api_secret, Google Ads conversion actions,
  Merchant Center feed (for Shopping/PMax), GTM container.

### Click-ID reconciliation (the piece most setups get wrong)
Salla order webhooks contain customer PII and cart contents but **not** the browser's click IDs/cookies.
To attribute server conversions correctly:

1. **Capture at click:** GTM reads `fbclid`, `ttclid`, `ScCid`, `gclid` from the landing URL and stores
   them (first-party cookie + `localStorage`), refreshed on each visit.
2. **Bind to the order:** at checkout, write the captured IDs into a hidden field / Salla order custom
   field / order note, OR post them to an n8n capture endpoint keyed by cart/session/customer.
3. **Reconcile server-side:** n8n joins the Salla `order.created` webhook with the captured click IDs
   (by session/customer/cart id) before dispatching to each CAPI.

---

## 5. Server-side pipeline (n8n)

One master workflow, or one per channel fed by a shared intake. Recommended shape:

1. **Intake — Salla Webhook trigger.** Subscribe to `order.created`, `order.updated`,
   `order.status.updated`, `cart.abandoned` (and `customer.created` for `lead`). Verify Salla's webhook
   signature.
2. **Normalize.** Map the Salla payload → canonical event (§3): `order_id`→`event_id`, line items →
   `content_ids`, totals → `value`/`currency` (SAR), customer → identifiers.
3. **Enrich.** Join captured click IDs/cookies; SHA-256 hash email/phone (normalized, lowercased, E.164).
4. **Fan out.** Four parallel branches: Meta CAPI · TikTok EAPI · Snap CAPI · GA4 MP + Google Ads EC.
   Each formats the canonical event into that platform's schema and posts with the shared `event_id`.
5. **Log & dedup guard.** Write every dispatch to a dedup log (Google Sheet / data table) keyed by
   `event_id`+channel so retries never double-send.
6. **Alert.** On any non-2xx or match-quality drop, post to a Slack ops channel with the payload id.

Status-change handling: fire `purchase` when the order reaches its **paid/confirmed** status (configurable
against the store's Salla status IDs), and a negative `refund` event on `restored`/refunded transitions.

---

## 6. UTM & campaign naming taxonomy

Consistent tagging is what makes cross-channel reporting trustworthy. Enforce on **every** ad URL:

```
utm_source   = snapchat | meta | tiktok | google
utm_medium   = paid_social | paid_search | display | shopping
utm_campaign = {objective}_{product-or-theme}_{yyyymm}      e.g. sales_masabih_202607
utm_content  = {creative-id-or-variant}                     e.g. video-a | carousel-b
utm_term     = {audience-or-keyword}                        e.g. lookalike-2pct | "مسباح فاخر"
```

Campaign naming convention (in-platform): `[CHANNEL] Objective | Product | Audience | YYYY-MM`.
This lets Supermetrics group and compare like-for-like across all four channels.

---

## 7. Consent & privacy (Saudi PDPL + Consent Mode v2)

- Storefront consent banner categorizes cookies (necessary / analytics / marketing).
- **Google Consent Mode v2** wired so tags respect `ad_storage` / `analytics_storage` and use conversion
  modeling when denied.
- Server-side events only send hashed PII (SHA-256), never raw. Document lawful basis and retention.
- Honour data-subject deletion requests across the dedup log and any warehoused data.

---

## 8. Reporting & attribution layer

- **Supermetrics** pulls daily: Meta (`FA`), Google Ads (`AW`), TikTok (`TIK`), Snapchat, and Salla
  order/revenue data into **Looker Studio** (primary) with a **Google Sheets** backup extract.
- **Core dashboard views:**
  - *Executive:* spend, revenue (Salla-verified), blended ROAS, CAC, orders, AOV — with period compare.
  - *Per-channel:* spend, CPM, CPC, CTR, CVR, CPA, ROAS, conversions (pixel vs CAPI vs Salla-actual).
  - *Funnel:* impressions → clicks → ATC → checkout → purchase, per channel.
  - *Attribution:* last-click by channel, plus a blended/assisted view; reconcile platform-reported
    conversions against actual Salla orders (the "truth column").
  - *Data health:* event match quality, CAPI delivery rate, dedup rate, dropped-event alerts.
- **Attribution stance:** platforms over-report (each claims the same sale). Salla order count is the
  denominator of truth; channel numbers are directional for optimization. Start with last-click + a
  documented view of assisted conversions; revisit data-driven attribution once volume supports it.

---

## 9. KPIs & success criteria

**System-health KPIs** (does tracking work A-to-Z?)
- Event match quality per channel (target: Meta EMQ ≥ 6.0/10; strong hashed-match rates elsewhere).
- CAPI delivery success rate ≥ 99%.
- Dedup rate healthy (pixel+CAPI recognized as same event, not double-counted).
- Salla-vs-platform purchase reconciliation variance within an agreed tolerance.

**Business KPIs** (is spend working?)
- Blended ROAS, per-channel ROAS, CAC, AOV, new-vs-returning customer revenue, CVR by channel.

---

## 10. Phased roadmap

| Phase | Goal | Key deliverables | Depends on |
|---|---|---|---|
| **0 — Audit & access** | Know the starting point | Inventory existing pixels/tags; confirm ad-account access in Supermetrics; gather all pixel IDs + CAPI tokens; document Salla status IDs | Access to each ad platform + Salla dashboard |
| **1 — Client foundation** | Reliable browser tracking | GTM container + 4 pixels live; full event taxonomy (§3) firing; click-ID capture; consent banner + Consent Mode v2 | Phase 0 |
| **2 — Server-side** | No data loss | n8n Salla-webhook pipeline → all 4 CAPIs with `event_id` dedup + hashed PII + click-ID reconciliation; dedup log; Slack alerts | Phase 1 (event_id, click IDs) |
| **3 — Reporting** | Single source of truth | Supermetrics connections; Looker Studio dashboard (all views §8); Salla revenue reconciliation | Phases 1–2 producing data |
| **4 — Optimize & govern** | Continuous improvement | Weekly automated report to Slack/Drive; match-quality monitoring; naming-convention enforcement; quarterly attribution review; incremental server-side for upper funnel | Phase 3 |

**QA gate before each phase completes:** validate every event in each platform's test tool
(Meta Test Events, TikTok Events Manager, Snap Events Manager, GA4 DebugView), confirm dedup, and confirm
values/currency (SAR) match real Salla orders.

---

## 11. Risks & mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Click IDs not captured → poor server match | Under-attribution, higher apparent CPA | GTM capture + order binding (§4) is a Phase-1 hard requirement, QA'd before Phase 2 |
| Pixel + CAPI double-count | Inflated conversions, bad decisions | Shared `event_id`; validate dedup in each platform's test tool |
| Salla native integration overlaps n8n (both send CAPI) | Double-send | Choose one path per channel per event; document ownership; dedup log |
| Consent rejection erodes signal | Data loss | Server-side + Consent Mode modeling; hashed first-party data |
| Token/credential expiry | Silent tracking outage | Slack alerting on CAPI failures; scheduled token-health checks in n8n |
| Currency/timezone mismatches | Wrong ROAS | Normalize to SAR + store timezone in normalization step; reconcile vs Salla |

---

## 12. What I can automate vs. what needs the dashboard

| Task | Automatable here | Where |
|---|---|---|
| Pull ad spend/performance, all 4 channels | ✅ | Supermetrics MCP |
| Reconcile vs real Salla revenue/orders | ✅ | Salla MCP (`reports_*`, `orders_*`) |
| Build server-side conversion pipeline | ✅ | n8n MCP (workflow SDK) |
| Push weekly reports to Slack / Drive | ✅ | Slack + Google Drive MCP |
| Install browser pixels / CAPI tokens on Salla | ⚠️ dashboard | Salla Marketing → Integrations (not exposed via MCP) |
| GTM container + tags | ⚠️ dashboard | Google Tag Manager UI |
| Consent banner | ⚠️ theme/app | Salla theme or consent app |

---

*Next step: confirm the three assumptions in §1, then I'll begin Phase 0 — an audit of what's connected
in Supermetrics and what Salla is already reporting — and turn each phase into concrete, tracked tasks.*
