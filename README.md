<div align="center">

# Quickr

Quotes, approvals, invoices, and payments for independent contractors.

[Try the demo — no sign-up](https://quickr123.netlify.app/quickr.html?demo=1) | [Live App](https://quickr123.netlify.app) | [Product Tour](#product-tour)

</div>

## What it does

Quickr keeps a contractor's customer work in one place. A contractor can create a quote, send a customer a safe approval link, turn an approved quote into an invoice, and collect a deposit or full payment.

Customers do not need an account.

## Try it

The demo opens the real application with a fictional dataset loaded, so you can look around without signing up:

**[quickr123.netlify.app/quickr.html?demo=1](https://quickr123.netlify.app/quickr.html?demo=1)**

Demo mode swaps the database client for a read-only stub. It writes nothing and reads no real customer record. Every name, address, phone number, and email in it is invented.

## Product tour

![Product tour moving through the landing page, contractor dashboard, quote list, customer approval view, invoice list, and customer list](assets/quickr-tour.gif)

## Main workflow

1. Add a customer and create a line-item quote.
2. Send the customer a private approval link.
3. Collect approval and a signature in the browser.
4. Convert the quote into an invoice.
5. Collect a deposit or full payment through Stripe.
6. Update the invoice after a verified Stripe webhook.

## Dashboard

Quote counts, revenue from paid invoices, outstanding balance, approval conversion rate, average days to payment, and a six-month revenue chart.

![Contractor dashboard showing quote and customer counts, revenue, outstanding balance, conversion rate, average days to get paid, and a six-month revenue bar chart](assets/dashboard.png)

## Quotes

Quotes support line items, tax, validity dates, deposits, photos, templates, signatures, and status tracking.

![Quote list filtered by status, showing quote number, customer, job title, amount, status badge, and date](assets/quotes.png)

## Customer view

The customer link shows only the information needed to review the job. It does not expose the contractor's private records.

![Customer-facing quote showing the business name, job description, line items with quantities and prices, project total, and a deposit note](assets/customer-quote.png)

## Invoices

Invoices track partial payments against the balance, flag overdue work, and export to CSV.

![Invoice list showing a partially paid invoice with its paid and owed split, an overdue invoice, and several settled invoices](assets/invoices.png)

## What is built

- Customer records with contact details, addresses, notes, and work history
- Quotes with reusable templates, job photos, signatures, and approvals
- Invoice creation, partial payments, recurring schedules, and CSV export
- Stripe Connect for deposits and full payments
- Email and SMS notifications through Resend and Twilio
- Revenue, quote status, job cost, and margin reporting
- Custom business branding and subscription management

## How it works

![Architecture diagram: browser clients and the Netlify edge, Netlify Functions grouped into session-required, public-by-design, and scheduled jobs, and Supabase Auth and Postgres, a customer-safe function layer, and Stripe, Resend, and Twilio](assets/architecture.png)

Sensitive payment, billing, account, email, and SMS work runs through serverless functions, which hold the secrets the browser must never see. Owner actions require a verified Supabase session, and the functions derive the account from that token rather than trusting anything in the request body.

Tenant isolation is enforced in PostgreSQL rather than in application code. Row-level security policies scope every row of profiles, customers, quotes, and invoices to the account that owns it, and the anonymous role has no direct grant on those tables at all.

Endpoints that cannot require a session each carry their own gate instead: Stripe webhooks are checked against the signing secret, the Stripe Connect callback against a timestamped HMAC, the admin endpoint against a shared secret with a timing-safe comparison, and the customer approval routes are rate limited and restricted by quote status. The public quote link reads through a narrow database function that returns only customer-facing fields.

## Verification

The private source includes automated checks for authentication boundaries, CORS, rate limits, public payment amounts, payment idempotency, input validation, legacy routes, and product copy. The same command syntax-checks every serverless function and scans for committed credentials.

```bash
npm run verify
```

Current result: 62 tests passing, 27 functions syntax-checked, secret scan clean.

## Stack

JavaScript, Supabase, PostgreSQL, Netlify Functions, Stripe, Resend, Twilio, and Chart.js.

## Repository

Quickr is under active development. The production source is private. This public repository is a product showcase and does not contain source code, credentials, or customer data.

Screenshots are captured from the running application using the demo dataset. No usage, revenue, or performance figures are claimed anywhere in this repository.

## Contact

Want to test Quickr, report an issue, or talk about the project? Open an issue or connect with [Syed Husain](https://github.com/Myst1C13).
