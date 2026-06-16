# System Architecture
## Tanzanian Digital Wallet Platform

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                  CLIENT LAYER                               │
├──────────────────┬──────────────────┬──────────────────────┤
│  Flutter Mobile  │  React Admin     │  Web Dashboard       │
│  (Android/iOS)   │  Portal          │  (Support)           │
└──────────┬───────┴──────────┬───────┴────────┬─────────────┘
           │                  │                │
           └──────────────────┴────────────────┤
                                               │
┌──────────────────────────────────────────────▼──────────────┐
│           API GATEWAY (Kong/AWS API Gateway)               │
│  (TLS 1.3, Rate Limiting, CORS, Security Headers)         │
└──────────────────────────────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────┐
│         MICROSERVICES LAYER (Spring Boot)                  │
├───────────────┬───────────────┬───────────────┬────────────┤
│               │               │               │            │
│  Wallet       │  Payment      │  Credit       │  Payroll   │
│  Service      │  Processor    │  Engine       │  Integr.   │
│               │               │               │            │
├───────────────┼───────────────┼───────────────┼────────────┤
│               │               │               │            │
│  Notification │  Auth         │  Admin        │  Reporting │
│  Service      │  Service      │  Service      │  Service   │
│               │               │               │            │
└─────┬─────────┴───────┬───────┴────────┬──────┴────────┬───┘
      │                 │                │               │
      └─────────────────┴────────────────┴───────────────┤
                                                         │
┌─────────────────────────────────────────────────────────▼──┐
│            DATA LAYER & CACHING                           │
├─────────────────────┬──────────────────┬────────────────┤
│                     │                  │                │
│  PostgreSQL         │  Redis Cache     │  Elasticsearch│
│  (Primary DB)       │  (Hot Data)      │  (Indexing)   │
│                     │                  │                │
└─────────────────────┴──────────────────┴────────────────┘
      │
┌─────▼────────────────────────────────────────────────────┐
│      EXTERNAL INTEGRATIONS & MESSAGE QUEUE               │
├──────────────┬──────────────────┬──────────────┬────────┤
│              │                  │              │        │
│   TIPS       │   Payroll APIs   │  Kafka Queue │ S3     │
│  (Payments)  │   (SAP/Oracle)   │  (Async)     │ Storage│
│              │                  │              │        │
│  SMS/Email/  │  Fraud Detection │  Cloud Logs  │        │
│  Push        │  Systems         │              │        │
└──────────────┴──────────────────┴──────────────┴────────┘
       |
       └──► MONITORING & OBSERVABILITY
            (Prometheus, Grafana, ELK Stack)
```

## 2. Microservices Architecture

### 2.1 Wallet Service (Port 8001)

**Responsibility**: User account management, balance tracking, credit management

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

### 2.2 Payment Processor Service (Port 8002)

**Responsibility**: Route payments through TIPS, handle merchant integrations

**Database**: payment_service_db  
**Key Tables**:
- payments
- payment_statuses
- merchants
- payment_reconciliation

**Payment States**: INITIATED → PENDING → PROCESSING → SUCCESS/FAILED/REVERSED

### 2.3 Credit Engine Service (Port 8003)

**Responsibility**: Calculate limits, manage interest, handle repayment

**Database**: credit_service_db  
**Key Tables**:
- credit_limits
- loans
- interest_accruals
- repayment_schedules

**Credit Formula**:
```
Available Credit = MIN(0.30 × Net Salary, TZS 1,000,000)
Monthly Interest = (Utilized Amount × 10%) / 12
```

### 2.4 Payroll Integration Service (Port 8004)

**Responsibility**: Sync with employer payroll systems, manage deductions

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

### 2.5 Auth Service (Port 8006)

**Responsibility**: JWT issuance, OAuth2, session management, MFA

**Authentication Flows**:
1. Registration with OTP
2. Login with credentials
3. Biometric login
4. Token refresh

**Token Configuration**:
- Access Token: 15 minutes TTL
- Refresh Token: 7 days TTL (Redis-backed)
- Session Token: 24 hours TTL

### 2.6 Notification Service (Port 8005)

**Responsibility**: SMS, push, email, WhatsApp notifications

**Notification Types**:
1. Transaction confirmations
2. Account status updates
3. Repayment reminders
4. Security alerts

**Channels**:
- SMS (Twilio)
- Push notifications (Firebase)
- Email (SendGrid)
- WhatsApp (Twilio)

## 3. Data Architecture

### PostgreSQL Schemas

**Wallet Service**
```sql
users (id, mobile_number, full_name, nida, email, status, created_at)
wallets (id, user_id, balance, available_credit, used_credit)
credit_limits (id, user_id, net_salary, approved_limit)
transactions (id, user_id, type, amount, fee, status, merchant_id)
```

**Credit Service**
```sql
loans (id, user_id, amount_utilized, interest_rate, status, outstanding_balance)
repayment_schedules (id, loan_id, employer_id, deduction_amount, status)
interest_accruals (id, loan_id, month, principal, interest_charged)
```

**Payroll Service**
```sql
employers (id, name, registration_number, payroll_system, status)
employees_payroll (id, employer_id, user_id, employee_number, net_salary)
deduction_postings (id, employer_id, employee_id, deduction_amount, status)
```

### Redis Cache Strategy

```yaml
Cache Keys:
  user:{userId}:balance              # TTL: 5 minutes
  user:{userId}:credit               # TTL: 10 minutes
  user:{userId}:profile              # TTL: 1 hour
  payment:pending:{paymentId}        # TTL: 30 minutes
  merchant:{merchantId}:details      # TTL: 1 hour
  rate-limit:user:{userId}          # TTL: 1 minute
  session:{sessionToken}             # TTL: 24 hours
  otp:{phoneNumber}                  # TTL: 5 minutes
