# SlotDB

> **Note:** This is a public showcase repository for **SlotDB**. The production source code is kept in a private repository. *SlotDB is an independent management tool and is not affiliated with or endorsed by Sony Interactive Entertainment or PlayStation.*

An all-in-one SaaS dashboard for managing digital PlayStation game and PS Plus stores — built to replace messy spreadsheets with structured inventory tracking, slot pricing, sales history, granular team permissions, and automated Telegram payment approvals.

---

## Key Features

- **Multi-Tenant Store Dashboard:** Dedicated owner workspaces with separate **Profile & Security** and **Store Settings** management.
- **Games & PS Plus Catalog:** 3-column × 2-row slot pricing grid covering **PS5** (`Primary`, `Secondary`, `Full`) and **PS4** (`Primary`, `Secondary`, `Full`), plus optional per-slot **Cost Price (EGP)** tracking.
- **Master Vault & Inventory:** Organize digital game and subscription accounts in one place with controlled credential visibility.
- **Sales History & Warranty Tracking:** Dedicated `Order #` column, customer records, expiry tracking, and quick **Undo / Swap** actions.
- **Granular Admin Permissions (RBAC):** Store owners control exactly what each admin can do (add/edit/delete accounts, view passwords, manage catalog & pricing, undo/swap sales, view financials, and manage staff), enforced on both the UI and backend.
- **Detailed Audit Logs:** Tracks sensitive actions (like `ADDED ACCOUNT` and `VIEWED PASSWORD`) with order numbers, item names, slots, and account details.
- **Billing & Telegram Bot Approvals:** Connects the Platform Admin panel to a **Telegram Bot Webhook** via Supabase Edge Functions so subscription payments can be approved or rejected straight from Telegram.

---

## Architecture Overview

```text
Store Dashboard / Platform Admin
        │
        ▼
Supabase (PostgreSQL + Auth + RLS + PostgREST)
        │
        ▼
Supabase Edge Functions (telegram-webhook)
        │
        ▼
Telegram Bot API  ◄──►  Approve / Reject Callbacks
```

---

## Tech Stack

- **Backend & Database:** Supabase, PostgreSQL, PostgREST, Row Level Security (RLS)
- **Automation & Webhooks:** Supabase Edge Functions (Deno / TypeScript), Telegram Bot API
- **Frontend:** TypeScript, React, modern dark-mode UI

---

## Screenshots

| Catalog & Pricing | Sales History |
| :---: | :---: |
| ![Catalog](screenshots/02-catalog-pricing.png) | ![Sales History](screenshots/03-sales-history.png) |

| Audit Logs | Telegram Payment Approval |
| :---: | :---: |
| ![Audit Logs](screenshots/04-audit-logs.png) | ![Telegram Bot](screenshots/05-telegram-approval.png) |

---

## Contact

Interested in a demo or have questions about SlotDB?
- **Email:** `support@slotdb.app`
- **GitHub:** [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)
