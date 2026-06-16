# System Architecture
## Tanzanian Digital Wallet Platform

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                             │
├──────────────────┬──────────────────┬──────────────────────┤
│  Flutter Mobile  │  React Admin     │  Web Dashboard       │
│  (Android/iOS)   │  Portal          │  (Support)           │
└──────────────┬───┴──────────┬───────┴────────┬─────────────┘
               │              │                │
┌──────────────▼──────────────▼────────────────▼──────────────┐
│         API GATEWAY (Kong/AWS API Gateway)                  │
│  TLS 1.3, Rate Limiting, CORS, Security Headers            │
└──────────────┬─────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────┐
│        MICROSERVICES LAYER (Spring Boot)                    │
├──────────────┬──────────────┬──────────────┬───────────────┤
│ Wallet       │ Payment      │ Credit       │ Payroll       │
│ Service      │ Processor    │ Engine       │ Integration   │
├──────────────┼──────────────┼──────────────┼───────────────┤
│ Auth         │ Notification │ Admin        │ Reporting     │
│ Service      │ Service      │ Service      │ Service       │
└──────┬───────┴──────┬───────┴──────┬───────┴────────┬──────┘
       │              │              │                │
┌──────▼──────────────▼──────────────▼────────────────▼──────┐
│          DATA LAYER                                         │
├──────────────────┬────────────────┬───────────────────────┤
│ PostgreSQL       │ Redis Cache    │ Elasticsearch        │
│ (Primary DB)     │ (Hot Data)     │ (Indexing)           │
└──────────────────┴────────────────┴───────────────────────┘
       │
┌──────▼─────────────────────────────────────────────────────┐
│   EXTERNAL INTEGRATIONS                                     │
├──────────────┬────────────────┬────────────────┬───────────┤
│ TIPS         │ Payroll APIs   │ Kafka Queue    │ S3        │
│ Payments     │ (SAP/Oracle)   │ (Async)        │ Storage   │
└──────────────┴────────────────┴────────────────┴───────────┘
```

## Microservices

### 1. Wallet Service (Port 8001)
**Responsibility**: User accounts, balance tracking, credit management

**Database**: wallet_service_db
**Key Tables**:
- users
- wallets
- credit_limits
- transactions
- kyc_documents

**Endpoints**:
```
POST   /api/v1/accounts/register
GET    /api/v1/accounts/{userId}
GET    /api/v1/accounts/{userId}/balance
GET    /api/v1/accounts/{userId}/credit
GET    /api/v1/transactions/{userId}
```

### 2. Payment Processor Service (Port 8002)
**Responsibility**: Route payments through TIPS, handle merchant integrations

**Database**: payment_service_db
**Key Tables**:
- payments
- payment_statuses
- merchants
- payment_reconciliation

**Endpoints**:
```
POST   /api/v1/payments/initiate
POST   /api/v1/payments/{paymentId}/confirm
GET    /api/v1/payments/{paymentId}/status
POST   /api/v1/tips/webhooks/reconcile
```

**Payment States**:
- INITIATED
- PENDING
- PROCESSING
- SUCCESS
- FAILED
- REVERSED

### 3. Credit Engine Service (Port 8003)
**Responsibility**: Calculate limits, manage interest, repayment

**Database**: credit_service_db
**Key Tables**:
- credit_limits
- loans
- interest_accruals
- repayment_schedules

**Credit Calculation**:
```
Available Credit = MIN(0.30 × Net Salary, TZS 1,000,000)
Monthly Interest = (Utilized Amount × 10%) / 12
```

### 4. Payroll Integration Service (Port 8004)
**Responsibility**: Sync with employer systems, manage deductions

**Database**: payroll_service_db
**Integration Methods**:
- Direct API (SAP, Oracle, Lawson)
- CSV Upload
- Excel Upload
- Webhooks

**Sync Schedule**:
- Employee Sync: Weekly (Monday 02:00 UTC+3)
- Salary Sync: Monthly (Last working day 18:00 UTC+3)
- Deduction Sync: Real-time + daily batch
- Reconciliation: Daily (19:00 UTC+3)

### 5. Auth Service (Port 8006)
**Responsibility**: JWT, OAuth2, MFA, session management

**Authentication Flows**:
1. Registration with OTP
2. Login with credentials
3. Biometric login
4. Token refresh

**Token Configuration**:
- Access Token: 15 minutes TTL
- Refresh Token: 7 days TTL (Redis-backed)
- Session Token: 24 hours TTL

### 6. Notification Service (Port 8005)
**Responsibility**: SMS, push, email, WhatsApp notifications

**Notification Types**:
1. Transaction confirmations
2. Account status updates
3. Repayment reminders
4. Security alerts
5. Marketing messages (opt-in)

**Channels**:
- SMS (Twilio)
- Push notifications (Firebase)
- Email (SendGrid)
- WhatsApp (Twilio)

## Data Architecture

### PostgreSQL Schemas

**Wallet Service Schema**
```sql
users
├── id (UUID, PK)
├── mobile_number (VARCHAR, UNIQUE)
├── full_name
├── nida (VARCHAR, UNIQUE, ENCRYPTED)
├── email
├── password_hash
├── status (pending|active|suspended|rejected|closed)
├── created_at
└── updated_at

