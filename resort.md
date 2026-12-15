# FDTR Resort Management System

An integrated resort ERP covering reservations, front desk, POS, recreation, inventory, accounts, QR-based self check-in, and management dashboards, with role-based access control.

![status](https://img.shields.io/badge/status-in%20development-orange)
![license](https://img.shields.io/badge/license-MIT-blue)
![db](https://img.shields.io/badge/database-SQL%20Server-red)

> Replace the badges, screenshots, and tech stack below with what you actually use.

---

## Why this project

Resorts typically run rooms, restaurants, recreation, stores, and accounts in separate tools. This system connects them through a single **guest folio** and a single **stock ledger**, so every sale, purchase, and room charge flows into Accounts and the Dashboard automatically.

## Modules

| # | Module | Highlights |
|---|--------|-----------|
| 1 | **Operation Dashboard** | Occupancy, ADR, RevPAR, arrivals/departures, revenue by outlet, low-stock alerts |
| 2 | **Material Stock Report** | Stock ledger, store-wise consumption, reorder level, slow-moving stock, valuation |
| 3 | **Reservation & Front Desk** | Booking, rate plans, check-in/out, guest folio, housekeeping, night audit |
| 4 | **POS & Recreation** | Restaurant POS, KOT, recreation tickets/packages, post-to-room, bKash/Nagad/card |
| 5 | **Inventory Management** | Indent, Requisition, PO, GRN, QC, Issue, Return, Transfer, stock count |
| 6 | **Accounts Management** | Chart of accounts, auto-vouchers, receivables/payables, bank book, financial statements, VAT |
| 7 | **Automation & QR Check-in** | QR per booking, pre-arrival form, scan at desk or kiosk, automated notifications |
| 8 | **User Control & Training** | Roles, approvals, audit log, manuals, sandbox |

## Architecture

```
Reservation -> Front Desk -> Guest Folio <- POS / Recreation
                                  |
                              Accounts <- Inventory (GRN, Issue)
                                  |
                          Dashboard & Reports
```

## Tech stack

- **Database:** SQL Server (stored procedures, views)
- **Backend:** .NET / Node.js REST API
- **Frontend:** Responsive web app (desktop, tablet, mobile)
- **Reports:** SSRS (RDL) / Power BI
- **QR:** QR generation + scanner web page
- **Integrations:** SMS gateway, payment gateway, door-lock system (optional)

## QR auto check-in flow

1. Booking is confirmed and a unique QR code (booking ID + secure token) is generated.
2. QR is sent by email, SMS, or WhatsApp with a pre-arrival form link.
3. Guest uploads ID (NID/passport) and signs digitally.
4. On arrival, staff or a kiosk scans the QR.
5. System validates the booking, assigns a room, and issues the key card.

## Roles and permissions

| Role | Access |
|------|--------|
| Admin | Full system and user management |
| Front Desk | Reservations, check-in/out, folio |
| Cashier | POS, payments, shift close |
| Store | Inventory, GRN, issue |
| Accounts | Vouchers, reports, reconciliation |
| Manager / GM | Dashboards, approvals |

Approvals are required for discounts, voids, purchase orders, and stock adjustments. All changes are written to an audit log.

## Getting started

```bash
# 1. Clone
git clone https://github.com/<your-username>/fdtr-resort-management.git
cd fdtr-resort-management

# 2. Create database
sqlcmd -S localhost -i database/schema.sql
sqlcmd -S localhost -i database/seed.sql

# 3. Configure
cp .env.example .env     # set connection string, SMS keys, etc.

# 4. Run
# add your actual run commands here
```

## Folder structure (suggested)

```
fdtr-resort-management/
├── database/        # schema, stored procedures, seed data
├── backend/         # API
├── frontend/        # web app
├── reports/         # RDL / Power BI files
├── docs/            # BRD, user manuals, UAT scripts, diagrams
├── .env.example
├── LICENSE
└── README.md
```

## Roadmap

- [x] Requirement analysis and module design
- [ ] Reservation & Front Desk
- [ ] POS & Recreation
- [ ] Inventory and Material Stock Report
- [ ] Accounts Management
- [ ] QR auto check-in and automation
- [ ] Operation Dashboard
- [ ] UAT, training, go-live

## Screenshots

_Add dashboard, booking calendar, POS, and QR check-in screenshots here._

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss major changes.

## Security note

Never commit real guest data, ID images, passwords, API keys, or connection strings. Use `.env` and `.gitignore`, and publish only sample or anonymized data.

## License

MIT (see `LICENSE`)

## Author

**Nimur Rahaman**: MIS and ERP professional, Dhaka, Bangladesh
