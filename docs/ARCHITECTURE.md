# System Architecture
## Tanzanian Digital Wallet Platform

**Version**: 1.0  
**Last Updated**: June 2026

---

## 1. Architecture Overview

### 1.1 High-Level System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├──────────────────────┬──────────────────────┬──────────────────┤
│   Flutter Mobile     │   React Admin Portal │  Web Dashboard   │
│   (Android/iOS)      │   (Employer/Super)   │  (Support)       │
└──────────────┬───────┴──────────┬───────────┴────────┬─────────┘
               │                  │                    │
               └──────────────────┴────────────────────┤
                                                       │
┌──────────────────────────────────────────────────────▼──────────┐
│              API GATEWAY & LOAD BALANCER                        │
│  (Kong/AWS API Gateway, SSL/TLS Termination, Rate Limiting)    │
└──────────────────────────────────────────────────────┬──────────┘
               │
┌──────────────▼──────────────────────────────────────────────────┐
│                 MICROSERVICES LAYER (Spring Boot)               │
├───────────────┬───────────────┬───────────────┬────────────────┤
│               │               │               │                │
│  Wallet       │  Payment      │  Credit       │  Payroll       │
│  Service      │  Processor    │  Engine       │  Integration   │
│               │               │               │                │
├───────────────┼───────────────┼───────────────┼────────────────┤
│               │               │               │                │
│  Notification │  Auth         │  Admin        │  Reporting     │
│  Service      │  Service      │  Service      │  Service       │
│               │               │               │                │
└─────┬─────────┴───────┬───────┴────────┬──────┴────────┬───────┘
      │                 │                │               │
      └─────────────────┴────────────────┴───────────────┤
                                                         │
┌─────────────────────────────────────────────────────────▼──────┐
│                 DATA LAYER & CACHING                           │
├─────────────────────┬──────────────────┬────────────────────┤
│                     │                  │                    │
│  PostgreSQL         │  Redis Cache     │  Elasticsearch    │
│  (Primary DB)       │  (Hot Data)      │  (Indexing)       │
│                     │                  │                    │
└─────────────────────┴──────────────────┴────────────────────┘
      │
┌─────▼────────────────────────────────────────────────────────┐
│          EXTERNAL INTEGRATIONS & MESSAGE QUEUE               │
├──────────────┬──────────────────┬──────────────────────┬────┤
│              │                  │                      │    │
│   TIPS       │   Payroll APIs   │  Kafka Message      │ S3 │
│  (Payments)  │   (SAP/Oracle)   │  Queue (Async)      │    │
│              │                  │                      │    │
│   SMS/Email/ │  Fraud Detection │  Cloud Storage      │    │
│   Push       │  Systems         │  (Backups/Logs)     │    │
└──────────────┴──────────────────┴──────────────────────┴────┘

│
└──► MONITORING & OBSERVABILITY
     (Prometheus, Grafana, ELK Stack)
```

### 1.2 Architecture Principles

1. **Microservices**: Independent, loosely coupled services
2. **Scalability**: Horizontal scaling for each service
3. **Resilience**: Circuit breakers, retries, timeouts
4. **Security**: Zero-trust, encryption, RBAC
5. **Observability**: Comprehensive logging, metrics, tracing
6. **Data Consistency**: Event-driven eventual consistency
7. **Cost Efficiency**: Auto-scaling, efficient resource usage

---

## 2. Services Architecture

### 2.1 Core Services

#### 2.1.1 Wallet Service
**Responsibility**: User account management, balance tracking, credit management

```yaml
Service: wallet-service
Port: 8001
Database: PostgreSQL (wallet_service_db)
Cache: Redis
Key Endpoints:
  POST   /api/v1/accounts/register
  GET    /api/v1/accounts/{userId}
  GET    /api/v1/accounts/{userId}/balance
  GET    /api/v1/accounts/{userId}/credit
  PUT    /api/v1/accounts/{userId}/profile
  POST   /api/v1/accounts/{userId}/kyc
  GET    /api/v1/transactions/{userId}