wallets
├── id (UUID, PK)
├── user_id (FK)
├── balance (DECIMAL)
├── available_credit (DECIMAL)
├── used_credit (DECIMAL)
└── updated_at

credit_limits
├── id (UUID, PK)
├── user_id (FK)
├── net_salary (DECIMAL)
├── approved_limit (DECIMAL)
├── status
├── approved_date
└── updated_at

transactions
├── id (UUID, PK)
├── user_id (FK)
├── type (payment|transfer|airtime|etc)
├── amount (DECIMAL)
├── fee (DECIMAL)
├── status
├── reference_number
├── tips_reference
├── merchant_id (FK)
├── created_at
└── metadata (JSONB)
```

**Credit Service Schema**
```sql
loans
├── id (UUID, PK)
├── user_id (FK)
├── amount_utilized (DECIMAL)
├── interest_rate (DECIMAL)
├── monthly_interest (DECIMAL)
├── status
├── disbursement_date
├── maturity_date
└── outstanding_balance (DECIMAL)

repayment_schedules
├── id (UUID, PK)
├── loan_id (FK)
├── employer_id (FK)
├── deduction_amount (DECIMAL)
├── scheduled_date
├── status
└── created_at

interest_accruals
├── id (UUID, PK)
├── loan_id (FK)
├── month (DATE)
├── principal (DECIMAL)
├── interest_charged (DECIMAL)
└── status
```

**Payroll Service Schema**
```sql
employers
├── id (UUID, PK)
├── name (VARCHAR)
├── registration_number
├── industry
├── employee_count
├── payroll_system
├── status
└── created_at

employees_payroll
├── id (UUID, PK)
├── employer_id (FK)
├── user_id (FK)
├── employee_number (VARCHAR)
├── department
├── designation
├── net_salary (DECIMAL)
├── salary_update_date
└── updated_at

deduction_postings
├── id (UUID, PK)
├── employer_id (FK)
├── employee_id (FK)
├── deduction_amount (DECIMAL)
├── deduction_date
├── status (posted|rejected|reversed)
├── payroll_reference
└── posted_date
```

### Redis Cache Strategy

```yaml
Cache Keys:
  user:{userId}:balance
    TTL: 5 minutes
    Data: Wallet balance
  
  user:{userId}:credit
    TTL: 10 minutes
    Data: Credit limit and utilization
  
  user:{userId}:profile
    TTL: 1 hour
    Data: User profile information
  
  payment:pending:{paymentId}
    TTL: 30 minutes
    Data: Pending payment details
  
  merchant:{merchantId}:details
    TTL: 1 hour
    Data: Merchant information
  
  rate-limit:user:{userId}
    TTL: 1 minute
    Data: Request count for rate limiting
  
  session:{sessionToken}
    TTL: 24 hours
    Data: Active session data
  
  otp:{phoneNumber}
    TTL: 5 minutes
    Data: One-time password
```

## Kafka Topics & Event Streaming

```yaml
Topics:
  wallet.balance.updated
    Partitions: 10
    Replication: 3
    TTL: 7 days
    Key: userId
  
  payment.initiated
    Partitions: 10
    Replication: 3
    TTL: 7 days
    Key: paymentId
  
  payment.completed
    Partitions: 10
    Replication: 3
    TTL: 30 days
    Key: paymentId
  
  salary.updated
    Partitions: 5
    Replication: 3
    TTL: 90 days
    Key: employerId
  
  credit.utilized
    Partitions: 10
    Replication: 3
    TTL: 90 days
    Key: userId
  
  fraud.alert
    Partitions: 3
    Replication: 3
    TTL: 30 days
    Key: userId
  
  repayment.scheduled
    Partitions: 5
    Replication: 3
    TTL: 90 days
    Key: employerId