```

## 4. API Architecture

**API Version**: v1  
**Format**: REST + JSON  
**Authentication**: JWT Bearer Token  
**Rate Limiting**: Per user, per endpoint

### Response Format

```json
{
  "status": "success|error",
  "code": 200,
  "message": "Operation completed successfully",
  "data": {},
  "timestamp": "2026-06-15T14:30:00Z",
  "requestId": "req-12345-67890"
}
```

### API Gateway Configuration

```yaml
Kong API Gateway:
  Rate Limiting:
    Authenticated: 100 req/min
    Public: 10 req/min
    Payment: 5 req/min
  
  Security:
    TLS 1.3 enforcement
    CORS policy
    SQL injection prevention
    DDoS protection (AWS Shield)
  
  Routes:
    /api/v1/wallet/* → wallet-service:8001
    /api/v1/payments/* → payment-processor:8002
    /api/v1/credit/* → credit-engine:8003
    /api/v1/payroll/* → payroll-integration:8004
    /api/v1/auth/* → auth-service:8006
```

## 5. Message Queue Architecture

**Kafka Topics**:

```yaml
wallet.balance.updated
  Partitions: 10, Replication: 3, TTL: 7 days
  Key: userId

payment.initiated
  Partitions: 10, Replication: 3, TTL: 7 days
  Key: paymentId

payment.completed
  Partitions: 10, Replication: 3, TTL: 30 days
  Key: paymentId

salary.updated
  Partitions: 5, Replication: 3, TTL: 90 days
  Key: employerId

credit.utilized
  Partitions: 10, Replication: 3, TTL: 90 days
  Key: userId

fraud.alert
  Partitions: 3, Replication: 3, TTL: 30 days
  Key: userId
```

## 6. Security Architecture

### Authentication & Authorization

```
Request → API Gateway (TLS)
  ↓
JWT Validation
  ↓
Extract Claims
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
- Rotation Policy:
  - Master Key: Annually
  - DEKs: Semi-annually
  - API Keys: Annually
  - DB credentials: Quarterly
  - Certificates: Before expiry

## 7. Scalability & Performance

### Horizontal Scaling
- Stateless microservices
- Kubernetes auto-scaling (5-50 pods)
- Load balancing across instances
- Session storage in Redis

### Database Scaling
- Read replicas for queries
- Sharding by userId
- Connection pooling (HikariCP)
- Proper indexing

### Performance Targets
| Metric | Target |
|---|---|
| API Latency (p95) | < 200ms |
| Transaction Time | < 5 seconds |
| Concurrent Users | 100k+ |
| TPS | 10k+ |
| Uptime | 99.95% |

## 8. Disaster Recovery & Business Continuity

### Backup Strategy
```yaml
Database Backups:
  Full: Daily (02:00 UTC+3)
  Incremental: Every 6 hours
  Point-in-time: 30 days
  Geographic Redundancy: 2+ regions
  Testing: Weekly

RTO: 4 hours
RPO: 15 minutes
```

### Failover Procedure
```
Level 1: Service Failure → Kubernetes restart (< 1 min)
Level 2: Node Failure → Pod reschedule (< 5 min)
Level 3: Regional Failure → DNS failover (< 30 min)
Level 4: Complete Disaster → Restore from backup (< 4 hours)
```

## 9. Deployment Architecture

### Kubernetes
```yaml
Version: 1.28+
Master Nodes: 3 (HA)
Worker Nodes: Auto-scaling (5-50)
Namespaces: production, staging, development

Deployment:
  Replicas: 3 minimum
  Anti-affinity: Spread across nodes
  Resource Limits: CPU and memory enforced
  Health Checks: Liveness + readiness probes
  Strategy: Rolling update
```

## 10. Monitoring & Observability

### Prometheus Metrics
```yaml
Application:
  - http_request_duration_seconds
  - http_request_errors_total
  - jvm_heap_usage_bytes
  - database_connection_pool_usage

Business:
  - transaction_success_rate
  - payment_volume_total
  - active_users_count
  - revenue_total

Infrastructure:
  - pod_cpu_usage_percent
  - pod_memory_usage_bytes
  - disk_usage_percent
  - node_health_status
```

### Alert Thresholds
```yaml
- API Latency > 500ms (p95): WARN
- Error Rate > 1%: CRITICAL
- DB Pool > 90%: WARN
- Memory > 85%: WARN
- Payment Success Rate < 95%: CRITICAL
```

## 11. Compliance & Security Standards

### PCI DSS Level 1
✅ Network security  
✅ Encryption in transit and at rest  
✅ Access control  
✅ Logging and monitoring  
✅ Vulnerability management  
✅ Security testing

### SOC 2 Type II
✅ Security controls  
✅ Availability controls  
✅ Processing integrity  
✅ Confidentiality controls  
✅ Privacy controls

### Data Protection
✅ Tanzania Data Protection Act compliance  
✅ Data residency in Tanzania  
✅ User consent management  
✅ Audit trails for compliance
