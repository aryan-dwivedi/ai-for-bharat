# Omni-Agent

**One Command to Sell Everywhere**

Omni-Agent is a SaaS platform that gives Indian e-commerce sellers a single AI-powered command center to manage product listings, competitive pricing, and inventory synchronization across Amazon, Flipkart, and ONDC simultaneously.

One product scan. Coordinated pricing. Zero overselling.

---

## The Problem

Small-to-mid sellers in India manually duplicate work across marketplaces — writing different listings for each platform, tracking competitor prices independently, and reconciling inventory by hand. The cost of failure is severe: out-of-stock cancellations lead to account suspensions, financial penalties, and permanent loss of Buy Box status.

A seller with 200 SKUs across two platforms performs an estimated **40+ hours/month** of manual cross-platform maintenance.

## The Solution

Omni-Agent operates across marketplaces simultaneously with cross-platform intelligence:

- **One Scan, Platform-Specific Listings** — A single product photo or video generates marketplace-tailored listings for Amazon (A9-optimized) and Flipkart (regional keywords) simultaneously.
- **Explainable Agentic Pricing** — The pricing agent makes coordinated cross-platform decisions and explains reasoning in plain language: *"I dropped Flipkart because X, kept Amazon because Y, your margin stays above Z%."*
- **Real-Time Inventory Sync** — Stock changes propagate across all connected marketplaces within 60 seconds, preventing the cancellations that lead to account suspensions.

---

## Features

### AI-Powered Product Scanning
- Upload product images (JPEG, PNG, WebP) or videos (MP4) up to 50MB
- AI extracts product attributes: brand, material, color, dimensions, category, and more
- Review and edit extracted attributes before listing generation

### Cross-Platform Listing Generation
- Amazon-format: A9-optimized titles, 5 bullet points, descriptions, backend search terms
- Flipkart-format: regional keywords, category-specific fields, localized descriptions
- Side-by-side preview and inline editing
- One-click multi-marketplace publishing
- Bulk listing generation (up to 100 products per batch)

### Intelligent Pricing
- Automated competitor price monitoring (configurable intervals, minimum 15 minutes)
- AI-generated pricing recommendations with cross-platform context
- Plain-language reasoning for every recommendation
- Configurable guardrails: minimum margin, price floor, price ceiling per SKU
- Approval workflow or fully autonomous mode (with guardrails)
- Full pricing decision audit log

### Inventory Sync & Guard
- Real-time cross-platform inventory synchronization (< 60 seconds)
- Safety stock buffer configuration per marketplace
- Low-stock and out-of-stock alerts
- Cancellation prevention metrics dashboard
- Complete inventory adjustment audit trail

### Multi-Tenant SaaS
- Team management with role-based access control (Owner, Manager, Viewer)
- Tiered subscriptions: Starter (Free), Pro, Enterprise
- Feature gating based on subscription tier
- Tenant data isolation at every layer

### Reporting & Analytics
- Listing performance metrics (views, clicks, conversion rate)
- Pricing effectiveness reports (Buy Box win rate, revenue impact, margin trends)
- Inventory health reports (stockout frequency, sync accuracy, prevented cancellations)
- CSV export and weekly summary emails

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│       Browser (Next.js)  •  Mobile (Future)             │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│         API Gateway / Load Balancer                      │
│     (Authentication, Rate Limiting, Routing)             │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│               Application Services                       │
│                                                          │
│  Auth  •  AI  •  Listing  •  Pricing                    │
│  Inventory  •  Billing  •  Notifications  •  Analytics  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                Integration Layer                         │
│  Amazon SP-API  •  Flipkart API  •  ONDC  •  Gemini    │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    Data Layer                             │
│  PostgreSQL  •  Redis  •  S3/Object Storage  •  RabbitMQ│
└─────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14+ (React) | SSR for SEO, CSR for dashboard, strong ecosystem |
| **Backend** | FastAPI (Python 3.11+) | Async-native, AI/ML libraries, fast development |
| **Database** | PostgreSQL 15+ | ACID compliance, JSONB for flexible attributes, multi-tenant support |
| **Cache** | Redis 7+ | Real-time state, session management, rate limiting |
| **Message Queue** | RabbitMQ / Redis Streams | Async event processing for inventory sync and pricing jobs |
| **AI/LLM** | Google Gemini 1.5 Pro | Multimodal input (image/video), structured output |
| **Object Storage** | AWS S3 / MinIO | Product media storage |
| **Monitoring** | Prometheus + Grafana | Metrics, alerting, business dashboards |
| **Logging** | ELK Stack / Loki | Centralized logging, audit trails |

