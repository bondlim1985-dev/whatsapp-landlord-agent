# WhatsApp Landlord AI Agent — Design Spec
**Date:** 2026-06-01
**Status:** Approved
**Author:** Bond + Claude

---

## Overview

A localhost WhatsApp AI Agent for a landlord to automate monthly rental billing, payment tracking, and tenant communication across multiple properties and units. Runs as a standalone project on Windows PC, accessible via `localhost` browser dashboard.

The bot uses a dedicated WhatsApp number. On each property's configured billing day it sends a bill message (with TouchNGo QR code) to every active tenant. Tenants reply with confirmation text or a payment screenshot. Claude classifies the reply, updates the payment record, and if fully paid, auto-generates and sends a PDF receipt back to the tenant.

---

## Architecture — Option A: Standalone New Project

Completely separate monorepo at `C:\Bond\AI Agent\landlord-agent`, mirroring the same structure as `whatsapp-dashboard`. Its own database (`landlord_agent`), its own WhatsApp session (dedicated phone number), independent deployment. No shared code with the existing dashboard — copy-adapt the proven patterns.

---

## Full System Architecture

```
WhatsApp (dedicated landlord bot number)
        │  QR scan once — session persisted in .wwebjs_auth/
        ▼
whatsapp-web.js listener (Node.js)
        │  inbound: tenant replies (text / images / receipts)
        │  outbound: bills, reminders, receipts, summary
        ▼
Message Router
        │  match sender phone → active BillingRecord
        ▼
Claude API (claude-sonnet-4-6)
├── Job 1: Receipt OCR      — extract amount, date, reference from image
├── Job 2: Reply Classifier — paid / partial / query / complaint / unclear
        ▼
Action Handler
├── paid (full)  → PDF receipt generator → send text + PDF to tenant
├── partial      → update amount_paid → send balance message
├── query        → send holding reply → flag in dashboard
├── complaint    → send acknowledgement → flag urgent in dashboard
├── unclear      → ask tenant to clarify
        ▼
SQL Server 2025 (landlord_agent DB)
        ▼
node-cron Schedulers
├── Billing scheduler   — fires on billing_day per property at 8:00 AM
├── Reminder scheduler  — daily 9:00 AM, escalating reminders + late fees
└── Morning summary     — daily 8:00 AM, WhatsApp to landlord + dashboard
        ▼
Express REST API → React Dashboard (localhost:3000)
```

---

## Database Schema (SQL Server 2025)

### Properties
```sql
CREATE TABLE Properties (
  property_id          UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  property_name        NVARCHAR(255)    NOT NULL,
  address              NVARCHAR(500),
  billing_day          INT              NOT NULL,  -- 1-28, day of month to send bills
  reminder_days_after  INT              DEFAULT 5, -- days after billing_day before first reminder
  late_fee_amount      DECIMAL(10,2)   DEFAULT 0,
  late_fee_grace_days  INT              DEFAULT 7, -- days after due date before late fee applied
  tng_qr_image_path    NVARCHAR(500),              -- path to uploaded TNG QR image
  created_at           DATETIME2        DEFAULT GETUTCDATE()
);
```

### Units
```sql
CREATE TABLE Units (
  unit_id       UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  property_id   UNIQUEIDENTIFIER NOT NULL REFERENCES Properties(property_id),
  unit_number   NVARCHAR(50)     NOT NULL,   -- e.g. "A-12-3", "Room 2"
  unit_type     NVARCHAR(50),               -- room / studio / apartment
  base_rent     DECIMAL(10,2)   NOT NULL,
  created_at    DATETIME2        DEFAULT GETUTCDATE()
);
```

