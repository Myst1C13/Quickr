# Quickr

**Quoting and invoicing SaaS for independent contractors.**
Send quotes, get approvals, collect payments — all in one place.

🔗 **Live App:** [quickr123.netlify.app](https://quickr123.netlify.app)

> Source code is private. Available upon request.

---

## What It Does

Quickr is a full-stack SaaS platform built for freelancers and independent contractors to manage their entire client billing workflow:

- Create and send **professional quotes** with shareable customer approval links
- Convert approved quotes into **invoices** with Stripe-powered payment links
- Manage a **customer database** and track job history
- View a **revenue dashboard** with charts and profit margin tracking
- Accept payments via **Stripe Connect** for direct contractor payouts
- Subscribe to **Solo or Pro plans** with recurring billing
- Automatically send **overdue invoice reminders**
- Support **partial payments** and track outstanding balances
- Full **account deletion** with complete data cleanup

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JS SPA |
| Backend | Netlify Functions (Node.js) |
| Database & Auth | Supabase (PostgreSQL) |
| Payments | Stripe + Stripe Connect |
| Email | Resend |
| Hosting | Netlify |

---

## Key Features

### Quote & Invoice Workflow
Contractors create a quote and share a unique link with their client. The client reviews and approves with one click. Once approved, an invoice is generated automatically with a Stripe payment link attached.

### Stripe Connect
Each contractor onboards through Stripe Connect, enabling direct payouts to their bank account. Quickr handles the platform-level subscription separately from contractor earnings.

### Subscription Billing
Two-tier subscription model (Solo / Pro) managed through Stripe. Billing, upgrades, and cancellations are handled within the app.

### Automated Reminders
Overdue invoices trigger automated email reminders via Resend, reducing time spent chasing payments.

### Profit Tracking
Contractors can log job costs against invoices to track profit margins per job directly in the dashboard.

---

## Database Schema

`profiles` · `quotes` · `invoices` · `customers`

---

## Screenshots

> Coming soon — demo video in progress.

---

## Contact

Built by [Myst1C13](https://github.com/Myst1C13)
