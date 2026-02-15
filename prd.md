---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-03-success
  - step-04-journeys
  - step-05-domain-skipped
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
  - step-12-complete
  - step-e-01-discovery
  - step-e-02-review
  - step-e-03-edit
inputDocuments: []
workflowType: 'prd'
workflow: 'edit'
version: '2.0'
status: 'draft'
documentCounts:
  briefs: 0
  research: 0
  projectDocs: 0
  projectContext: 0
classification:
  projectType: saas_b2b
  domain: e-commerce / marketplace orchestration
  complexity: high
  projectContext: greenfield
lastEdited: 'Friday, February 13, 2026'
editHistory:
  - date: 'Friday, February 13, 2026'
    changes: 'Full production SaaS transformation — removed hackathon framing, expanded all features to real implementations, added saas_b2b sections (tenant model, RBAC, subscription tiers, compliance), rewrote architecture and roadmap, expanded FRs from 21 to 63, expanded NFRs from 7 to 28'
---

# Product Requirements Document — Omni-Agent

**Project:** Omni-Agent — "One Command to Sell Everywhere"
**Author:** Aryan
**Date:** Friday, February 13, 2026
**Version:** 2.0 (Production)

## Executive Summary

### Vision

Omni-Agent is a SaaS platform that gives Indian e-commerce sellers a single AI-powered command center to manage product listings, competitive pricing, and inventory synchronization across Amazon, Flipkart, and ONDC simultaneously. One product scan. Coordinated pricing. Zero overselling.

### The Problem

Small-to-mid sellers in India manually duplicate work across marketplaces: writing different listings for each platform (Amazon requires A9-keyword-heavy titles; Flipkart favors regional search terms), tracking competitor prices independently, and reconciling inventory by hand across seller portals. The cost of failure is severe — out-of-stock cancellations lead to account suspensions, financial penalties, and permanent loss of Buy Box status. A seller with 200 SKUs across two platforms performs an estimated 40+ hours/month of manual cross-platform maintenance.

### The Differentiator

Unlike single-platform tools (SellerApp, Helium 10, Unicommerce), Omni-Agent operates across marketplaces simultaneously with cross-platform intelligence. One product scan generates platform-specific listings. One pricing agent makes coordinated decisions across Amazon and Flipkart based on the seller's full competitive position. One inventory guard prevents cancellations in real-time. No existing tool in the Indian market combines AI-driven listing generation, agentic pricing, and cross-platform inventory sync.

### Target Users

- **Primary:** Small-to-mid Indian marketplace sellers (50–2,000 SKUs) selling on Amazon India and Flipkart, operating solo or with teams of 1–5.
- **Secondary:** Operations managers at mid-size sellers (2,000–10,000 SKUs) managing inventory and pricing across 2–3 marketplaces.
- **Future:** ONDC network sellers seeking multi-channel tooling for the open commerce ecosystem.

### Business Model

SaaS subscription with tiered pricing based on SKU count, marketplace connections, and automation level. Free starter tier for onboarding and product-market fit validation. Revenue scales with seller success — as sellers add more SKUs and marketplaces, they upgrade.

## Success Criteria

### User Success

- Sellers reduce time spent on cross-platform listing creation by 80% (from ~6 hours to <1 hour for 10 products)
- Sellers maintain Buy Box on 70%+ of eligible listings with pricing agent active
- Out-of-stock cancellation rate drops below 1% for sellers using inventory sync
- Sellers complete onboarding (registration to first published listing) in under 15 minutes

### Business Success

- 1,000 active sellers within 12 months of launch
- Monthly recurring revenue (MRR) reaches ₹15L within 12 months
- Seller retention rate exceeds 85% month-over-month after first 90 days
- Free-to-paid conversion rate exceeds 15% within 60 days of signup
- Customer acquisition cost (CAC) recoverable within 6 months via subscription revenue

### Technical Success

- System uptime of 99.9% during business hours (6 AM – 12 AM IST)
- AI listing generation completes within 15 seconds (P95)
- Inventory sync propagation across marketplaces within 60 seconds of stock change event
- Marketplace API integration success rate exceeds 99% under normal conditions
- Zero data leakage between tenants

### Measurable Outcomes

| KPI | Target | Measurement Period |
|---|---|---|
| Time to list 10 products (cross-platform) | < 60 minutes | Per session |
| Buy Box win rate (pricing agent active) | > 70% | Rolling 30 days |
| Out-of-stock cancellation rate | < 1% | Rolling 30 days |
| Onboarding completion rate | > 60% | Within 24 hours of signup |
| AI listing acceptance rate (no edits needed) | > 75% | Rolling 30 days |
| Inventory sync accuracy | > 99% | Rolling 30 days |
| System uptime | > 99.9% | Monthly |