### Tenants
```sql
CREATE TABLE Tenants (
  tenant_id        UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  unit_id          UNIQUEIDENTIFIER NOT NULL REFERENCES Units(unit_id),
  full_name        NVARCHAR(255)    NOT NULL,
  phone_number     NVARCHAR(20)     NOT NULL,  -- WhatsApp number for billing
  ic_number        NVARCHAR(20),
  email            NVARCHAR(255),
  rent_amount      DECIMAL(10,2)   NOT NULL,   -- agreed rent (may differ from base_rent)
  tenancy_start    DATE             NOT NULL,
  tenancy_end      DATE             NOT NULL,
  security_deposit DECIMAL(10,2)   DEFAULT 0,
  status           NVARCHAR(20)     DEFAULT 'active',  -- active / moved_out / pending
  agreement_path   NVARCHAR(500),              -- uploaded tenancy agreement PDF
  created_at       DATETIME2        DEFAULT GETUTCDATE()
);
CREATE INDEX IX_Tenants_Phone  ON Tenants(phone_number);
CREATE INDEX IX_Tenants_Status ON Tenants(status);
CREATE INDEX IX_Tenants_Unit   ON Tenants(unit_id, status);
```

### BillingRecords
One row per tenant per month. Created when the bill is sent.
```sql
CREATE TABLE BillingRecords (
  billing_id       UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  tenant_id        UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(tenant_id),
  billing_month    DATE             NOT NULL,        -- first day of month e.g. 2026-06-01
  rent_amount      DECIMAL(10,2)   NOT NULL,
  utility_charges  DECIMAL(10,2)   DEFAULT 0,
  late_fee         DECIMAL(10,2)   DEFAULT 0,
  total_amount     AS (rent_amount + utility_charges + late_fee),  -- computed
  due_date         DATE             NOT NULL,
  bill_sent_at     DATETIME2,
  reminder_count   INT              DEFAULT 0,
  last_reminder_at DATETIME2,
  payment_status   NVARCHAR(20)     DEFAULT 'pending',  -- pending / unpaid / partial / paid / overdue
  amount_paid      DECIMAL(10,2)   DEFAULT 0,
  paid_at          DATETIME2,
  receipt_number   NVARCHAR(50),                    -- e.g. RCP-202606-001
  receipt_sent_at  DATETIME2,
  notes            NVARCHAR(500),
  created_at       DATETIME2        DEFAULT GETUTCDATE(),
  UNIQUE (tenant_id, billing_month)
);
CREATE INDEX IX_Billing_Status  ON BillingRecords(payment_status, due_date);
CREATE INDEX IX_Billing_Month   ON BillingRecords(billing_month);
CREATE INDEX IX_Billing_Tenant  ON BillingRecords(tenant_id, billing_month DESC);
```

### UtilityCharges
Optional itemised top-up per tenant per month, entered by landlord before billing.
```sql
CREATE TABLE UtilityCharges (
  charge_id    UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  billing_id   UNIQUEIDENTIFIER NOT NULL REFERENCES BillingRecords(billing_id),
  description  NVARCHAR(255)    NOT NULL,   -- e.g. "Water — May", "Maintenance levy"
  amount       DECIMAL(10,2)   NOT NULL,
  created_at   DATETIME2        DEFAULT GETUTCDATE()
);
```

### TenantMessages
All WhatsApp messages exchanged per billing cycle.
```sql
CREATE TABLE TenantMessages (
  message_id          UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  billing_id          UNIQUEIDENTIFIER REFERENCES BillingRecords(billing_id),
  tenant_id           UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(tenant_id),
  direction           NVARCHAR(10)     NOT NULL,   -- outbound / inbound
  message_text        NVARCHAR(MAX),
  media_path          NVARCHAR(500),               -- receipt photo, PDF
  ai_classification   NVARCHAR(20),               -- paid / partial / query / complaint / unclear
  ai_confidence       DECIMAL(5,4),
  ai_extracted_amount DECIMAL(10,2),              -- amount Claude reads from reply/image
  sent_at             DATETIME2        DEFAULT GETUTCDATE()
);
CREATE INDEX IX_TMsg_Billing ON TenantMessages(billing_id, sent_at);
CREATE INDEX IX_TMsg_Tenant  ON TenantMessages(tenant_id, sent_at DESC);
```

