# System Design Document — Omni-Agent

**Project:** Omni-Agent  
**Version:** 1.0  
**Date:** Sunday, February 15, 2026  
**Status:** Draft

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer                              │
│  ┌──────────────┐              ┌──────────────┐            │
│  │   Browser    │              │    Mobile    │            │
│  │  (Next.js)   │              │   (Future)   │            │
│  └──────────────┘              └──────────────┘            │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              API Gateway / Load Balancer                     │
│         (Authentication, Rate Limiting, Routing)             │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Application Services                        │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   Auth   │  │    AI    │  │ Listing  │  │ Pricing  │  │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │Inventory │  │ Billing  │  │  Notify  │  │ Analytics│  │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   Integration Layer                          │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Amazon  │  │ Flipkart │  │   ONDC   │  │  Gemini  │  │
│  │  SP-API  │  │   API    │  │ Protocol │  │   API    │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                                │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │PostgreSQL│  │  Redis   │  │  S3/Obj  │  │  Queue   │  │
│  │ (Primary)│  │ (Cache)  │  │ Storage  │  │(RabbitMQ)│  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Principles

- **Service-Oriented:** Clear separation of concerns with independent services
- **Event-Driven:** Async processing for inventory sync and price monitoring
- **Multi-Tenant:** Logical data isolation with tenant_id scoping
- **API-First:** All functionality exposed via REST APIs
- **Stateless Services:** Horizontal scaling without session affinity

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14+ (React) | SSR for SEO, CSR for dashboard, strong ecosystem |
| **Backend** | FastAPI (Python 3.11+) | Async-native, AI/ML libraries, fast development |
| **Database** | PostgreSQL 15+ | ACID compliance, JSONB for flexible attributes, multi-tenant support |
| **Cache** | Redis 7+ | Real-time state, session management, rate limiting |
| **Message Queue** | RabbitMQ or Redis Streams | Async event processing, inventory sync, pricing jobs |
| **AI/LLM** | Google Gemini 1.5 Pro | Multimodal input, structured output, competitive pricing |
| **Object Storage** | AWS S3 / MinIO | Product media storage, cost-effective |
| **Monitoring** | Prometheus + Grafana | Metrics, alerting, business dashboards |
| **Logging** | ELK Stack or Loki | Centralized logging, audit trails |

---

## 3. Service Definitions

### 3.1 Auth Service

**Responsibilities:**
- User registration, login, password reset
- JWT token generation and validation
- Team member management
- RBAC enforcement

**Key APIs:**
- `POST /auth/register` - Register new seller
- `POST /auth/login` - Authenticate and issue token
- `POST /auth/reset-password` - Initiate password reset
- `GET /auth/team` - List team members
- `POST /auth/team/invite` - Invite team member
- `PUT /auth/team/:id/role` - Update member role
- `DELETE /auth/team/:id` - Revoke access

**Database Tables:**
- `users` - User accounts
- `tenants` - Seller organizations
- `user_tenants` - Many-to-many with roles

### 3.2 AI Service

**Responsibilities:**
- Product attribute extraction from media
- Platform-specific listing generation
- Pricing recommendation reasoning

**Key APIs:**
- `POST /ai/extract` - Extract attributes from image/video
- `POST /ai/generate-listing` - Generate marketplace listing
- `POST /ai/pricing-recommendation` - Generate pricing advice

**External Dependencies:**
- Google Gemini 1.5 Pro API
- Fallback to OpenAI GPT-4o

**Processing Flow:**
1. Receive media URL from object storage
2. Call Gemini API with structured prompt
3. Parse JSON response
4. Validate and return structured data

### 3.3 Listing Service

**Responsibilities:**
- Product CRUD operations
- Listing draft management
- Marketplace publishing via APIs
- Publication status tracking

**Key APIs:**
- `POST /listings` - Create product listing
- `GET /listings` - List all products
- `GET /listings/:id` - Get product details
- `PUT /listings/:id` - Update listing
- `POST /listings/:id/publish` - Publish to marketplaces
- `GET /listings/:id/status` - Get publication status

**Database Tables:**
- `products` - Product master data
- `listings` - Platform-specific listing versions
- `publication_status` - Marketplace sync status