## User Journeys

### Persona 1: Priya, 28, Jaipur — Solo Seller

Small kurta business owner. Designs her own block-printed kurtas. ~150 SKUs across Amazon and Flipkart. Solo operator — no employees. Selling online for 2 years. Loses ~4 hours every Sunday managing cross-platform listings. Had her Flipkart account suspended once due to consecutive out-of-stock cancellations.

### Journey 1: "The New Product Launch" (Master Scan → Publish)

**Opening Scene:** Priya finished a new collection — 12 kurta designs. It's 10 PM. Listing 12 products across both platforms took her entire last Sunday — Amazon needs keyword-heavy titles with specific bullet formats, Flipkart wants different keywords and descriptions.

**Rising Action:** She opens Omni-Agent, points her phone at the first kurta, records a 10-second video capturing fabric, print pattern, and color. Hits "Generate."

**Climax:** Two listings appear side-by-side. Amazon: A9-optimized — "Hand Block Printed Cotton Kurta for Women, Jaipur Traditional..." Flipkart: regional search terms, different format. Both have auto-extracted details: cotton, indigo, block print. Zero typing. She reviews, tweaks one keyword on the Flipkart listing, and hits "Publish to Both."

**Resolution:** Listings go live on Amazon and Flipkart within minutes. All 12 kurtas listed and published in under 45 minutes. Previously took 6+ hours.

> **Requirements Revealed:** Video/image upload, AI product attribute extraction, platform-specific listing generation, side-by-side preview, inline editing, one-click multi-marketplace publishing, marketplace API integration.

### Journey 2: "The Price War" (Buy-Box War Room)

**Opening Scene:** Priya holds the Buy Box on 8 of 12 Amazon listings. A Flipkart competitor undercuts her best-seller by ₹50. She doesn't know — sales quietly dropped to zero for 3 days.

**Rising Action:** Omni-Agent's pricing agent detects the competitor price drop within 15 minutes. Analyzes both platforms: Priya is losing on Flipkart but still winning on Amazon with healthy margins.

**Climax:** Agent notifies: "Your competitor dropped the Indigo Block Print to ₹449. I recommend adjusting your Flipkart price to ₹429 to recapture the Buy Box. Keeping Amazon at ₹549 — you're still winning there. Reason: Your margin at ₹429 is still 22%, and losing the Flipkart Buy Box costs you ~₹3,000/week in revenue." One-tap approval.

**Resolution:** Price updates on Flipkart via API within minutes. Sales resume. Dashboard shows: "Buy Box recaptured on Flipkart within 4 hours. Amazon price maintained — still winning." Monthly pricing log shows all decisions, reasoning, and outcomes.

> **Requirements Revealed:** Automated competitor price monitoring, cross-platform pricing analysis, natural language reasoning with data, approval workflow, API-driven price updates, pricing decision audit log, configurable pricing rules (min margin, floor/ceiling).

### Journey 3: "The Cancellation That Didn't Happen" (Inventory Guard)

**Opening Scene:** 3 units left of her best-seller. 2 sell on Amazon in an hour. Flipkart still shows "In Stock." If someone orders before she updates, she cancels — three more cancellations and Flipkart suspends her account again.

**Rising Action:** Amazon order event triggers Omni-Agent's Inventory Guard via webhook.

**Climax:** Flipkart stock updated from 3 to 1 within 45 seconds. No manual login, no spreadsheet. Priya gets a notification: "Inventory synced: Indigo Block Print now shows 1 unit across all platforms."

**Resolution:** Dashboard next morning: "12 sync events overnight. 0 out-of-stock cancellations this month. Safety stock buffer of 1 unit maintained on Flipkart." First cancellation-free month in six months.

> **Requirements Revealed:** Real-time inventory event detection via marketplace webhooks/polling, cross-platform stock synchronization within 60 seconds, configurable safety stock buffer, low-stock alerts, cancellation prevention metrics, inventory adjustment audit log.

### Persona 2: Ravi, 35, Mumbai — Operations Manager

Operations manager at a mid-size ethnic wear brand. Manages 800+ SKUs across Amazon and Flipkart. Team of 3 (Ravi + 2 catalog assistants). Ravi handles pricing strategy and inventory; assistants handle listing creation. Currently using spreadsheets and manual seller portal updates. Exploring ONDC expansion.