### DailySummaries
Stores each morning summary for dashboard history.
```sql
CREATE TABLE DailySummaries (
  summary_id        UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  summary_date      DATE UNIQUE      NOT NULL,
  paid_count        INT              DEFAULT 0,
  unpaid_count      INT              DEFAULT 0,
  partial_count     INT              DEFAULT 0,
  overdue_count     INT              DEFAULT 0,
  query_count       INT              DEFAULT 0,
  expiring_soon     INT              DEFAULT 0,   -- leases expiring in ≤60 days
  content_text      NVARCHAR(MAX),               -- WhatsApp message text
  generated_at      DATETIME2        DEFAULT GETUTCDATE()
);
```

---

## Automated Flows

### Flow 1 — Monthly Billing
Fires at 8:00 AM on `billing_day` per property.

1. For each active tenant in the property, create a `BillingRecord` (incorporating any pre-entered utility charges)
2. Generate `receipt_number` (RCP-YYYYMM-NNN, sequential per month)
3. Set `due_date` = billing_month + configured due window (default 10 days)
4. Compose bill message — tenant name, unit, property, period, itemised amounts, due date
5. Send text message via whatsapp-web.js
6. Send TNG QR image (from `Properties.tng_qr_image_path`) as image attachment
7. Set `bill_sent_at`, `payment_status = 'unpaid'`

**Bill message format:**
```
Hi [Tenant Name],

🏠 *Rental Bill — June 2026*
📍 Unit: A-12-3, Taman Maju Block A
📅 Period: 1 Jun 2026 – 30 Jun 2026
📅 Due Date: 10 Jun 2026

💰 Rent:              RM 1,200.00
💡 Utilities (Water): RM    45.00
─────────────────────────────────
💳 Total Due:         RM 1,245.00

Please pay via TouchNGo and reply with 
your payment screenshot or "paid". 🙏
[TouchNGo QR image]
```

### Flow 2 — Tenant Reply Classification
Fires on every inbound WhatsApp message to the bot number.

1. Match sender phone → find active BillingRecord (status = unpaid/partial)
2. If image attached: run Claude Vision OCR → extract amount, date, reference
3. Run Claude Reply Classifier → classification + suggested bot reply
4. Execute action based on classification (see table below)
5. Log to TenantMessages

| Classification | Action |
|---|---|
| `paid` (full) | Update BillingRecord (paid_at, amount_paid, payment_status = 'paid') → generate PDF receipt → send text + PDF |
| `partial` | Update amount_paid → send "received RM X, RM Y still outstanding" |
| `query` | Send holding reply → flag billing record in dashboard |
| `complaint` | Send acknowledgement → flag as urgent in dashboard |
| `unclear` | Reply asking tenant to send screenshot or type "paid" |

### Flow 3 — Reminder Scheduler
Fires daily at 9:00 AM.

1. Query BillingRecords where `payment_status IN ('unpaid','partial')` and `bill_sent_at` is not null
2. For each: check if `reminder_days_after` has elapsed since `bill_sent_at` or `last_reminder_at`
3. If past `late_fee_grace_days` and `late_fee_amount > 0`: apply late fee, update `BillingRecord.late_fee`
4. Send reminder message (tone escalates with `reminder_count`)
5. Increment `reminder_count`, update `last_reminder_at`

**1st reminder (friendly):**
```
Hi [Name], friendly reminder that your June 2026 
rent of RM 1,245.00 was due on 10 Jun.
Please make payment at your earliest convenience 🙏
```

**2nd+ reminder (with late fee):**
```
Hi [Name], your June 2026 rent is now overdue.

Outstanding: RM 1,245.00
Late fee applied: RM 50.00
Total now due: RM 1,295.00

Please contact us if you have any issues.
```

### Flow 4 — Morning Summary
Fires daily at 8:00 AM (before billing scheduler).