Key Features:
  - User registration & onboarding
  - Balance management
  - Credit limit calculation
  - KYC workflow
  - Account status management
  - Transaction history

Dependencies:
  - Auth Service (JWT validation)
  - Payment Processor (transaction updates)
  - Credit Engine (limit calculations)
  - Notification Service (status updates)

Scaling:
  - Stateless design (no server affinity)
  - Horizontal scaling via Kubernetes
  - Database connection pooling (HikariCP)
```

**Database Tables**:
- `users` - User accounts
- `wallets` - Wallet balances
- `credit_limits` - User credit allocations
- `transactions` - Transaction history
- `kyc_documents` - KYC verification records

---

#### 2.1.2 Payment Processor Service
**Responsibility**: Route payments through TIPS, handle merchant integrations

```yaml
Service: payment-processor
Port: 8002
Database: PostgreSQL (payment_service_db)
Cache: Redis
Message Queue: Kafka

Key Endpoints:
  POST   /api/v1/payments/initiate
  POST   /api/v1/payments/{paymentId}/confirm
  GET    /api/v1/payments/{paymentId}/status
  POST   /api/v1/tips/webhooks/reconcile
  GET    /api/v1/merchants

Key Features:
  - Payment routing (TIPS)
  - Merchant integration
  - Payment status tracking
  - Reconciliation
  - Receipt generation
  - Multi-channel support

Processing Flow:
  1. Validate payment request
  2. Check wallet balance/credit
  3. Hold amount in transit
  4. Route to TIPS
  5. Receive TIPS confirmation
  6. Update wallet balance
  7. Generate receipt
  8. Send notification

Payment States:
  - INITIATED
  - PENDING
  - PROCESSING
  - SUCCESS
  - FAILED
  - REVERSED

Dependencies:
  - Wallet Service (balance check)
  - Auth Service (authentication)
  - Notification Service (receipts, notifications)
  - TIPS Integration (external)
```

**Database Tables**:
- `payments` - Payment records
- `payment_statuses` - Status history
- `merchants` - Merchant information
- `payment_reconciliation` - TIPS reconciliation

---

#### 2.1.3 Credit Engine Service
**Responsibility**: Calculate and manage credit limits, interest, repayment

```yaml
Service: credit-engine
Port: 8003
Database: PostgreSQL (credit_service_db)
Cache: Redis

Key Endpoints:
  POST   /api/v1/credit/calculate-limit
  GET    /api/v1/credit/limits/{userId}
  POST   /api/v1/credit/request
  GET    /api/v1/credit/interest/{userId}
  POST   /api/v1/credit/repay
  GET    /api/v1/credit/repayment-schedule/{userId}

Key Features:
  - Credit limit calculation
  - Interest calculation (simple interest)
  - Repayment scheduling
  - Loan tracking
  - Delinquency management
  - Auto-deduction setup

Interest Model:
  Monthly Interest = (Utilized Amount × Annual Rate) / 12
  Annual Rate = 10%
  
  Example:
  If user utilizes TZS 50,000 from TZS 300,000 limit:
    Monthly Interest = (50,000 × 0.10) / 12 = TZS 417
    Annual Interest = TZS 5,000

Credit Lifecycle:
  1. Salary Updated → Recalculate Limit
  2. User Requests Credit → Auto-approve within limit
  3. User Uses Credit → Deduct from available
  4. Monthly Payday → Auto-deduct outstanding balance
  5. Full Repayment → Reset available credit

Dependencies:
  - Payroll Integration Service (salary data)
  - Wallet Service (transaction data)
  - Notification Service (repayment reminders)