### Journey 4: "Connecting the Business" (Onboarding & Team Setup)

**Opening Scene:** Ravi heard about Omni-Agent from a seller community forum. He wants to connect his Amazon and Flipkart accounts and get his team set up before migrating their catalog.

**Rising Action:** Ravi signs up, connects Amazon Seller Central via OAuth — Omni-Agent walks him through the SP-API authorization. Connects Flipkart via API credentials. Both show "Connected — Healthy" within 2 minutes.

**Climax:** Ravi invites his two assistants. Assigns them "Manager" role — they can create and edit listings, but can't change pricing rules or disconnect marketplaces. Sets up pricing guardrails: minimum 20% margin, never price below ₹399 on any SKU. Configures safety stock: always reserve 2 units on each platform.

**Resolution:** First bulk upload — 50 products scanned and listed across both platforms in under an hour. Team is operational. Ravi reviews the unified dashboard: all SKUs, pricing status, and inventory health in one view.

> **Requirements Revealed:** Marketplace OAuth/credential connection flow, connection health monitoring, team member invitation, role-based access control (Owner/Manager/Viewer), pricing rule configuration (min margin, price floor), safety stock configuration, bulk product operations, unified multi-feature dashboard.

### Journey Requirements Summary

| Capability | J1: Launch | J2: Pricing | J3: Inventory | J4: Onboarding |
|---|---|---|---|---|
| Video/Image Upload & AI Extraction | **Core** | — | — | — |
| Platform-Specific Listing Generation | **Core** | — | — | Supporting |
| Multi-Marketplace Publishing via API | **Core** | — | — | — |
| Competitor Price Monitoring | — | **Core** | — | — |
| Agentic Pricing Decisions & Execution | — | **Core** | — | — |
| Cross-Platform Inventory Sync | — | — | **Core** | — |
| Safety Stock & Low-Stock Alerts | — | — | **Core** | Supporting |
| Marketplace Connection Management | Supporting | Supporting | Supporting | **Core** |
| Team Management & RBAC | — | — | — | **Core** |
| Pricing Rule Configuration | — | Supporting | — | **Core** |
| Unified Dashboard | Supporting | Supporting | **Core** | **Core** |
| Notifications & Alerts | — | **Core** | **Core** | — |
| Bulk Operations | Supporting | — | — | **Core** |

## Innovation & Novel Patterns

### Detected Innovation Areas

1. **One Scan, Platform-Specific Outputs** — A single product video generates marketplace-tailored listings simultaneously. The AI differentiates between Amazon A9 keyword optimization and Flipkart's regional search preferences. One input, intelligently differentiated outputs. No existing tool in India offers this.

2. **Explainable Agentic Pricing** — The pricing agent communicates reasoning in plain language to non-technical sellers: "I dropped Flipkart because X, kept Amazon because Y, your margin stays above Z%." Conversational AI for real business decisions — not a black box.

3. **Cross-Platform Intelligence** — The system maintains awareness across all connected marketplaces. It makes coordinated decisions based on the seller's position across the full ecosystem, not isolated per-platform optimization. Pricing on Flipkart considers Amazon position. Inventory on Amazon considers Flipkart stock.

### Market Context & Competitive Landscape

- **Greenfield in the Indian market** — no tool combines AI listing generation, agentic pricing, and cross-platform inventory sync for Indian sellers.
- Existing tools focus on single-platform analytics (SellerApp, Helium 10) or basic multi-channel listing management (Unicommerce, Browntape) without AI-driven content generation or autonomous pricing.
- ONDC is emerging with no established multi-marketplace tooling — early mover advantage.
- India's e-commerce seller base exceeds 1.2 million active sellers across Amazon and Flipkart, with the majority being SMBs managing <1,000 SKUs.

### Validation Approach

- **Phase 1 (Alpha):** Closed beta with 10–20 sellers from Jaipur/Mumbai seller communities. Measure time saved, listing quality acceptance rate, and cancellation rate reduction.
- **Phase 2 (Beta):** Open beta with 100–500 sellers. Measure conversion (free-to-paid), retention, and Buy Box win rate improvements.
- **Phase 3 (Launch):** Public launch with referral program. Measure organic growth, MRR trajectory, and churn.

### Risk Mitigation