### 3.4 Pricing Service

**Responsibilities:**
- Competitor price monitoring
- Pricing recommendation generation
- Price update execution
- Pricing audit log

**Key APIs:**
- `GET /pricing/:sku` - Get current pricing data
- `POST /pricing/monitor` - Start price monitoring
- `GET /pricing/recommendations` - Get pending recommendations
- `POST /pricing/approve/:id` - Approve price change
- `GET /pricing/audit` - Get pricing history

**Background Jobs:**
- Price scraping/API polling (15-60 min intervals)
- Recommendation generation
- Approved price execution

**Database Tables:**
- `competitor_prices` - Price history
- `pricing_recommendations` - AI recommendations
- `pricing_audit_log` - All pricing decisions

### 3.5 Inventory Service

**Responsibilities:**
- Inventory level tracking
- Cross-platform synchronization
- Safety stock management
- Low-stock alerts

**Key APIs:**
- `GET /inventory` - Get inventory levels
- `PUT /inventory/:sku` - Update inventory
- `POST /inventory/sync` - Trigger manual sync
- `GET /inventory/history` - Get sync history

**Event Processing:**
- Webhook receivers for marketplace events
- Polling fallback for platforms without webhooks
- Sync event propagation to all connected marketplaces

**Database Tables:**
- `inventory_levels` - Current stock per SKU per marketplace
- `inventory_sync_log` - Sync event history
- `safety_stock_config` - Per-marketplace buffers

### 3.6 Billing Service

**Responsibilities:**
- Subscription management
- Usage metering
- Payment processing
- Feature gate enforcement

**Key APIs:**
- `GET /billing/plans` - List subscription tiers
- `POST /billing/subscribe` - Create subscription
- `PUT /billing/subscription` - Update subscription
- `GET /billing/usage` - Get current usage

**External Dependencies:**
- Razorpay or Stripe API

**Database Tables:**
- `subscriptions` - Active subscriptions
- `usage_metrics` - SKU count, API calls, etc.
- `invoices` - Billing history

### 3.7 Notification Service

**Responsibilities:**
- In-app notifications
- Email alerts
- Notification preferences

**Key APIs:**
- `GET /notifications` - Get user notifications
- `PUT /notifications/:id/read` - Mark as read
- `PUT /notifications/preferences` - Update preferences

**External Dependencies:**
- AWS SES or Resend for email

**Database Tables:**
- `notifications` - Notification queue
- `notification_preferences` - User settings

---

## 4. Data Model

### 4.1 Core Entities