```

## API Gateway Configuration

```yaml
Kong API Gateway:
  Port: 8000
  
  Rate Limiting:
    Authenticated Users: 100 req/min
    Public Endpoints: 10 req/min
    Payment Endpoints: 5 req/min
  
  Security:
    Protocol: TLS 1.3 only
    CORS: Enabled (mobile app origins)
    SQL Injection: Blocked
    DDoS: AWS Shield
  
  Routes:
    /api/v1/wallet/* → wallet-service:8001
    /api/v1/payments/* → payment-processor:8002
    /api/v1/credit/* → credit-engine:8003
    /api/v1/payroll/* → payroll-integration:8004
    /api/v1/auth/* → auth-service:8006
    /api/v1/notifications/* → notification-service:8005
    /api/v1/admin/* → admin-service:8007
    /api/v1/reports/* → reporting-service:8008
```

## Security Architecture

### Authentication & Authorization

```
Request → API Gateway (TLS Check)
         ↓
  JWT Token Validation
         ↓
  Extract User Claims
         ↓
  Check Roles & Permissions
         ↓
  Route to Service
```

### Data Encryption

**In Transit**:
- TLS 1.3 for all APIs
- Certificate pinning (mobile)
- HSTS header enforcement

**At Rest**:
- AES-256-GCM for sensitive fields:
  - NIDA numbers
  - Account numbers
  - Biometric data
  - OTP codes

**Key Management**:
- Primary: HashiCorp Vault / AWS KMS
- Rotation:
  - Master Key: Annually
  - DEKs: Semi-annually
  - API Keys: Annually
  - DB credentials: Quarterly
  - Certificates: Before expiry

## Scalability & Performance

### Horizontal Scaling
- Stateless microservices
- Kubernetes auto-scaling (min 5, max 50 pods per service)
- Load balancing via Kubernetes Service
- Session storage in Redis (not in-memory)

### Database Scaling
- Read replicas for read-heavy queries
- Sharding by userId for writes
- Connection pooling: HikariCP (max 20 connections)
- Query optimization with proper indexing

### Performance Targets
| Metric | Target | Approach |
|---|---|---|
| API Latency | < 200ms p95 | Caching, CDN, indexing |
| Transaction Time | < 5 seconds | Async processing, queuing |
| Concurrent Users | 100k+ | Load balancing, auto-scaling |
| TPS | 10k+ | Sharding, parallel processing |
| Uptime | 99.95% | Redundancy, auto-failover |

## Disaster Recovery

### Backup Strategy
```yaml
Database Backups:
  Full Backup: Daily (02:00 UTC+3)
  Incremental: Every 6 hours
  Point-in-time Recovery: 30 days
  Geographic Redundancy: 2+ regions
  Backup Testing: Weekly

RTO (Recovery Time Objective): 4 hours
RPO (Recovery Point Objective): 15 minutes
```

### Failover Procedure
```
Level 1: Service Instance Failure
  → Kubernetes auto-restart
  → Recovery: < 1 minute

Level 2: Node Failure
  → Kubernetes reschedule pods
  → Recovery: < 5 minutes

Level 3: Regional Failure
  → DNS failover to secondary
  → Database replication recovery
  → Recovery: < 30 minutes

Level 4: Complete Disaster
  → Restore from backup
  → Rebuild from IaC
  → Recovery: < 4 hours
```

## Deployment Architecture

### Docker & Kubernetes

```yaml
Kubernetes Cluster:
  Version: 1.28+
  Master Nodes: 3 (HA)
  Worker Nodes: Auto-scaling (5-50)
  Namespaces: production, staging, development
  
  Deployment Config:
    Replicas: 3 minimum per service
    Anti-affinity: Spread across nodes
    Resource Limits: CPU and memory enforced
    Health Checks: Liveness + readiness probes
    Update Strategy: Rolling update
```

## Monitoring & Observability

### Prometheus Metrics
```yaml
Application Metrics:
  - http_request_duration_seconds
  - http_request_errors_total
  - jvm_heap_usage_bytes
  - database_connection_pool_usage
  - cache_hit_ratio
  - payment_processing_time_seconds

Business Metrics:
  - transaction_success_rate
  - payment_volume_total
  - active_users_count
  - loan_portfolio_value
  - revenue_total

Infrastructure Metrics:
  - pod_cpu_usage_percent
  - pod_memory_usage_bytes
  - disk_usage_percent
  - network_io_bytes
  - node_health_status
```

### Alerting
```yaml
Alert Thresholds:
  - API Latency > 500ms (p95): WARN
  - Error Rate > 1%: CRITICAL
  - Database Pool > 90%: WARN
  - Memory > 85%: WARN
  - Disk > 80%: WARN
  - Payment Success Rate < 95%: CRITICAL
```

## Compliance & Security Standards

### PCI DSS Level 1
- ✅ Network security
- ✅ Encryption in transit and at rest
- ✅ Access control
- ✅ Logging and monitoring
- ✅ Vulnerability management
- ✅ Security testing

### SOC 2 Type II
- ✅ Security controls
- ✅ Availability controls
- ✅ Processing integrity
- ✅ Confidentiality controls
- ✅ Privacy controls

### Data Protection
- ✅ Tanzania Data Protection Act compliance
- ✅ Data residency in Tanzania
- ✅ User consent management
- ✅ Audit trails for compliance
