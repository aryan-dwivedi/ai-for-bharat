# Requirements Document — Omni-Agent

**Project:** Omni-Agent — "One Command to Sell Everywhere"  
**Version:** 1.0  
**Date:** Sunday, February 15, 2026  
**Status:** Draft

## Document Purpose

This document consolidates all functional and non-functional requirements from the PRD into a structured reference for engineering implementation. Requirements are organized by feature area with clear acceptance criteria and phase mapping.

---

## Functional Requirements

### 1. Authentication & User Management

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR1 | Seller can register with email and password | Registration form validates email format, password strength (min 8 chars, 1 uppercase, 1 number); confirmation email sent; account created in database | 1 |
| FR2 | Seller can log in with email/password or OAuth | Login form authenticates credentials; JWT token issued; OAuth flow redirects to provider and returns with valid token | 1 |
| FR3 | Seller can reset password via email | Password reset link sent to registered email; link expires after 1 hour; new password saved with bcrypt hash | 1 |
| FR4 | Account owner can invite team members | Invitation email sent with signup link; invitee registers and is automatically associated with tenant | 1 |
| FR5 | Account owner can assign roles | Role dropdown shows Owner/Manager/Viewer; role saved to user record; permissions enforced per RBAC matrix | 1 |
| FR6 | Account owner can revoke team member access | Revoke button removes user from tenant; user loses access immediately; existing sessions invalidated | 1 |
| FR7 | System enforces role-based permissions | All API endpoints check user role before executing action; unauthorized actions return 403 | 1 |

### 2. Marketplace Connection

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR8 | Connect Amazon Seller Central via SP-API OAuth | OAuth flow redirects to Amazon; authorization code exchanged for access/refresh tokens; tokens stored encrypted | 1 |
| FR9 | Connect Flipkart Seller via API credentials | Form accepts API key and secret; credentials validated via test API call; stored encrypted | 1 |
| FR10 | Connect ONDC seller node | ONDC registration form collects node URL and credentials; protocol handshake validates connection | 2 |
| FR11 | Display connection health status | Dashboard shows green (connected), yellow (degraded), red (disconnected) per marketplace; status updated every 5 minutes | 1 |
| FR12 | Auto-refresh marketplace API tokens | Background job checks token expiry daily; refreshes tokens 24 hours before expiration; logs refresh events | 1 |
| FR13 | Disconnect marketplace without data loss | Disconnect button removes API credentials; historical listings and metrics retained; reconnection possible | 1 |

### 3. Product Scanning & Analysis

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR14 | Upload product image or video (up to 50MB) | File picker accepts JPEG, PNG, WebP, MP4; validates file size; uploads to object storage; returns URL | 1 |
| FR15 | Preview uploaded media | Uploaded image/video displays in preview pane before processing | 1 |
| FR16 | Extract product attributes from media | AI service sends media to Gemini API; receives structured JSON with brand, material, color, dimensions, category, print type; displays in form | 1 |
| FR17 | Display extracted attributes for review | Attributes shown in editable form fields; seller can review before proceeding | 1 |
| FR18 | Edit extracted attributes | All attribute fields editable; changes saved to product record before listing generation | 1 |
| FR19 | Bulk upload up to 100 media files | Batch upload interface accepts multiple files; processes sequentially; displays progress bar; tier limits enforced | 3 |

### 4. Listing Generation

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR20 | Generate Amazon-format listing | AI generates title (150-200 chars, A9-optimized), 5 bullet points, description, backend search terms; follows Amazon style guide | 1 |
| FR21 | Generate Flipkart-format listing | AI generates title (regional keywords), category-specific fields, description; follows Flipkart format | 1 |
| FR22 | Generate ONDC catalog entry | AI generates Beckn-compliant catalog JSON with required fields | 2 |
| FR23 | View Amazon and Flipkart listings side-by-side | Split-screen view shows both listings simultaneously; synchronized scrolling | 1 |
| FR24 | Edit generated listing fields | All listing fields editable inline; changes saved to draft | 1 |
| FR25 | Request regeneration of listing | Regenerate button re-calls AI service with same attributes; new listing replaces draft | 1 |
| FR26 | Publish listings to marketplaces via API | Publish button calls marketplace API; listing created on platform; status updated to "published" | 1 |
| FR27 | Track listing publication status | Status badge shows pending/published/failed/requires review per marketplace; error messages displayed | 1 |
| FR28 | Bulk listing generation | Batch interface generates listings for up to 100 products; displays progress; tier limits enforced | 1 |
| FR29 | Multi-language listing generation | Language selector (English/Hindi/Tamil/Marathi); AI generates listing in selected language | 3 |