1. Query current month BillingRecords across all properties
2. Query Tenants where `tenancy_end` between today and today+60 days
3. Compile summary counts and tenant lists
4. Send WhatsApp message to `LANDLORD_PHONE`
5. Save to DailySummaries table (for dashboard history)

**Morning summary WhatsApp message:**
```
🏠 Landlord Summary — 1 Jun 2026

💰 June 2026 Collection:
✅ Paid: 12  ⚠️ Partial: 2  ❌ Unpaid: 5  🔴 Overdue: 3

🔴 Overdue:
• Siti Rahma — A-12-4 (3 days late)
• John Tan — B-02-1 (partial, RM700 remaining)

💬 Pending queries: 2 (check dashboard)

📋 Leases expiring soon:
• Ahmad — A-11-2 expires 30 Jun 2026

Dashboard: http://localhost:3000
```

### Flow 5 — Tenancy Expiry Alerts
Part of the morning summary. Surfaces leases expiring in ≤60 days in the summary WhatsApp message and as a banner on the dashboard Overview page.

---

## AI Prompts

### Job 1 — Receipt OCR (Claude Vision)
```
Extract payment information from this payment receipt or screenshot.

Return JSON:
{
  "payment_detected": true | false,
  "amount": null or number,
  "payment_method": null or "TouchNGo | bank_transfer | cash | other",
  "transaction_date": null or "YYYY-MM-DD",
  "reference_number": null or string
}

If no payment receipt is visible, return payment_detected: false.
```

### Job 2 — Reply Classifier
```
You are a rental payment assistant. A tenant has replied to their monthly rent bill.

Tenant: [Name]
Unit: [Unit number], [Property name]
Bill amount: RM [total_amount]
Amount paid so far: RM [amount_paid]
Remaining: RM [remaining]

Tenant's message: "[message_text]"
[If image]: Extracted receipt data: [ocr_json]

Classify this reply and extract payment info.

Return JSON:
{
  "classification": "paid | partial | query | complaint | unclear",
  "confidence": 0.00,
  "amount_detected": null or number,
  "summary": "one line explanation",
  "suggested_bot_reply": "reply text to send back to tenant in the same language"
}

Rules:
- paid: tenant confirms full payment (text like "done", "paid", "dah bayar", or receipt >= remaining)
- partial: receipt or text shows payment less than remaining
- query: tenant asks a question about the bill
- complaint: tenant expresses dissatisfaction or disputes the amount
- unclear: cannot determine intent
```

---

## PDF Receipt

Generated by Puppeteer (HTML template → PDF) after full payment confirmed. Sent as WhatsApp document attachment alongside a text confirmation.

**Receipt contains:**
- Receipt number (RCP-202606-001)
- Property name + unit number
- Tenant name
- Payment period (1 Jun 2026 – 30 Jun 2026)
- Itemised: Rent / Utilities / Late fee (if any)
- Total paid + date paid
- "PAID IN FULL" stamp
- Landlord name + contact at footer

---

## Dashboard — 5 Pages

### Page 1 — Overview (Home)
- Summary cards: Paid / Unpaid / Partial / Overdue / Expiring leases (current month)
- Today's morning summary text
- Full tenant payment status table for current month (filterable by property)
- Expiry alert banner if any lease expires in ≤30 days
- Quick action per row: [Remind] [View Thread] [Mark Paid]

### Page 2 — Tenant Management
Three tabs: **Properties | Units | Tenants**

- **Properties tab:** Add/edit property — name, address, billing day, reminder days, late fee config, upload TNG QR image
- **Units tab:** Add/edit units — unit number, type, base rent; filter by property
- **Tenants tab:** Full CRUD — name, phone, IC, email, rent, tenancy dates, security deposit, upload agreement PDF; view active + past tenants; click tenant → full profile with payment history

### Page 3 — Billing & Payments
- Month picker + property filter
- Table: tenant, unit, rent, utilities (editable before bill sent), late fee, total, status
- [+ Add Utility Charge] per tenant before billing
- [Send All Bills] button — triggers billing for the month
- [Send Bill] per individual tenant
- Click row → full billing thread (all WhatsApp messages, AI classification tags, receipt download)