---

## Integrations

| Integration | Protocol | Purpose |
|---|---|---|
| Amazon SP-API | REST + OAuth 2.0 | Listings, pricing, inventory, orders |
| Flipkart Seller API | REST + API Key | Listings, pricing, inventory |
| ONDC Protocol | Beckn Protocol | Catalog, inventory, order management (Phase 2) |
| Google Gemini 1.5 Pro | REST API | Product extraction, listing generation, pricing reasoning |
| OpenAI GPT-4o | REST API | LLM fallback provider |
| Razorpay / Stripe | REST API | Subscription billing |
| AWS SES / Resend | REST / SMTP | Transactional emails and alerts |

---

## Subscription Tiers

| Feature | Starter (Free) | Pro | Enterprise |
|---|---|---|---|
| Marketplace Connections | 1 | 2 | All |
| Active SKUs | 25 | 500 | Unlimited |
| AI Listing Generation | 5/day | Unlimited | Unlimited |
| Bulk Operations | No | 25/batch | 100/batch |
| Pricing Agent | View-only | Recommendations + approval | Fully autonomous |
| Inventory Sync | No | Real-time | Real-time + safety stock |
| Team Members | 1 | 3 | 10 |
| API Access | No | No | Yes |

---

## Roadmap

### Phase 1 — Core MVP (Weeks 1–10)
- User registration, authentication, and basic team management
- Amazon SP-API integration (listings + inventory)
- AI product scanning (image/video to structured attributes via Gemini)
- Amazon + Flipkart listing generation with side-by-side preview
- One-click publish to marketplaces
- Basic pricing dashboard (competitor data display, manual recommendations)
- Subscription billing (Starter + Pro tiers)
- Onboarding flow

### Phase 2 — Full Automation (Weeks 11–18)
- Full Flipkart Seller API integration
- Automated competitor price monitoring
- Agentic pricing with guardrails and approval workflow
- Real-time cross-platform inventory sync
- Safety stock and low-stock alerts
- Full RBAC (Owner, Manager, Viewer)
- ONDC protocol integration
- Enterprise subscription tier

### Phase 3 — Scale & Intelligence (Weeks 19–30)
- Bulk product scanning and listing (up to 100 per batch)
- Multi-language listing generation (Hindi, Tamil, Marathi)
- Advanced analytics and reporting
- CSV/Excel export
- Weekly summary emails
- Fully autonomous pricing mode
- API access for Enterprise tier

---

## Target Users

- **Primary:** Small-to-mid Indian marketplace sellers (50–2,000 SKUs) on Amazon India and Flipkart
- **Secondary:** Operations managers at mid-size sellers (2,000–10,000 SKUs)
- **Future:** ONDC network sellers seeking multi-channel tooling

---

## Key Performance Targets

| Metric | Target |
|---|---|
| AI listing generation (P95) | < 15 seconds |
| Dashboard page load (P95) | < 2 seconds |
| Inventory sync propagation | < 60 seconds |
| System uptime (business hours) | 99.9% |
| Concurrent active sessions | 10,000 |
| Total active SKUs supported | 1,000,000 |

---

## Security & Compliance

- **Data Encryption:** AES-256 at rest, TLS 1.2+ in transit
- **Tenant Isolation:** Row-level security with tenant_id scoping on all tables
- **Secrets Management:** Marketplace credentials encrypted in secrets manager; never exposed to clients or logs
- **Authentication:** JWT tokens (24h expiry) with refresh tokens (30-day expiry)
- **Rate Limiting:** 100 requests/minute per authenticated user
- **DPDP Act 2023:** Explicit consent, data export, deletion rights, breach notification within 72 hours
- **OWASP Top 10:** Full compliance with quarterly security audits post-launch

---

## Project Structure

```
ai_bharat/
├── _bmad-output/
│   └── planning-artifacts/
│       ├── prd.md                # Product Requirements Document
│       ├── design.md             # System Design Document
│       ├── requirements.md       # Engineering Requirements Reference
│       └── prd-validation-report.md
├── _bmad/                        # BMAD workflow tooling
└── README.md
```

---

## Getting Started

> Project is in the planning phase. Implementation instructions will be added as development begins.

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose

### Development Setup

```bash
# Clone the repository
git clone <repository-url>
cd ai_bharat

# Backend setup (coming soon)
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend setup (coming soon)
cd frontend
npm install
npm run dev
```

---

## Contributing

This project is in early development. Contribution guidelines will be published once the codebase is established.

---

## License

Proprietary. All rights reserved.

---

**Author:** Aryan  
**Date:** February 15, 2026  
**Version:** 1.0