### 5. Pricing Intelligence

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR30 | Display current competitor pricing | Pricing dashboard shows competitor prices per product per marketplace; updated timestamp shown | 1 |
| FR31 | Monitor competitor prices at configurable intervals | Background job polls competitor prices every 15-60 minutes (configurable); stores price history | 2 |
| FR32 | Generate per-platform pricing recommendation | AI analyzes cross-platform data; generates recommendation per marketplace with suggested price | 1 |
| FR33 | Explain pricing reasoning in natural language | Recommendation card shows: action, data source, reasoning, expected outcome in plain language | 1 |
| FR34 | Approve or reject pricing recommendation | Approve/reject buttons on each recommendation; approved changes queued for execution | 1 |
| FR35 | Configure pricing guardrails per SKU | Settings form accepts min margin %, price floor, price ceiling per SKU; validated and saved | 2 |
| FR36 | Execute approved pricing changes via API | Background job calls marketplace API to update price; status updated; seller notified | 2 |
| FR37 | Maintain pricing decision audit log | All pricing events logged with timestamp, trigger, action, seller response, execution status, outcome; viewable in audit table | 2 |

### 6. Inventory Management

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR38 | Display current inventory levels per SKU | Inventory dashboard shows stock count per SKU per marketplace; last sync timestamp shown | 1 |
| FR39 | Sync inventory across marketplaces within 60 seconds | Webhook/polling detects stock change; updates all connected marketplaces via API within 60s; logs sync event | 2 |
| FR40 | Configure safety stock buffer per marketplace | Settings form accepts reserve units per marketplace; buffer applied to available stock calculation | 2 |
| FR41 | Generate low-stock alert | Alert triggered when stock falls below threshold; notification sent via configured channels | 2 |
| FR42 | Display inventory sync history | Sync history table shows: source marketplace, previous count, new count, timestamp per event | 1 |
| FR43 | Display cancellation prevention metrics | Dashboard shows: cancellation count, cancellation rate, sync event count, estimated prevented cancellations (rolling 30 days) | 2 |
| FR44 | Log all inventory adjustment events | All adjustments logged with source, previous count, new count, timestamp, trigger; viewable in audit table | 2 |

### 7. Dashboard & Navigation

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR45 | Navigate between feature areas | Sidebar navigation links to: Scan & List, Pricing, Inventory, Settings, Reports; active page highlighted | 1 |
| FR46 | View unified dashboard | Dashboard shows: last scan timestamp, active pricing recommendations count, inventory sync status, pending actions count | 1 |
| FR47 | Display loading indicators | Spinner or skeleton UI shown during AI processing and API calls; disappears on completion | 1 |
| FR48 | Display real-time notification feed | Notification panel shows recent events (pricing actions, inventory syncs, alerts) with timestamps; auto-refreshes | 1 |

### 8. AI Communication

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR49 | Present AI content in structured format | All AI outputs use section headers, bullet points, marketplace-specific labels; no raw JSON shown | 1 |
| FR50 | Explain autonomous decisions in plain language | All agent actions include: what was done, why, expected outcome in non-technical language | 1 |

### 9. Billing & Subscription

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR51 | View subscription plans with feature comparison | Pricing page shows Starter/Pro/Enterprise tiers with feature matrix; CTA buttons for each tier | 1 |
| FR52 | Subscribe or change plan via payment flow | Payment form integrates with Razorpay/Stripe; successful payment updates subscription; prorated billing applied | 1 |
| FR53 | Enforce feature gates based on subscription | All tier-limited features check active subscription before execution; upgrade prompt shown if limit exceeded | 1 |
| FR54 | Display current usage against plan limits | Settings page shows: active SKU count, marketplace connections, daily AI generations vs. plan limits | 1 |
| FR55 | Send notification at 80% of plan limit | Alert triggered when usage reaches 80% of any limit; notification sent via configured channels | 1 |

### 10. Notifications & Alerts

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR56 | Send in-app notification for key events | Notification panel shows: pricing actions, inventory syncs, low-stock alerts, connection issues, plan warnings | 2 |
| FR57 | Configure notification preferences | Settings form allows enabling/disabling in-app and email per event type; preferences saved | 2 |
| FR58 | Send email alert for critical events | Email sent for: marketplace disconnection, out-of-stock risk, account warnings; uses transactional email service | 2 |

### 11. Reporting & Analytics

| ID | Requirement | Acceptance Criteria | Phase |
|---|---|---|---|
| FR59 | View listing performance metrics | Report shows views, clicks, conversion rate per marketplace (where API provides data); date range filter | 3 |
| FR60 | View pricing effectiveness report | Report shows Buy Box win rate, revenue impact of price changes, margin trends; date range filter | 3 |
| FR61 | View inventory health report | Report shows stockout frequency, sync accuracy %, prevented cancellation count; date range filter | 3 |
| FR62 | Export reports in CSV format | Export button downloads CSV with all report data; filename includes report type and date | 3 |
| FR63 | Send weekly summary email | Automated email sent every Monday with key metrics across all marketplaces; unsubscribe option included | 3 |

---

## Non-Functional Requirements

### Performance

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR1 | AI listing generation completes within 15s (P95) | 95% of listing generation requests complete in ≤15s | APM latency percentile tracking |
| NFR2 | Dashboard pages load within 2s (P95) | 95% of dashboard page loads complete in ≤2s | Real User Monitoring (RUM) |
| NFR3 | In-app navigation responds within 200ms | All navigation clicks respond in ≤200ms | RUM interaction timing |
| NFR4 | Pricing recommendation generation completes within 10s (P95) | 95% of pricing recommendation requests complete in ≤10s | APM latency percentile tracking |
| NFR5 | Inventory sync propagation completes within 60s | 95% of inventory sync events propagate to all marketplaces in ≤60s | Event timestamp delta tracking |