- **AI Quality:** Gemini may misidentify product details → always show preview before publishing; allow manual edits; track acceptance rate to improve prompts over time.
- **Platform API Stability:** Marketplace APIs may change, rate-limit, or restrict access → build abstraction layer per marketplace; monitor API health; implement circuit breakers and graceful degradation.
- **Seller Trust:** Autonomous pricing may scare sellers → default to "suggest + approve" mode; fully autonomous mode opt-in only after seller configures guardrails (min margin, price floor/ceiling).
- **Regulatory:** Indian DPDP Act 2023 compliance for seller data → data encryption, consent management, deletion rights, no cross-tenant access.
- **Market Timing:** ONDC protocol still evolving → build ONDC as Phase 2/3 integration; maintain protocol abstraction layer for future changes.

## Technical Requirements

### Architecture Overview

Service-oriented architecture with clear separation between AI processing, marketplace integration, and user-facing application. Asynchronous event-driven processing for inventory sync and price monitoring. All marketplace API credentials server-side only.

### Architecture Diagram

```
[Seller Browser / Mobile]
        ↓
[Frontend Application (SSR + SPA)]
        ↓
[API Gateway / Load Balancer]
        ↓
[Application Services]
    ├── Auth Service (registration, login, RBAC, tokens)
    ├── AI Service (product extraction, listing generation, pricing reasoning)
    │       └── → LLM API (Gemini 1.5 Pro / fallback)
    ├── Listing Service (CRUD, formatting, publishing)
    │       ├── → Amazon SP-API
    │       ├── → Flipkart Seller API
    │       └── → ONDC Protocol (Phase 2)
    ├── Pricing Service (monitoring, recommendation, execution)
    │       └── → Marketplace Price APIs / Scraping Fallback
    ├── Inventory Service (sync, safety stock, alerts)
    │       └── → Marketplace Inventory APIs / Webhooks
    ├── Billing Service (subscriptions, usage metering, payments)
    │       └── → Payment Gateway
    └── Notification Service (in-app, email, webhooks)
        ↓
[Message Queue (async events: inventory changes, price alerts, sync jobs)]
        ↓
[Primary Database] + [Cache Layer] + [Object Storage (media)]
```

### Recommended Technology Stack

| Layer | Recommendation | Rationale |
|---|---|---|
| Frontend | Next.js (React) | SSR for SEO (landing/pricing pages), CSR for dashboard, strong ecosystem |
| Backend | FastAPI (Python) | Async-native, strong AI/ML library ecosystem, fast development |
| Database | PostgreSQL | Relational integrity for multi-tenant SaaS, JSONB for flexible product attributes |
| Cache | Redis | Real-time inventory state, session management, rate limiting |
| Message Queue | RabbitMQ or Redis Streams | Async inventory sync events, price monitoring jobs |
| AI/LLM | Gemini 1.5 Pro via Google AI API | Multimodal (video/image input), strong structured output, competitive pricing |
| Object Storage | S3-compatible (AWS S3 / MinIO) | Product media storage, cost-effective at scale |
| Infrastructure | Containerized (Docker + orchestration) | Consistent deployment, horizontal scaling |
| Monitoring | Prometheus + Grafana or equivalent | APM, API health, business metrics dashboards |

*Note: Final technology decisions deferred to Architecture Document. These are starting recommendations.*

### Integration List

| Integration | Priority | Protocol | Status |
|---|---|---|---|
| Google Gemini 1.5 Pro | Phase 1 | REST API | Primary AI provider |
| Amazon SP-API | Phase 1 | REST + OAuth 2.0 | Listings, pricing, inventory, orders |
| Flipkart Seller API | Phase 1 | REST + API Key | Listings, pricing, inventory |
| ONDC Protocol | Phase 2 | Beckn Protocol | Catalog, inventory, order management |
| Payment Gateway (Razorpay/Stripe) | Phase 1 | REST API | Subscription billing |
| Email Service (SES/Resend) | Phase 1 | REST/SMTP | Transactional emails, alerts |
| LLM Fallback (OpenAI GPT-4o) | Phase 1 | REST API | Fallback if primary AI unavailable |

### Key Architectural Decisions

1. **Multi-tenant with logical isolation** — Single database with tenant_id on all tables. Simpler operations, lower cost at early scale. Migrate to physical isolation if enterprise clients require it.
2. **Async inventory sync** — Event-driven via message queue. Marketplace webhooks (where available) + polling fallback. Ensures <60s sync without blocking user requests.
3. **AI abstraction layer** — LLM calls wrapped in provider-agnostic interface. Enables switching between Gemini, GPT-4o, or future models without application changes.
4. **Marketplace abstraction layer** — Each marketplace integration behind a common interface (list, price, inventory, order). Adding new marketplaces requires only implementing the interface, not changing core logic.
5. **Server-side API credentials only** — All marketplace API keys and tokens stored encrypted server-side. Frontend never sees credentials. Zero client-side API key exposure.