```

**Database Tables**:
- `credit_limits` - Credit allocations
- `loans` - Loan records
- `interest_accruals` - Monthly interest
- `repayment_schedules` - Auto-repayment terms

---

#### 2.1.4 Payroll Integration Service
**Responsibility**: Sync with employer payroll systems, manage deductions

```yaml
Service: payroll-integration
Port: 8004
Database: PostgreSQL (payroll_service_db)
Cache: Redis
Message Queue: Kafka

Key Endpoints:
  POST   /api/v1/employers/register
  GET    /api/v1/employers/{employerId}
  POST   /api/v1/payroll/sync/employees
  POST   /api/v1/payroll/sync/salaries
  POST   /api/v1/payroll/deductions/post
  GET    /api/v1/payroll/deductions/reconcile
  POST   /api/v1/payroll/webhooks/salary-update

Integration Methods:
  1. Direct API Integration
     - SAP Payroll API
     - Oracle Payroll API
     - Custom REST APIs
  
  2. File Import
     - CSV upload
     - Excel upload
     - SFTP automated
  
  3. Event Webhooks
     - Salary update events
     - Employee addition/removal

Sync Schedule:
  - Employee Sync: Weekly (Monday 02:00 UTC+3)
  - Salary Sync: Monthly (Last working day 18:00 UTC+3)
  - Deduction Sync: Real-time + daily batch
  - Reconciliation: Daily (19:00 UTC+3)

Data Mappings:
  Employee Fields:
    - Employee ID (employer system)
    - Full Name
    - Mobile Number
    - Email
    - Department
    - Designation
    - Hire Date
  
  Salary Fields:
    - Employee ID
    - Basic Salary
    - Allowances
    - Deductions
    - Net Salary
    - Pay Period
    - Currency

Dependencies:
  - Employer Admin Service (employer setup)
  - Credit Engine (deduction calculations)
  - Wallet Service (balance updates)
  - Notification Service (sync confirmations)
```

**Database Tables**:
- `employers` - Employer organizations
- `employer_integrations` - Integration configurations
- `employees_payroll` - Employee payroll data
- `salary_sync_logs` - Sync history
- `deduction_postings` - Posted deductions

---

#### 2.1.5 Notification Service
**Responsibility**: Send SMS, push, email, WhatsApp notifications

```yaml
Service: notification-service
Port: 8005
Message Queue: Kafka
External Services:
  - Twilio (SMS, WhatsApp)
  - Firebase Cloud Messaging (Push)
  - SendGrid (Email)
  - Mailgun (Transactional Email)

Key Endpoints:
  POST   /api/v1/notifications/send
  GET    /api/v1/notifications/history/{userId}
  POST   /api/v1/notifications/preferences

Notification Types:

1. Transaction Notifications
   - Payment successful
   - Payment failed
   - Receipt available
   - Balance updated
   - Charge deducted

2. Account Notifications
   - Account approved
   - Credit limit increased
   - Password changed
   - Login alert
   - Security alert

3. Loan Notifications
   - Interest accrual notice
   - Repayment reminder (7 days before)
   - Payment due notice
   - Auto-deduction confirmation
   - Delinquency notice

4. Admin Notifications
   - Employee registration
   - KYC pending
   - High-value transaction
   - Fraud alert

Channel Priority:
  Critical: SMS + Push + Email
  Important: SMS + Push
  Informational: Push + Email
  Marketing: Email only (opt-in)

Dependencies:
  - Wallet Service (transaction data)
  - Credit Engine (loan data)
  - Auth Service (user preferences)
```

---

#### 2.1.6 Authentication Service
**Responsibility**: JWT issuance, OAuth2, session management, MFA

```yaml
Service: auth-service
Port: 8006
Database: PostgreSQL (auth_service_db)
Cache: Redis (sessions, tokens)

Key Endpoints:
  POST   /api/v1/auth/register
  POST   /api/v1/auth/login
  POST   /api/v1/auth/logout
  POST   /api/v1/auth/refresh-token
  POST   /api/v1/auth/otp/send
  POST   /api/v1/auth/otp/verify
  POST   /api/v1/auth/mfa/setup
  POST   /api/v1/auth/mfa/verify
  POST   /api/v1/auth/biometric/register
  POST   /api/v1/auth/biometric/verify