### Scalability

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR6 | Support 10,000 concurrent active sessions | System maintains performance under 10,000 concurrent authenticated users | Load testing with 10k virtual users |
| NFR7 | Handle 1,000,000 total active SKUs | Database and application perform within SLA with 1M SKU records across all tenants | Load testing with 1M SKU dataset |
| NFR8 | Process 100 inventory sync events per second | Message queue and workers process 100 sync events/sec without backlog growth | Load testing with 100 events/sec sustained |
| NFR9 | Support horizontal scaling without code changes | Additional service instances can be added via orchestration without application modification | Deployment test with scaled replicas |

### Availability

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR10 | Maintain 99.9% uptime during business hours (6 AM – 12 AM IST) | System available 99.9% of time during 6 AM – 12 AM IST | Health check monitoring with uptime calculation |
| NFR11 | Scheduled maintenance windows ≤30 minutes | Planned downtime does not exceed 30 minutes; announced 48 hours in advance | Maintenance window tracking |
| NFR12 | Recover from unplanned failure within 5 minutes (RTO) | System restored to operational state within 5 minutes of failure detection | Incident response time tracking |
| NFR13 | Data loss on failure limited to <1 minute (RPO) | Maximum 1 minute of transaction data lost on unplanned failure | Database replication lag monitoring |

### Security

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR14 | Encrypt all data at rest and in transit | Data encrypted with AES-256 at rest; TLS 1.2+ for all network traffic | Security audit and configuration review |
| NFR15 | Store marketplace credentials in encrypted secrets | API credentials stored in secrets manager; never in logs or client code | Code review and secrets scanning |
| NFR16 | Expire authentication tokens appropriately | Access tokens expire after 24h inactivity; refresh tokens expire after 30 days | Token validation logic review |
| NFR17 | Enforce rate limiting at 100 requests/min per user | API gateway blocks requests exceeding 100/min per authenticated user | Rate limiter testing |
| NFR18 | Log all authentication events | All login/logout events logged with IP, timestamp, outcome | Log aggregation and audit |

### Data Privacy & Compliance

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR19 | Logically isolate all seller data per tenant | All queries scoped to tenant_id; no cross-tenant data access possible | Code review and penetration testing |
| NFR20 | Retain seller data for subscription duration + 90 days | Data retained during active subscription + 90 days post-cancellation; then deleted | Data retention policy automation |
| NFR21 | Export seller data within 48 hours of request | Data export completes and download link sent within 48 hours | Export request tracking |
| NFR22 | Complete account deletion within 30 days | All seller data permanently deleted within 30 days of deletion request | Deletion job tracking |

### Observability

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR23 | Log all API requests with key metadata | All requests logged with request ID, timestamp, duration, status code | Log aggregation and sampling |
| NFR24 | Alert when error rate exceeds 1% over 5 minutes | Automated alert triggered when error rate >1% in any 5-minute window | APM alerting configuration |
| NFR25 | Monitor marketplace API health continuously | Marketplace API status checked every 5 minutes; alert on degradation | Health check monitoring |

### Usability

| ID | Requirement | Acceptance Criteria | Measurement Method |
|---|---|---|---|
| NFR26 | Onboarding completable in under 15 minutes | New seller can register, connect marketplace, and publish first listing in ≤15 minutes | User testing and analytics funnel |
| NFR27 | Responsive across desktop and tablet | Application usable on ≥1024px (desktop) and ≥768px (tablet) viewports | Responsive design testing |
| NFR28 | Support media uploads up to 50MB | Image (JPEG/PNG/WebP) and video (MP4) uploads up to 50MB succeed | Upload testing with 50MB files |

---

## Requirements Traceability Matrix

### Phase 1 (Core MVP)

**Authentication & User Management:** FR1–FR7  
**Marketplace Connection:** FR8–FR9, FR11–FR13  
**Product Scanning:** FR14–FR18  
**Listing Generation:** FR20–FR21, FR23–FR28  
**Pricing Intelligence:** FR30, FR32–FR34  
**Inventory Management:** FR38, FR42  
**Dashboard:** FR45–FR48  
**AI Communication:** FR49–FR50  
**Billing:** FR51–FR55  

**Non-Functional:** NFR1–NFR28 (all apply from Phase 1)

### Phase 2 (Full Automation)

**Marketplace Connection:** FR10  
**Listing Generation:** FR22  
**Pricing Intelligence:** FR31, FR35–FR37  
**Inventory Management:** FR39–FR41, FR43–FR44  
**Notifications:** FR56–FR58  

### Phase 3 (Scale & Intelligence)

**Product Scanning:** FR19 (bulk 100)  
**Listing Generation:** FR28 (bulk 100), FR29  
**Reporting:** FR59–FR63  

---

## Sign-off

This requirements document is derived from the PRD v2.0 and serves as the engineering contract for implementation.

**Document Owner:** Aryan  
**Date:** Sunday, February 15, 2026
