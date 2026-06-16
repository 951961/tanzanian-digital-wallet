# Product Requirements Document (PRD)
## Tanzanian Digital Wallet Platform

**Version**: 1.0  
**Status**: Active Development

## Executive Summary

The Tanzanian Digital Wallet is a **salary-based micro-credit payment platform** designed to eliminate cash transactions for everyday payments while providing responsible short-term credit to employees.

### Key Differentiators
- **Salary-based credit**: 30% of net salary, maximum TZS 1,000,000
- **Zero cash withdrawals**: Strictly a payment wallet, not ATM-like
- **TIPS-integrated**: All payments route through national infrastructure
- **Employer-approved**: Enterprise-grade KYC and approval workflows
- **Micro-credit friendly**: Responsible lending with automatic payroll deductions

## Functional Requirements

### 1. User Registration & Onboarding

**Registration Flow:**
```
User Downloads App
    ↓
Enter Mobile Number + OTP
    ↓
Enter NIDA & Full Name
    ↓
Enter Employer & Net Salary
    ↓
Account Created (Pending Employer Approval)
    ↓
Employer Reviews & Approves
    ↓
Account Active + Credit Limit Assigned
```

**Account Statuses:**
- Pending: Awaiting employer approval
- Active: Fully functional
- Suspended: Temporary lock
- Rejected: Failed verification
- Closed: User-initiated closure

### 2. Salary-Based Credit Engine

**Credit Limit Calculation:**
```
Credit Limit = MIN(30% × Net Monthly Salary, TZS 1,000,000)

Constraints:
- Minimum: TZS 5,000
- Maximum: TZS 1,000,000
- Recalculation: Monthly (on salary update)
```

**Interest Model:**
```
Monthly Interest = (Utilized Amount × 10%) / 12
Interest only charged on utilized amount
```

### 3. Payment Module (TIPS Integration)

**Supported Payment Types:**
1. **Utility Bills**: TANESCO LUKU, Water, DSTV, Azam, Internet
2. **Government Payments**: TRA, NIDA, Licenses, Passports
3. **Merchant Payments**: TIPS QR codes, Till payments
4. **Transfers**: Bank accounts, wallet-to-wallet
5. **Airtime**: Vodacom, Airtel, Tigo, Halotel

### 4. Transaction Fees & Revenue Model

| Item | Charge |
|---|---|
| Transaction Fee | TZS 50 |
| Annual Interest | 10% on utilized credit |
| Government Fee | 0% (not charged) |

### 5. Receipt Generation

Every transaction generates a receipt containing:
- Transaction ID
- Reference number
- Date/Time
- Merchant name
- Amount & Charges
- Status

**Sharing Options:**
- PDF format
- Image format (PNG)
- Email
- WhatsApp
- Print

### 6. Wallet Restrictions

The wallet explicitly does NOT support:
- ❌ Cash withdrawals
- ❌ Agent withdrawals
- ❌ ATM withdrawals
- ❌ Check cashing

This maintains a closed-loop digital payment ecosystem.

## Non-Functional Requirements

### Performance Targets
| Metric | Target |
|---|---|
| API Latency | < 200ms (p95) |
| Transaction Processing | < 5 seconds |
| Concurrent Users | 100k+ |
| Transactions/Second | 10k+ |
| Uptime | 99.95% |

### Security
- TLS 1.3 encryption (all data in transit)
- AES-256 encryption (data at rest)
- PCI DSS Level 1 compliance
- SOC 2 Type II certification
- Biometric + PIN authentication
- Real-time fraud detection
- Complete audit logging

## User Journeys

### Journey 1: Make Utility Payment (3 taps)
```
Home → Select LUKU → Enter Details → Confirm → Success
```

### Journey 2: Request Credit (2 taps)
```
Home → Request Credit → Accept Offer → Complete
```

### Journey 3: Check Balance (1 tap)
```
Home → Display balance immediately
```

## Business Goals

**Year 1 Targets:**
- 500k active users
- TZS 250B transaction volume
- 50+ employer partnerships
- 99.95% system uptime
- NPS score > 50

## Payroll Integrations

Supported systems:
- SAP Payroll
- Oracle Payroll
- Lawson
- Epicor
- Government Payroll
- CSV/Excel imports
- Custom APIs