```sql
-- Tenants (Seller Organizations)
CREATE TABLE tenants (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    subscription_tier VARCHAR(50) DEFAULT 'starter'
);

-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- User-Tenant Relationship (RBAC)
CREATE TABLE user_tenants (
    user_id UUID REFERENCES users(id),
    tenant_id UUID REFERENCES tenants(id),
    role VARCHAR(50) NOT NULL, -- owner, manager, viewer
    PRIMARY KEY (user_id, tenant_id)
);

-- Marketplace Connections
CREATE TABLE marketplace_connections (
    id UUID PRIMARY KEY,
    tenant_id UUID REFERENCES tenants(id),
    marketplace VARCHAR(50) NOT NULL, -- amazon, flipkart, ondc
    credentials JSONB NOT NULL, -- encrypted
    status VARCHAR(50) DEFAULT 'connected',
    last_health_check TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Products
CREATE TABLE products (
    id UUID PRIMARY KEY,
    tenant_id UUID REFERENCES tenants(id),
    sku VARCHAR(255) NOT NULL,
    attributes JSONB NOT NULL, -- brand, material, color, etc.
    media_urls TEXT[],
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(tenant_id, sku)
);

-- Listings (Platform-Specific)
CREATE TABLE listings (
    id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(id),
    marketplace VARCHAR(50) NOT NULL,
    title TEXT NOT NULL,
    description TEXT,
    bullet_points TEXT[],
    price DECIMAL(10,2),
    status VARCHAR(50) DEFAULT 'draft', -- draft, published, failed
    marketplace_listing_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Inventory Levels
CREATE TABLE inventory_levels (
    id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(id),
    marketplace VARCHAR(50) NOT NULL,
    quantity INTEGER NOT NULL,
    safety_stock INTEGER DEFAULT 0,
    last_synced_at TIMESTAMP,
    UNIQUE(product_id, marketplace)
);

-- Pricing Recommendations
CREATE TABLE pricing_recommendations (
    id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(id),
    marketplace VARCHAR(50) NOT NULL,
    current_price DECIMAL(10,2),
    recommended_price DECIMAL(10,2),
    reasoning TEXT NOT NULL,
    status VARCHAR(50) DEFAULT 'pending', -- pending, approved, rejected
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 4.2 Multi-Tenancy Strategy

All tables include `tenant_id` column. Application layer enforces:
- All queries automatically scoped to authenticated user's tenant
- Row-level security policies in PostgreSQL
- No cross-tenant data access possible

---

## 5. Integration Specifications

### 5.1 Amazon SP-API Integration

**Authentication:** OAuth 2.0 with LWA (Login with Amazon)

**Key Endpoints:**
- Catalog Items API - Listing creation/updates
- Pricing API - Price updates
- Inventory API - Stock levels
- Orders API - Order events for inventory sync

**Rate Limits:** Varies by endpoint (e.g., 5 requests/sec for Catalog)

**Implementation:**
- Abstraction layer: `AmazonMarketplaceAdapter`
- Token refresh automation
- Exponential backoff on rate limit errors

### 5.2 Flipkart Seller API Integration

**Authentication:** API Key + Secret

**Key Endpoints:**
- Listings API - Product creation/updates
- Pricing API - Price management
- Inventory API - Stock updates

**Rate Limits:** TBD (document during implementation)

**Implementation:**
- Abstraction layer: `FlipkartMarketplaceAdapter`
- Request throttling
- Circuit breaker pattern

### 5.3 ONDC Protocol Integration (Phase 2)

**Protocol:** Beckn Protocol

**Components:**
- Catalog management
- Inventory updates
- Order fulfillment

**Implementation:**
- Abstraction layer: `ONDCMarketplaceAdapter`
- Protocol version compatibility layer

### 5.4 Google Gemini API Integration

**Model:** Gemini 1.5 Pro

**Use Cases:**
- Product attribute extraction (multimodal input)
- Listing generation (structured output)
- Pricing reasoning (text generation)

**Prompt Engineering:**
- Versioned prompts stored in configuration
- A/B testing capability
- Fallback to GPT-4o on failure

**Implementation:**
```python
class AIService:
    async def extract_attributes(self, media_url: str) -> dict:
        prompt = self.get_prompt("extract_attributes_v1")
        response = await gemini_client.generate_content(
            prompt=prompt,
            media=media_url,
            response_format="json"
        )
        return parse_structured_output(response)