## Product Scope & Roadmap

### Phased Delivery Strategy

Three phases. Each phase delivers independently usable value. Phase 1 is a viable product; Phase 2 and 3 expand the moat.

### Phase 1: Core MVP (Weeks 1–10)

**Goal:** Seller can scan products, generate listings, and publish to one marketplace with basic pricing insights.

**Deliverables:**
- User registration, authentication, and basic team management (Owner + Viewer roles)
- Amazon SP-API integration (listings + inventory read)
- AI product scanning (image/video → structured attributes via Gemini)
- Amazon + Flipkart listing generation (AI-powered, platform-specific)
- Side-by-side listing preview and inline editing
- One-click publish to Amazon (Flipkart publish in Phase 1 if API timeline allows)
- Basic pricing dashboard (competitor data display, manual recommendations)
- Subscription billing (Starter + Pro tiers)
- Onboarding flow

**Team:** 2 backend engineers, 1 frontend engineer, 1 AI/ML engineer (or full-stack with AI focus)

### Phase 2: Full Automation (Weeks 11–18)

**Goal:** Autonomous pricing agent, real-time inventory sync, full Flipkart integration.

**Deliverables:**
- Flipkart Seller API full integration (listings, pricing, inventory, orders)
- Automated competitor price monitoring (configurable intervals, minimum 15-minute cycle)
- Agentic pricing with configurable guardrails (min margin, floor/ceiling) and approval workflow
- Real-time cross-platform inventory sync via webhooks + polling fallback
- Safety stock buffer configuration per marketplace
- Low-stock and out-of-stock alerts
- Full RBAC (Owner, Manager, Viewer)
- Enterprise subscription tier
- Cancellation prevention metrics dashboard

**Team:** Same as Phase 1 + 1 additional backend engineer

### Phase 3: Scale & Intelligence (Weeks 19–30)

**Goal:** ONDC, bulk operations, analytics, multi-language — expand the moat.

**Deliverables:**
- ONDC protocol integration (catalog, inventory, order management)
- Bulk product scanning and listing (up to 100 products per batch)
- Multi-language listing generation (Hindi, Tamil, Marathi — regional marketplace optimization)
- Advanced analytics (listing performance, pricing effectiveness, inventory health reports)
- CSV/Excel export for reports
- Weekly summary email with key metrics
- Fully autonomous pricing mode (opt-in, no approval needed, with guardrails)
- API access for Enterprise tier (programmatic listing/pricing management)

**Team:** Same as Phase 2

### Resource Requirements

| Role | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Backend Engineers | 2 | 3 | 3 |
| Frontend Engineer | 1 | 1 | 1 |
| AI/ML Engineer | 1 | 1 | 1 |
| Product Manager | 1 (part-time) | 1 | 1 |
| Designer | 1 (part-time, first 4 weeks) | On-call | On-call |
| DevOps | 1 (part-time) | 1 (part-time) | 1 |

### Risk Mitigation

- **Technical:** Marketplace API rate limits — implement request throttling, caching, and exponential backoff. Pre-validate API access during onboarding.
- **AI Quality:** Prompt regression — maintain prompt versioning, A/B test prompt changes, track listing acceptance rate as quality proxy.
- **Market:** Seller acquisition cost — seed via Jaipur/Mumbai seller communities, seller forums, and marketplace seller events. Target CAC < ₹2,000.
- **Competitive:** Incumbents adding AI features — speed is the advantage. Ship Phase 1 MVP fast, build switching cost through data and workflow integration.
- **Regulatory:** DPDP Act compliance — engage legal counsel during Phase 1. Implement data export and deletion capabilities from Day 1.

## Tenant Model

### Architecture

Multi-tenant with logical data isolation. All tenants share infrastructure; data separated at the application and database layer.

### Isolation Strategy

| Layer | Isolation Method |
|---|---|
| Database | Tenant ID column on all tables; enforced at query layer via row-level security |
| API | Tenant context extracted from authentication token; all queries scoped to tenant |
| Media Storage | Tenant-prefixed object paths; no cross-tenant path traversal |
| Marketplace Credentials | Encrypted per-tenant; decrypted only within tenant-scoped service context |
| Cache | Tenant-namespaced keys |

### Tenant Lifecycle

- **Provisioning:** Automatic on registration. No manual setup required.
- **Scaling:** Tenants share compute; database connection pooling prevents resource starvation.
- **Offboarding:** Data retained for 90 days post-subscription cancellation, then permanently deleted per retention policy. Seller can request immediate deletion.