Authentication Flows:

1. Initial Registration
   Request:
     - Mobile number
     - Password
     - Accept terms
   
   Process:
     - Generate OTP
     - Send via SMS
     - User verifies OTP
     - Account created
     - Welcome email sent
     - JWT issued

2. Login with Credentials
   Request:
     - Mobile number or Email
     - Password
   
   Process:
     - Validate credentials
     - Check MFA enabled
     - If MFA: Send OTP
     - Issue JWT + Refresh Token

3. Biometric Login
   Request:
     - Biometric data (fingerprint/face)
   
   Process:
     - Validate against stored biometric
     - Issue JWT
     - Log login event

Token Management:
  Access Token:
    - TTL: 15 minutes
    - Type: JWT
    - Contains: user_id, roles, permissions
  
  Refresh Token:
    - TTL: 7 days
    - Stored in Redis
    - Rotated on each use
  
  Session Token:
    - TTL: 24 hours
    - Redis-backed
    - Device-specific

MFA Support:
  - SMS OTP
  - Email OTP
  - Authenticator App (TOTP)
  - Biometric (secondary)

Dependencies:
  - Notification Service (OTP delivery)
  - Wallet Service (user data)
  - Audit Service (login logs)
```

**Database Tables**:
- `auth_users` - User credentials
- `sessions` - Active sessions
- `mfa_settings` - MFA configurations
- `biometric_data` - Biometric records
- `login_history` - Login audit trail

---

### 2.2 Supporting Services

#### 2.2.1 Admin Service
- Employer management
- KYC verification
- User approvals
- Risk management
- Compliance reporting

#### 2.2.2 Reporting Service
- Transaction analytics
- Loan portfolio reports
- Revenue reports
- User analytics
- Fraud reports

#### 2.2.3 Fraud Detection Service
- Real-time anomaly detection
- ML-based fraud scoring
- Transaction monitoring
- Device fingerprinting
- Velocity checks

---

## 3. Data Architecture

### 3.1 Database Schema Overview

```
┌─────────────────────────────────────────────────────────┐
│              PRIMARY DATABASE: PostgreSQL                │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  WALLET SERVICE SCHEMA                                  │
│  ├── users                                              │
│  ├── wallets                                            │
│  ├── transactions                                       │
│  ├── kyc_documents                                      │
│  └── audit_logs                                         │
│                                                          │
│  PAYMENT SERVICE SCHEMA                                 │
│  ├── payments                                           │
│  ├── payment_statuses                                   │
│  ├── merchants                                          │
│  ├── merchant_categories                                │
│  └── payment_reconciliation                             │
│                                                          │
│  CREDIT SERVICE SCHEMA                                  │
│  ├── credit_limits                                      │
│  ├── loans                                              │
│  ├── interest_accruals                                  │
│  ├── repayment_schedules                                │
│  └── delinquency_records                                │
│                                                          │
│  PAYROLL SERVICE SCHEMA                                 │
│  ├── employers                                          │
│  ├── employer_integrations                              │
│  ├── employees_payroll                                  │
│  ├── salary_sync_logs                                   │
│  └── deduction_postings                                 │
│                                                          │
│  AUTH SERVICE SCHEMA                                    │
│  ├── auth_users                                         │
│  ├── mfa_settings                                       │
│  ├── biometric_data                                     │
│  └── login_history                                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Caching Strategy (Redis)

```
Redis Key Patterns:

user:{userId}:balance
  - User wallet balance
  - TTL: 5 minutes

user:{userId}:credit
  - User credit limit and utilization
  - TTL: 10 minutes

user:{userId}:profile
  - User profile data
  - TTL: 1 hour

payment:pending:{paymentId}
  - Pending payment details
  - TTL: 30 minutes

merchant:{merchantId}:details
  - Merchant information
  - TTL: 1 hour

rate-limit:user:{userId}
  - Request count for rate limiting
  - TTL: 1 minute

session:{sessionToken}
  - Active user session
  - TTL: 24 hours

otp:{phoneNumber}
  - One-time password
  - TTL: 5 minutes
```

