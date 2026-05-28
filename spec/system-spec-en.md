# PaymeMan System Specification

## 1. Project Overview

### 1.1 Objective
Build a web-based local tool that connects to Gmail and Yahoo Mail via IMAP, automatically extracts PayMe and FPS transaction notification emails, analyzes and calculates the user's spending on underground idol activities (tickets, cheki/polaroids, merchandise).

### 1.2 User
- Single user, local use only
- No multi-user support or cloud deployment required

### 1.3 Currency
- All transactions in Hong Kong Dollars (HKD)

---

## 2. Data Sources

### 2.1 Email Sources
| Email Provider | Connection Method |
|---------------|------------------|
| Gmail | IMAP |
| Yahoo Mail | IMAP |

### 2.2 Target Email Senders
| Payment Method | Sender Address | Description |
|---------------|----------------|-------------|
| PayMe | `no-reply-payme@notification.hsbc.com.hk` | HSBC PayMe transaction notification |
| FPS | `e-alert@infoservices.hangseng.com` | Hang Seng Bank transaction alert (includes FPS) |

### 2.3 Email Time Range
- Start date: February 2025
- End date: Ongoing (continuously updated)

### 2.4 Other Payment Methods (No Email Records)
| Payment Method | Handling |
|---------------|----------|
| Alipay (支付寶) | Manual input |
| FPS Cash | Manual input |

---

## 3. Email Content Format

### 3.1 FPS Transaction Email (Hang Seng Bank)
```
由 From 937-187XXX-668
HKD 53.62
至 To YUEN, H** K***
轉賬日期 Transfer date: 2026-05-26 15:01
收款人姓名 Beneficiary Name: YUEN, H** K***
付款參考編號 Debtor Reference: A852-921565111639923993493
```

**Extractable Fields:**
- Amount (HKD)
- Beneficiary Name
- Transfer Date
- Debtor Reference

### 3.2 PayMe Transaction Email
```
你已向Suet Lam Luk過數 - 港幣 160
28/5 20:09
28/05/2026
```

**Extractable Fields:**
- Payee Name
- Amount (HKD)
- Transaction Date & Time

---

## 4. Transaction Classification System

### 4.1 Spending Categories
| Category | Typical Price Range (HKD) |
|----------|--------------------------|
| Ticket (門票) | $100 - $600 |
| Cheki / Polaroid (拍立得) | $60 / $70 / $80 |
| Merchandise (周邊) | $100 - $300 |

### 4.2 Classification Mechanism
1. **Auto-classification**: Automatically assign categories based on a "Payee Mapping Table"
2. **Manual tagging**: Transactions that cannot be auto-classified are presented to the user for manual labeling in the GUI

### 4.3 Payee Mapping Table
The system maintains an editable mapping table containing:
- Payee name (supports fuzzy matching)
- Mapped spending category (Ticket / Cheki / Merchandise)
- Associated idol/group

Users can add, edit, and delete mapping rules via the GUI.

---

## 5. Idol/Group Management

### 5.1 Scale
- Expected to manage 20+ idols/groups

### 5.2 Differentiation Method
- Linked via payee mapping table
- One payee maps to one idol/group

### 5.3 Management Features
- Add/edit/delete idols or groups
- View spending summary for individual idol/group

---

## 6. Statistics & Reports

### 6.1 Statistical Dimensions
| Dimension | Description |
|-----------|-------------|
| By Month | Monthly total spending and category breakdown |
| By Idol/Group | Total spending and category breakdown per idol/group |
| By Category | Total spending for Ticket/Cheki/Merchandise respectively |

### 6.2 Presentation
- List/table format for transaction details
- Total amount summaries
- Multi-dimensional cross-filtering support

---

## 7. GUI Design

### 7.1 Technical Approach
- Web-based (browser interface)
- Runs locally

### 7.2 Main Pages / Feature Modules

#### 7.2.1 Email Import
- IMAP account configuration (Gmail / Yahoo Mail)
- Manual trigger for email fetch
- Display fetch progress and results

#### 7.2.2 Transaction List
- Display all identified transactions
- Filtering support: date range, payment method, category, idol/group
- Highlight uncategorized transactions
- Manual category and idol/group tagging

#### 7.2.3 Manual Input
- Manually add transactions (for Alipay/Cash with no email records)
- Fields: date, amount, category, idol/group, notes

#### 7.2.4 Payee Rule Management
- Add/edit/delete payee mapping rules
- Preview rule matching results

#### 7.2.5 Idol/Group Management
- Add/edit/delete idol or group records

#### 7.2.6 Statistics Dashboard
- Monthly statistics
- Per idol/group statistics
- Per category statistics
- Total spending summary

---

## 8. Technical Architecture

### 8.1 Technology Stack
- **Frontend Framework**: TBD (React / Vue or similar web framework)
- **Backend**: TBD (Node.js / Python etc.)
- **Database**: Local SQLite
- **Email Protocol**: IMAP

### 8.2 Data Storage
- Local SQLite database
- Stored data:
  - Transaction records
  - Payee mapping rules
  - Idol/group data
  - IMAP account settings (encrypted)
  - Email sync state (to prevent duplicate imports)

### 8.3 System Flow
```
[IMAP Email Fetch]
    → [Email Parsing (extract amount, payee, date)]
    → [Auto-classification (match payee rules)]
    → [Unmatched transactions await manual tagging]
    → [Statistical calculation & report display]
```

---

## 9. Non-Functional Requirements

### 9.1 Security
- IMAP account credentials stored locally with encryption
- Local-only operation; no network security concerns (aside from IMAP connection)

### 9.2 Performance
- Email volume expected to be small (February 2025 onwards)
- No special performance requirements

### 9.3 Extensibility
- Support adding new transaction sources (e.g., new email senders) in the future
- Support adding new spending categories
- Support adding new idols/groups

---

## 10. Constraints & Assumptions

### 10.1 Constraints
- Alipay transactions have no email notifications; require manual input
- Cash transactions have no electronic records; require manual input
- Beneficiary names in emails may be partially masked (e.g., `YUEN, H** K***`)

### 10.2 Assumptions
- The same payee typically corresponds to the same transaction category
- The same payee typically corresponds to the same idol/group
- PayMe and FPS email formats are expected to remain stable for the foreseeable future