## RBAC Matrix

### Roles

- **Owner:** Full account control. One per tenant. Can transfer ownership.
- **Manager:** Operational access. Can manage products, pricing, and inventory. Cannot access billing or marketplace connections.
- **Viewer:** Read-only access to dashboards and reports.

### Permission Matrix

| Permission | Owner | Manager | Viewer |
|---|---|---|---|
| View dashboards and reports | Yes | Yes | Yes |
| Export reports (CSV) | Yes | Yes | Yes |
| Generate and edit listings | Yes | Yes | No |
| Publish listings to marketplaces | Yes | Yes | No |
| Configure pricing rules | Yes | Yes | No |
| Approve/reject pricing recommendations | Yes | Yes | No |
| Configure inventory settings (safety stock, alerts) | Yes | Yes | No |
| Upload products (single and bulk) | Yes | Yes | No |
| Connect/disconnect marketplace accounts | Yes | No | No |
| Manage team members and assign roles | Yes | No | No |
| Manage billing and subscription | Yes | No | No |
| Delete account and data | Yes | No | No |

### Constraints

- Maximum team size governed by subscription tier (Starter: 1, Pro: 3, Enterprise: 10)
- Owner role cannot be deleted — must transfer ownership first
- Role changes take effect immediately upon save

## Subscription Tiers

### Tier Structure

| Feature | Starter (Free) | Pro | Enterprise |
|---|---|---|---|
| **Marketplace Connections** | 1 | 2 | All (Amazon + Flipkart + ONDC) |
| **Active SKUs** | Up to 25 | Up to 500 | Unlimited |
| **AI Listing Generation** | 5 per day | Unlimited | Unlimited |
| **Bulk Operations** | No | Up to 25 per batch | Up to 100 per batch |
| **Pricing Agent** | View-only (no recommendations) | Recommendations + approval flow | Fully autonomous mode available |
| **Inventory Sync** | No | Real-time sync | Real-time sync + safety stock |
| **Team Members** | 1 (Owner only) | Up to 3 | Up to 10 |
| **Multi-language Listings** | No | No | Yes |
| **Reports & Analytics** | Basic dashboard | Full reports | Full reports + CSV export |
| **API Access** | No | No | Yes |
| **Support** | Community (forum) | Email (24-hour response) | Priority (4-hour response) |

### Pricing Strategy

Pricing indexed to Indian SMB seller economics. Target Pro tier at a price recoverable by preventing 2–3 out-of-stock cancellations per month or saving 10+ hours of manual listing work. Enterprise priced for mid-size sellers where the platform replaces a part-time employee's workload.

*Exact pricing to be validated during beta based on willingness-to-pay research. Initial range: Pro ₹1,499–2,499/month, Enterprise ₹4,999–7,999/month.*

### Upgrade/Downgrade Rules

- Upgrades take effect immediately with prorated billing
- Downgrades take effect at next billing cycle
- If downgrade would exceed new tier limits (e.g., 300 SKUs on Starter), seller must reduce SKU count before downgrade completes
- Feature access gated in real-time based on active subscription

## Compliance Requirements

### Marketplace Terms of Service

- All API usage within documented rate limits per marketplace
- No scraping of marketplace data where official APIs are available
- Listing content complies with marketplace content policies (no prohibited claims, no keyword stuffing beyond platform guidelines)
- Pricing changes comply with marketplace minimum/maximum price policies

### Data Privacy (Indian DPDP Act 2023)

- Explicit consent collected at registration for data processing purposes
- Seller can view, export, and delete all personal and business data
- Data processing limited to stated purposes (listing management, pricing, inventory sync)
- No selling or sharing of seller data with third parties
- Data breach notification within 72 hours to affected sellers and authorities

### Financial Data

- Subscription payment processing via PCI-DSS Level 1 compliant payment gateway (no raw card data stored)
- Marketplace API credentials treated as sensitive financial data — encrypted at rest and in transit
- All pricing decisions auditable with full log (timestamp, trigger, action, outcome, approval status)

### Platform Security

- OWASP Top 10 compliance for web application security
- Regular (quarterly) security audits and penetration testing post-launch
- Dependency vulnerability scanning in CI/CD pipeline

## Functional Requirements

### Authentication & User Management