---

## 4. API Architecture

### 4.1 API Design

**API Version**: v1
**Format**: REST + JSON
**Authentication**: JWT Bearer Token
**Rate Limiting**: Per user, per endpoint

### 4.2 API Gateway Configuration

```yaml
Kong API Gateway:
  Rate Limiting:
    - Authenticated users: 100 req/min
    - Public endpoints: 10 req/min
    - Payment endpoints: 5 req/min
  
  Security:
    - TLS 1.3 enforcement
    - CORS policy
    - SQL injection prevention
    - DDoS protection
  
  Routing:
    - /api/v1/wallet/* → wallet-service:8001
    - /api/v1/payments/* → payment-processor:8002
    - /api/v1/credit/* → credit-engine:8003
    - /api/v1/payroll/* → payroll-integration:8004
    - /api/v1/auth/* → auth-service:8006
    - /api/v1/admin/* → admin-service:8007
    - /api/v1/reports/* → reporting-service:8008
```

### 4.3 Response Format

```json
{
  "status": "success|error",
  "code": 200,
  "message": "Operation completed successfully",
  "data": {
    // Response payload
  },
  "timestamp": "2026-06-15T14:30:00Z",
  "requestId": "req-12345-67890"
}
```

---

## 5. Message Queue Architecture

### 5.1 Kafka Topics

```yaml
Topics:

wallet.balance.updated
  - Published by: Payment Processor
  - Consumed by: Wallet Service, Notification Service, Reporting Service
  - Partition key: userId
  - Retention: 7 days

payment.initiated
  - Published by: Payment Processor
  - Consumed by: Wallet Service, Notification Service, Fraud Detection
  - Partition key: paymentId

payment.completed
  - Published by: Payment Processor
  - Consumed by: Wallet Service, Notification Service, Credit Engine
  - Partition key: paymentId

salary.updated
  - Published by: Payroll Integration
  - Consumed by: Credit Engine, Notification Service
  - Partition key: employerId

credit.utilized
  - Published by: Credit Engine
  - Consumed by: Wallet Service, Reporting Service
  - Partition key: userId

fraud.alert
  - Published by: Fraud Detection Service
  - Consumed by: Admin Service, Notification Service
  - Partition key: userId

repayment.scheduled
  - Published by: Credit Engine
  - Consumed by: Payroll Integration, Notification Service
  - Partition key: employerId

Configuration:
  Replication factor: 3
  Partitions: Based on expected throughput
  Batch size: 1MB
  Compression: Snappy
```

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

```
┌─────────────────────────────────────────┐
│      User Request (Mobile App)          │
└────────────────────┬────────────────────┘
                     │
                     ▼
          ┌──────────────────────┐
          │ API Gateway (Kong)   │
          │ TLS 1.3 Termination  │
          └──────────┬───────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │ Authentication Check   │
        │ (Bearer Token)         │
        └────────────┬───────────┘
                     │
         ┌───────────▼───────────┐
         │ Token Valid?          │
         ├───────────┬───────────┤
         │ NO        │ YES       │
         ▼           ▼
      401       ┌─────────────┐
              │ Extract User │
              │ Claims       │
              └──────┬───────┘
                     │
                     ▼
              ┌─────────────────┐
              │ Check Roles &   │
              │ Permissions     │
              └──────┬──────────┘
                     │
        ┌────────────▼────────────┐
        │ Authorized?             │
        ├────────────┬────────────┤
        │ NO         │ YES        │
        ▼            ▼
       403      ┌──────────┐
              │ Process  │
              │ Request  │
              └──────────┘
```

### 6.2 Data Encryption

