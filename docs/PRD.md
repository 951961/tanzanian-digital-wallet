# Product Requirements Document (PRD)
## Tanzanian Digital Wallet Platform

**Version**: 1.0  
**Date**: June 2026  
**Status**: Active Development

## Executive Summary

The Tanzanian Digital Wallet is a **salary-based micro-credit payment platform** designed to eliminate cash transactions for everyday payments while providing responsible short-term credit to employees.

### Key Differentiators
- **Salary-based credit**: 30% of net salary, maximum TZS 1,000,000
- **Zero cash withdrawals**: Strictly a payment wallet
- **TIPS-integrated**: All payments route through national infrastructure  
- **Employer-approved**: Enterprise-grade KYC and approval workflows
- **Micro-credit friendly**: Responsible lending with automatic payroll deductions

## Target Market

**Primary Users**: Formal sector employees (TZS 500k - TZS 5M monthly)
**Target Regions**: Urban areas (Dar es Salaam, Arusha, Mbeya, Dodoma)
**Market Size**: 15M+ formal sector employees
**Year 1 Goal**: 500,000 active users

## Functional Requirements

### 1. User Registration & Onboarding

**Flow**:
```
Download App → Create Account → Verify NIDA → Add Employer Info → 
Await Employer Approval → Account Active → Credit Limit Generated
```

**Account Status Lifecycle**:
- Pending: Awaiting employer approval
- Active: Fully functional
- Suspended: Temporary lock
- Rejected: Failed verification
- Closed: User-initiated closure

**Required Information**:
- Mobile number (verified via SMS OTP)
- Full name
- NIDA (verified via government API)
- Employer information
- Employee number
- Monthly net salary

### 2. Salary-Based Credit Engine

**Credit Calculation**:
```
Credit Limit = MIN(30% × Net Salary, TZS 1,000,000)
Minimum Credit: TZS 5,000
Maximum Credit: TZS 1,000,000
```

**Interest Model**:
```
Monthly Interest = (Utilized Amount × 10%) / 12
Interest only charged on utilized amount
```

**Examples**:
```
Net Salary = TZS 500,000
  Credit Limit = 30% × 500,000 = TZS 150,000

Net Salary = TZS 4,500,000  
  Calculated = 30% × 4,500,000 = TZS 1,350,000
  Final Limit = TZS 1,000,000 (capped)
```

### 3. Payroll Integration Layer

**Supported Systems**:
- SAP Payroll
- Oracle Payroll
- Lawson
- Epicor
- Government Payroll
- CSV/Excel imports
- Custom APIs

**Sync Functions**:
- Employee synchronization (weekly)
- Salary updates (monthly)
- Monthly deduction schedules
- Loan recovery automation
- Employer approval workflows

### 4. Payment Module (TIPS-based)

**Supported Payments**:
1. **Utility Bills**: TANESCO LUKU, Water, DSTV, Azam, Internet
2. **Government**: TRA, NIDA, Licenses, Passports
3. **Merchant**: TIPS QR codes, Till payments
4. **Transfers**: Bank accounts, wallet-to-wallet
5. **Airtime**: Vodacom, Airtel, Tigo, Halotel

### 5. Transaction Fees

| Item | Charge |
|---|---|
| Transaction Fee | TZS 50 |
| Annual Interest | 10% on utilized credit |
| Government Fee | 0% (not charged) |

### 6. Receipt Generation

**Contents**:
- Transaction ID & Reference number
- Date/Time
- Merchant name
- Payment amount & Charges
- Status

**Sharing Options**:
- PDF format
- Image (PNG)
- Email
- WhatsApp
- Print

### 7. Wallet Restrictions

The wallet explicitly does NOT support:
- ❌ Cash withdrawals
- ❌ Agent withdrawals
- ❌ ATM withdrawals
- ❌ Check cashing

## Non-Functional Requirements

### Performance Targets
| Metric | Target |
|---|---|
| API Latency (p95) | < 200ms |
| Transaction Processing | < 5 seconds |
| Concurrent Users | 100k+ |
| Transactions/Second | 10k+ |
| System Uptime | 99.95% |

### Security
- TLS 1.3 encryption
- AES-256 data encryption
- PCI DSS Level 1 compliance
- SOC 2 Type II certification
- Biometric authentication
- Real-time fraud detection
- Complete audit logging

## Business Model

**Revenue Streams**:
1. Transaction fees: TZS 50 per transaction
2. Interest: 10% annual on utilized credit
3. Premium services (future)

**Year 1 Projections** (500k users):
- Monthly transactions: 5M
- Transaction fee revenue: TZS 250M
- Interest revenue: TZS 167M  
- Total monthly: ~TZS 417M
- Annual: ~TZS 5B

## Success Metrics

| Metric | Year 1 Target |
|---|---|
| Active Users | 500,000 |
| Monthly Transactions | 5M |
| Transaction Volume | TZS 250B |
| Payment Success Rate | 95%+ |
| Fraud Rate | < 2% |
| User Retention | 85% |
| NPS Score | 50+ |

## Roadmap

**Q3 2026**: MVP Launch
- Core wallet functionality
- 5 major utility integrations
- Android app

**Q4 2026**: Expansion
- iOS app launch
- 15+ payment categories
- 200k+ users

**Q1 2027**: Advanced Features
- White-label support
- Advanced reporting
- 300k+ users

**Q2 2027+**: Scale
- 1M+ users
- Multi-country expansion
- Investment banking integration
