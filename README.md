# Tanzanian Digital Wallet Platform

A production-ready, salary-based digital payment wallet designed for Tanzania with complete micro-credit capabilities and TIPS integration.

## 🎯 Vision

Build a responsible digital payment wallet that:
- Eliminates cash transactions for everyday payments
- Provides salary-based micro-credit to employees
- Integrates seamlessly with payroll systems
- Routes all payments through Tanzania Instant Payment System (TIPS)
- Scales to support 1M+ users

## ✨ Key Features

### 1. User Registration & Onboarding
- Self-registration via mobile number
- NIDA verification
- Employer verification
- Auto-generated credit limits
- Multi-step approval workflow

### 2. Salary-Based Credit Engine
- Credit limit: 30% of net salary (max TZS 1,000,000)
- 10% annual interest on utilized amount only
- Automatic monthly payroll deduction
- Real-time credit availability display

### 3. Payment Module (TIPS-based)
- **Utility Bills**: TANESCO LUKU, Water, DSTV, Azam, Internet
- **Government Payments**: TRA, NIDA, Licenses, Passports
- **Merchant Payments**: TIPS QR codes, Till payments
- **Transfers**: Bank accounts, wallet-to-wallet
- **Airtime**: Vodacom, Airtel, Tigo, Halotel

### 4. Transaction Management
- TZS 50 per transaction fee
- Digital receipt generation
- Multi-format sharing (PDF, image, WhatsApp, email)
- Complete transaction history

### 5. Payroll Integration
- SAP, Oracle, Lawson, Epicor support
- Government payroll integration
- CSV/Excel imports
- Automatic salary synchronization
- Loan recovery automation

### 6. Security & Compliance
- JWT + OAuth2 authentication
- AES-256 encryption
- PCI DSS compliance
- Biometric login support
- Real-time fraud monitoring

## 📁 Project Structure

```
tanzanian-digital-wallet/
├── docs/                          # Documentation
├── backend/                       # Microservices (Spring Boot)
├── mobile/                        # Flutter app
├── admin-portal/                  # React dashboard
├── database/                      # PostgreSQL schemas
├── infrastructure/                # Docker, K8s, Terraform
└── README.md
```

## 🛠 Technology Stack

- **Backend**: Java Spring Boot 3.x, PostgreSQL, Redis, Kafka
- **Mobile**: Flutter 3.x with Riverpod
- **Admin**: React 18+ with Redux
- **Infrastructure**: Docker, Kubernetes, Terraform
- **Monitoring**: Prometheus + Grafana

## 🚀 Quick Start

```bash
git clone https://github.com/951961/tanzanian-digital-wallet.git
cd tanzanian-digital-wallet
docker-compose up
```

## 📚 Documentation

- [Product Requirements Document](docs/PRD.md)
- [System Architecture](docs/ARCHITECTURE.md)
- [API Specifications](docs/API_SPEC.md)
- [Database Design](docs/DATABASE_DESIGN.md)