**In Transit**:
- TLS 1.3 for all API communications
- Certificate pinning for mobile app
- HSTS header enforcement

**At Rest**:
- AES-256-GCM for sensitive fields
- Field-level encryption for:
  - NIDA numbers
  - Account numbers
  - Biometric data
  - OTP codes
- Key management: AWS KMS / HashiCorp Vault

**Database Encryption**:
- PostgreSQL: pgcrypto extension
- Column-level encryption
- Transparent data encryption (TDE)

### 6.3 Key Management

```
┌─────────────────────────────────────┐
│      HashiCorp Vault / AWS KMS      │
├─────────────────────────────────────┤
│                                     │
│ Encryption Keys:                    │
│ ├── Master Key (highly protected)   │
│ ├── Data Encryption Keys (DEKs)     │
│ ├── API Keys (external services)    │
│ ├── JWT Secret Keys                 │
│ ├── Database credentials            │
│ └── SSL/TLS certificates            │
│                                     │
│ Rotation Policy:                    │
│ ├── Master Key: Annually            │
│ ├── DEKs: Semi-annually             │
│ ├── API Keys: Annually              │
│ ├── Database credentials: Quarterly  │
│ └── Certificates: Before expiry     │
│                                     │
└─────────────────────────────────────┘
```

---

## 7. Scalability & Performance

### 7.1 Scaling Strategy

**Horizontal Scaling**:
- Stateless microservices
- Kubernetes auto-scaling
- Load balancing across instances
- Session storage in Redis (not in-memory)

**Database Scaling**:
- Read replicas for read-heavy queries
- Sharding by userId for write operations
- Connection pooling (HikariCP)
- Query optimization and indexing

**Cache Layer**:
- Redis cluster for high availability
- Cache-aside pattern
- TTL-based eviction

### 7.2 Performance Targets

| Metric | Target | Approach |
|---|---|---|
| API Latency | < 200ms p95 | Caching, indexing, CDN |
| Payment Processing | < 5 seconds | Async processing, queuing |
| Concurrent Users | 100k+ | Load balancing, auto-scaling |
| TPS | 10k+ | Sharding, parallel processing |
| Uptime | 99.95% | Redundancy, failover |

---

## 8. Disaster Recovery & Business Continuity

### 8.1 Backup Strategy

```yaml
Database Backups:
  Full Backup: Daily (02:00 UTC+3)
  Incremental: Every 6 hours
  Point-in-time Recovery: 30 days
  Geographic Redundancy: 2+ regions
  Backup Testing: Weekly restore tests

Storage Backups:
  S3 Bucket Replication: Cross-region
  Versioning: Enabled (30 days retention)
  Lifecycle Policies: Archive to Glacier after 90 days
  Encryption: AES-256 server-side

Configuration Backups:
  Git Repository: All code changes tracked
  Infrastructure as Code: Terraform states backed up
  Secrets: Vault backup and replication
```

### 8.2 Disaster Recovery Plan

```
RTO (Recovery Time Objective): 4 hours
RPO (Recovery Point Objective): 15 minutes

Failover Procedure:

Level 1: Service Instance Failure
  - Kubernetes auto-restarts failed pods
  - Time to recovery: < 1 minute

Level 2: Node Failure
  - Kubernetes reschedules pods to healthy nodes
  - Time to recovery: < 5 minutes

Level 3: Regional Failure
  - DNS failover to secondary region
  - Database replication lag recovery
  - Time to recovery: < 30 minutes

Level 4: Complete Disaster
  - Restore from most recent backup
  - Rebuild infrastructure from IaC
  - Time to recovery: < 4 hours
```

---

## 9. Deployment Architecture

### 9.1 Container & Orchestration