```

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

**Authentication:**
- JWT tokens with 24-hour expiry
- Refresh tokens with 30-day expiry
- Bcrypt password hashing (cost factor 12)

**Authorization:**
- Role-based access control (RBAC)
- Middleware enforces permissions on all endpoints
- Token includes tenant_id and role claims

### 6.2 Data Protection

**At Rest:**
- PostgreSQL encryption (AES-256)
- Marketplace credentials in encrypted secrets manager
- Media files in S3 with server-side encryption

**In Transit:**
- TLS 1.2+ for all connections
- Certificate pinning for marketplace APIs

**Secrets Management:**
- AWS Secrets Manager or HashiCorp Vault
- Automatic rotation for marketplace tokens
- No secrets in code or logs

### 6.3 API Security

**Rate Limiting:**
- 100 requests/minute per authenticated user
- Implemented at API gateway level
- Redis-backed rate limiter

**Input Validation:**
- Pydantic models for all request bodies
- SQL injection prevention via parameterized queries
- XSS prevention via output encoding

---

## 7. Scalability & Performance

### 7.1 Horizontal Scaling

**Stateless Services:**
- All application services stateless
- Session state in Redis
- No server affinity required

**Database Scaling:**
- Read replicas for analytics queries
- Connection pooling (PgBouncer)
- Query optimization and indexing

**Caching Strategy:**
- Redis for frequently accessed data
- Marketplace connection status (5-minute TTL)
- Competitor prices (15-minute TTL)
- User sessions

### 7.2 Async Processing

**Message Queue:**
- RabbitMQ for reliable event delivery
- Separate queues for:
  - Inventory sync events
  - Pricing monitoring jobs
  - Email notifications

**Worker Pools:**
- Dedicated workers for each queue
- Auto-scaling based on queue depth
- Dead letter queues for failed jobs

### 7.3 Performance Optimization

**Database:**
- Indexes on tenant_id, sku, marketplace
- JSONB GIN indexes for attribute searches
- Partitioning for audit logs (by month)

**API Response Times:**
- Target P95 < 200ms for read operations
- Target P95 < 2s for write operations
- Target P95 < 15s for AI operations

---

## 8. Monitoring & Observability

### 8.1 Metrics

**Application Metrics:**
- Request rate, latency, error rate per endpoint
- AI service response times
- Marketplace API success rates
- Queue depth and processing times

**Business Metrics:**
- Active sellers, SKU count
- Listing generation rate
- Pricing recommendation acceptance rate
- Inventory sync success rate

### 8.2 Logging

**Structured Logging:**
- JSON format with request_id, tenant_id, timestamp
- Log levels: DEBUG, INFO, WARNING, ERROR
- Centralized via ELK or Loki

**Audit Logging:**
- All pricing decisions
- All inventory adjustments
- All authentication events
- All RBAC changes

### 8.3 Alerting

**Critical Alerts:**
- Error rate > 1% over 5 minutes
- Marketplace API health degraded
- Database connection pool exhausted
- Queue backlog > 1000 messages

**Warning Alerts:**
- Response time P95 > SLA threshold
- Disk usage > 80%
- Memory usage > 85%

---

## 9. Deployment Architecture

### 9.1 Infrastructure

**Containerization:**
- Docker containers for all services
- Kubernetes or ECS for orchestration
- Helm charts for configuration management

**Environments:**
- Development (local Docker Compose)
- Staging (mirrors production)
- Production (multi-AZ deployment)

### 9.2 CI/CD Pipeline

**Build:**
- Automated tests on every commit
- Docker image build and push to registry
- Security scanning (Trivy, Snyk)

**Deploy:**
- Blue-green deployment for zero downtime
- Automated rollback on health check failure
- Database migrations via Alembic

---

## 10. Phase 1 Implementation Priorities

### Week 1-2: Foundation
- Project setup, CI/CD pipeline
- Database schema and migrations
- Auth service with JWT
- API gateway setup

### Week 3-4: Core Features
- AI service with Gemini integration
- Listing service with Amazon SP-API
- Product scanning and attribute extraction
- Listing generation and preview

### Week 5-6: Publishing
- Marketplace publishing workflow
- Status tracking
- Basic pricing dashboard (read-only)
- Inventory display

### Week 7-8: Frontend
- Next.js application setup
- Dashboard UI
- Scan & List workflow
- Marketplace connection flow

### Week 9-10: Polish & Launch
- Billing integration
- Onboarding flow
- Testing and bug fixes
- Alpha launch

---

## 11. Open Questions & Decisions

| Question | Options | Decision | Owner |
|---|---|---|---|
| Flipkart API access timeline | Q1 2026 vs Q2 2026 | TBD | Product |
| Deployment platform | AWS ECS vs Kubernetes | TBD | DevOps |
| Monitoring stack | Prometheus+Grafana vs Datadog | TBD | Engineering |
| Payment gateway | Razorpay vs Stripe | TBD | Product |

---

## 12. Appendix

### 12.1 API Naming Conventions

- RESTful resource-based URLs
- Plural nouns for collections
- Kebab-case for multi-word resources
- Version prefix: `/api/v1/`

### 12.2 Error Response Format

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Product SKU is required",
    "details": {
      "field": "sku",
      "constraint": "required"
    }
  }
}
```

### 12.3 Database Naming Conventions

- Snake_case for tables and columns
- Plural table names
- Foreign keys: `{table}_id`
- Timestamps: `created_at`, `updated_at`

---

**Document Owner:** Aryan  
**Last Updated:** Sunday, February 15, 2026