- **FR1:** Seller can register with email and password
- **FR2:** Seller can log in with email/password or third-party OAuth provider
- **FR3:** Seller can reset password via email verification link
- **FR4:** Account owner can invite team members by email address
- **FR5:** Account owner can assign roles (Owner, Manager, Viewer) to team members per RBAC matrix
- **FR6:** Account owner can revoke team member access with immediate effect
- **FR7:** System enforces role-based permissions on all actions per RBAC matrix

### Marketplace Connection

- **FR8:** Seller can connect Amazon Seller Central account via SP-API OAuth authorization flow
- **FR9:** Seller can connect Flipkart Seller account via API credential entry
- **FR10:** Seller can connect ONDC seller node via protocol registration (Phase 2)
- **FR11:** System displays connection health status per marketplace (connected, degraded, disconnected)
- **FR12:** System refreshes marketplace API tokens automatically before expiration
- **FR13:** Seller can disconnect a marketplace account without losing historical data

### Product Scanning & Analysis

- **FR14:** Seller can upload a product image (JPEG, PNG, WebP) or video (MP4) up to 50MB
- **FR15:** Seller can preview uploaded media before processing
- **FR16:** System extracts product attributes from uploaded media: brand, material, color, dimensions, category, print type, and other visually identifiable characteristics
- **FR17:** System displays extracted attributes for seller review and editing before listing generation
- **FR18:** Seller can edit any extracted attribute before proceeding to listing generation
- **FR19:** System supports bulk upload of up to 100 media files per batch (tier-dependent limits applied)

### Listing Generation

- **FR20:** System generates Amazon-format listing from extracted attributes: A9-optimized title, 5 bullet points, product description, and backend search terms
- **FR21:** System generates Flipkart-format listing from extracted attributes: regional keywords, Flipkart-specific category fields, and description format
- **FR22:** System generates ONDC-format catalog entry from extracted attributes (Phase 2)
- **FR23:** Seller can view Amazon and Flipkart listings side-by-side for comparison
- **FR24:** Seller can edit any field in a generated listing before publishing
- **FR25:** Seller can request regeneration of any individual listing field or the full listing
- **FR26:** Seller can publish approved listings directly to connected marketplaces via API
- **FR27:** System tracks listing publication status per marketplace: pending, published, failed, requires review
- **FR28:** System supports bulk listing generation for up to 100 products per batch (tier-dependent limits applied)
- **FR29:** System generates listings in seller-selected language (English, Hindi, Tamil, Marathi) for supported marketplaces (Phase 3)

### Pricing Intelligence

- **FR30:** System displays current competitor pricing data per product per marketplace
- **FR31:** System monitors competitor prices at configurable intervals (minimum every 15 minutes)
- **FR32:** System generates per-platform pricing recommendation with cross-platform context
- **FR33:** System explains pricing reasoning in natural language, including: action recommended, data source, reasoning logic, and expected outcome
- **FR34:** Seller can approve or reject each pricing recommendation individually
- **FR35:** Seller can configure pricing guardrails per SKU: minimum margin percentage, price floor, and price ceiling
- **FR36:** System executes approved pricing changes to connected marketplaces via API
- **FR37:** System maintains pricing decision audit log: timestamp, trigger event, recommended action, seller response, execution status, and outcome

### Inventory Management

- **FR38:** System displays current inventory levels per SKU across all connected marketplaces
- **FR39:** System synchronizes inventory levels across connected marketplaces within 60 seconds of a stock change event
- **FR40:** Seller can configure safety stock buffer per marketplace (reserve units not listed as available)
- **FR41:** System generates alert when stock falls below seller-configured threshold per SKU
- **FR42:** System displays inventory sync history: each adjustment with source marketplace, previous count, new count, and timestamp
- **FR43:** System displays cancellation prevention metrics: cancellation count, cancellation rate, sync event count, and estimated prevented cancellations per rolling 30-day period
- **FR44:** System logs all inventory adjustment events with source, previous count, new count, timestamp, and trigger

### Dashboard & Navigation

- **FR45:** Seller navigates between feature areas: Scan & List, Pricing, Inventory, Settings, Reports
- **FR46:** Seller views unified dashboard showing: last scan timestamp, active pricing recommendations count, current inventory sync status, and pending actions count
- **FR47:** System displays loading indicators during all AI processing and marketplace API operations
- **FR48:** Dashboard displays real-time notification feed of marketplace events and agent actions

### AI Communication

- **FR49:** System presents all AI-generated content in structured format with section headers, bullet points, and marketplace-specific labels
- **FR50:** System explains all autonomous decisions in plain language without technical jargon, including what action was taken, why, and what the expected outcome is

### Billing & Subscription