```yaml
Docker:
  - Multi-stage builds for smaller images
  - Base image: openjdk:17-jdk-slim
  - Image scanning: Trivy
  - Registry: Docker Hub / ECR

Kubernetes:
  Version: 1.28+
  Cluster Setup:
    - Master nodes: 3 (high availability)
    - Worker nodes: Auto-scaling (min 5, max 50)
    - Namespace: production, staging, development
    - Network policy: Strict RBAC

  Deployments:
    - Service: 3 replicas minimum
    - Pod anti-affinity: Spread across nodes
    - Resource limits: CPU and memory defined
    - Health checks: Liveness and readiness probes

  Service Mesh:
    - Istio for advanced traffic management
    - Circuit breakers
    - Retry policies
    - Rate limiting
```

### 9.2 Deployment Pipeline

```
Git Push to Main Branch
    ↓
GitHub Actions Trigger
    ├── Run Tests
    ├── Build Docker Image
    ├── Push to Registry
    ├── Security Scan (Trivy, OWASP)
    └── Approval Required (for production)
    ↓
Deploy to Kubernetes
    ├── Pull image
    ├── Create pods
    ├── Health checks pass
    ├── Smoke tests
    └── Mark as healthy
    ↓
Update Production
    ├── DNS switch (canary deployment)
    ├── Monitor metrics
    ├── Gradual traffic increase
    └── Rollback if needed
```

---

## 10. Monitoring & Observability

### 10.1 Monitoring Stack

```
┌─────────────────────────────────────┐
│ Application Metrics (Prometheus)    │
├─────────────────────────────────────┤
│ - Request rate/latency              │
│ - Error rates                       │
│ - JVM metrics (heap, GC)            │
│ - Database connection pool          │
│ - Cache hit rates                   │
│ - Payment processing times          │
└──────────────┬──────────────────────┘
               │
               ▼
        ┌──────────────┐
        │ Grafana      │
        │ Dashboards   │
        └──────────────┘
               │
               ▼
        ┌──────────────┐
        │ Alerting     │
        │ (PagerDuty)  │
        └──────────────┘

Log Aggregation (ELK Stack):
  Elasticsearch: Centralized log storage
  Logstash: Log processing and enrichment
  Kibana: Visualization and analysis
  
  Log Sources:
    - Application logs
    - API gateway logs
    - Database logs
    - Container logs

Distributed Tracing (Jaeger):
  - End-to-end request tracing
  - Service dependency mapping
  - Performance analysis
  - Error debugging
```

### 10.2 Key Metrics

```
Application Metrics:
  - API Response Time (p50, p95, p99)
  - Error Rate (5xx, 4xx)
  - Throughput (requests/second)
  - Active Connections
  - Database Query Time
  - Cache Hit Ratio

Business Metrics:
  - Transaction Success Rate
  - Payment Processing Time
  - User Registration Rate
  - Active Users
  - Transaction Volume
  - Revenue

Infrastructure Metrics:
  - CPU Usage
  - Memory Usage
  - Disk Usage
  - Network I/O
  - Pod Count
  - Node Health

Alert Thresholds:
  - API latency > 500ms (p95)
  - Error rate > 1%
  - Database connection pool > 90% utilized
  - Memory usage > 85%
  - Disk usage > 80%
  - Payment success rate < 95%
```

---

## 11. Compliance & Security Standards

### 11.1 Compliance Requirements

```
PCI DSS Level 1:
  - Requirement 1: Network security
  - Requirement 2: Default security parameters
  - Requirement 3: Data protection
  - Requirement 4: Encryption in transit
  - Requirement 5: Malware protection
  - Requirement 6: Development practices
  - Requirement 7: Access control
  - Requirement 8: User identification
  - Requirement 9: Physical access
  - Requirement 10: Logging and monitoring
  - Requirement 11: Security testing
  - Requirement 12: Security policy

SOC 2 Type II:
  - Security controls
  - Availability controls
  - Processing integrity
  - Confidentiality controls
  - Privacy controls

Data Protection:
  - Tanzania Data Protection Act compliance
  - GDPR-like requirements
  - Data residency in Tanzania
  - User consent management
  - Right to be forgotten
```

---

**End of Architecture Document**