### Page 4 — Conversations & Queries
- All inbound messages classified as `query` or `complaint`
- Landlord can type reply → sends via WhatsApp
- Mark as resolved to clear from queue
- Filter by property / status (open / resolved)

### Page 5 — Analytics
- Collection rate by month (% paid on time, 12-month bar chart)
- Revenue by property (stacked bar: rent vs utilities vs late fees)
- Payment timing histogram (days after billing date tenants pay)
- Chronic late payers (3+ late payments in 12 months)
- Tenancy expiry timeline (Gantt-style lease end dates)
- Outstanding balance summary (total RM uncollected)

---

## Tech Stack

| Layer | Technology |
|---|---|
| WhatsApp | `whatsapp-web.js` (dedicated bot number) |
| Backend | Express.js + TypeScript |
| AI | Anthropic SDK — `claude-sonnet-4-6` |
| PDF receipt | Puppeteer (HTML → PDF) |
| Scheduler | `node-cron` |
| Database | SQL Server 2025 (`landlord_agent` DB) |
| DB client | `mssql` npm package |
| Frontend | React + TypeScript + Vite + Tailwind |
| Charts | Recharts |
| Data fetching | TanStack Query |
| Auth | JWT + bcrypt (single landlord login) |
| File storage | Local `storage/` folder |

---

## Project Structure

```
landlord-agent/
├── packages/
│   ├── backend/
│   │   └── src/
│   │       ├── whatsapp/          # listener, message sender, QR session
│   │       ├── billing/           # bill composer, bill sender, billing scheduler
│   │       ├── classification/    # Claude reply classifier + receipt OCR
│   │       ├── reminders/         # reminder scheduler + escalation logic
│   │       ├── receipts/          # PDF receipt generator (Puppeteer)
│   │       ├── summary/           # morning summary composer + WhatsApp delivery
│   │       ├── api/               # Express routes
│   │       ├── db/                # mssql client, migrations, typed queries
│   │       └── auth/              # JWT + bcrypt
│   └── frontend/
│       └── src/
│           ├── pages/             # Overview, Tenants, Billing, Conversations, Analytics
│           ├── components/        # BillingRow, TenantCard, PaymentThread, Charts
│           └── api/               # TanStack Query hooks
├── storage/
│   ├── qr-codes/                  # TouchNGo QR images per property
│   ├── agreements/                # Tenancy agreement PDFs
│   └── receipts/                  # Generated receipt PDFs
├── .env.example
├── .gitignore
└── package.json                   # npm workspaces root
```

---

## Environment Variables

```env
ANTHROPIC_API_KEY=
DB_SERVER=localhost
DB_NAME=landlord_agent
DB_USER=sa
DB_PASSWORD=
DB_PORT=1433
JWT_SECRET=
DASHBOARD_PASSWORD=
PORT=3002
FRONTEND_URL=http://localhost:3000
LANDLORD_PHONE=601XXXXXXXX
SUMMARY_HOUR=8
SUMMARY_MINUTE=0
REMINDER_CHECK_HOUR=9
REMINDER_CHECK_MINUTE=0
ENCRYPTION_KEY=
```

---

## Implementation Phases

| Phase | Deliverable |
|---|---|
| 1 | SQL Server schema — all tables, migrations, seed data |
| 2 | whatsapp-web.js listener + message sender |
| 3 | Tenant & property management API + dashboard (Tenant Management + Billing pages) |
| 4 | Billing scheduler — compose + send monthly bills with TNG QR |
| 5 | Claude reply classifier + receipt OCR (Claude Vision) |
| 6 | PDF receipt generator (Puppeteer) |
| 7 | Reminder scheduler with escalation + late fee application |
| 8 | Morning summary — WhatsApp to landlord + dashboard Overview page |
| 9 | Analytics page + Conversations/query management page |
| 10 | Auth, file uploads (QR + agreements), polish, .env hardening |