- **FR51:** Seller can view available subscription plans with feature comparison
- **FR52:** Seller can subscribe to or change plan via integrated payment flow
- **FR53:** System enforces feature gates based on active subscription tier in real-time
- **FR54:** System displays current usage against plan limits (active SKU count, marketplace connections, daily AI generations)
- **FR55:** System sends notification when seller reaches 80% of any plan limit

### Notifications & Alerts

- **FR56:** System sends in-app notification for: pricing agent actions, inventory sync events, low-stock alerts, marketplace connection issues, and plan limit warnings
- **FR57:** Seller can configure notification preferences (in-app, email, or both) per event type
- **FR58:** System sends email alert for critical events: marketplace disconnection, out-of-stock risk, and account-level warnings

### Reporting & Analytics

- **FR59:** Seller can view listing performance metrics per marketplace: views, clicks, and conversion rate (where marketplace API provides this data)
- **FR60:** Seller can view pricing effectiveness report: Buy Box win rate, revenue impact of price changes, and margin trends over time
- **FR61:** Seller can view inventory health report: stockout frequency, sync accuracy percentage, and prevented cancellation count
- **FR62:** Seller can export any report in CSV format
- **FR63:** System sends weekly summary email with key metrics across all connected marketplaces

### Phase Mapping

| Phase | Functional Requirements |
|---|---|
| Phase 1 (Core MVP) | FR1–FR9, FR11–FR21, FR23–FR28, FR30, FR32–FR34, FR38, FR42, FR45–FR55 |
| Phase 2 (Full Automation) | FR10, FR22, FR31, FR35–FR37, FR39–FR41, FR43–FR44, FR56–FR58 |
| Phase 3 (Scale & Intelligence) | FR19 (bulk 100), FR28 (bulk 100), FR29, FR59–FR63 |

## Non-Functional Requirements

### Performance

- **NFR1:** AI listing generation (media upload → structured listing output) completes within 15 seconds for P95 of requests
- **NFR2:** Dashboard pages load within 2 seconds for P95 of requests under normal load
- **NFR3:** In-application navigation responds within 200 milliseconds
- **NFR4:** Pricing recommendation generation completes within 10 seconds for P95 of requests
- **NFR5:** Inventory sync propagation from source marketplace event to all connected marketplaces completes within 60 seconds

### Scalability

- **NFR6:** System supports up to 10,000 concurrent active seller sessions
- **NFR7:** System handles up to 1,000,000 total active SKUs across all tenants
- **NFR8:** System processes up to 100 inventory sync events per second across all tenants
- **NFR9:** System supports horizontal scaling of all services without application code changes

### Availability

- **NFR10:** System maintains 99.9% uptime during business hours (6:00 AM – 12:00 AM IST) as measured by health check monitoring
- **NFR11:** Scheduled maintenance windows do not exceed 30 minutes and are announced 48 hours in advance
- **NFR12:** System recovers from unplanned failure within 5 minutes (Recovery Time Objective)
- **NFR13:** Data loss on unplanned failure limited to under 1 minute of transactions (Recovery Point Objective)

### Security

- **NFR14:** All data encrypted at rest using AES-256 equivalent and in transit using TLS 1.2+
- **NFR15:** Marketplace API credentials stored in encrypted secrets management; never exposed to client-side code or logs
- **NFR16:** Authentication tokens expire after 24 hours of inactivity; refresh tokens expire after 30 days
- **NFR17:** System enforces rate limiting at 100 API requests per minute per authenticated user
- **NFR18:** All authentication events logged with IP address, timestamp, and outcome (success/failure)

### Data Privacy & Compliance

- **NFR19:** All seller data logically isolated per tenant; no cross-tenant data access possible at application or database layer
- **NFR20:** System retains seller data for duration of active subscription plus 90 days post-cancellation
- **NFR21:** Seller can export all personal and business data within 48 hours of request
- **NFR22:** Account and data deletion completes within 30 days of seller request

### Observability

- **NFR23:** All API requests logged with request ID, timestamp, response duration, and HTTP status code
- **NFR24:** System generates automated alerts when error rate exceeds 1% over any 5-minute window
- **NFR25:** Marketplace API health monitored continuously with automatic notification when status degrades

### Usability

- **NFR26:** Onboarding flow (registration → marketplace connection → first listing published) completable in under 15 minutes for a new seller
- **NFR27:** Application responsive across desktop (1024px and above) and tablet (768px and above) viewports
- **NFR28:** All media uploads support JPEG, PNG, WebP images and MP4 video up to 50MB
