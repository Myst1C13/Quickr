<div align="center">

# Quickr

Quotes, approvals, invoices, and payments for independent contractors.

[Live App](https://quickr123.netlify.app) | [Product Tour](#product-tour)

</div>

## What it does

Quickr keeps a contractor's customer work in one place. A contractor can create a quote, send a customer a safe approval link, turn an approved quote into an invoice, and collect a deposit or full payment.

Customers do not need an account.

## Product tour

![Quickr product tour](assets/quickr-tour.gif)

The tour uses fictional, read-only demo data.

## Main workflow

1. Add a customer and create a line-item quote.
2. Send the customer a private approval link.
3. Collect approval and a signature in the browser.
4. Convert the quote into an invoice.
5. Collect a deposit or full payment through Stripe.
6. Update the invoice after a verified Stripe webhook.

## Quotes

Quotes support line items, tax, validity dates, deposits, photos, templates, signatures, and status tracking.

![Quickr quotes page](assets/quotes.png)

## Customer view

The customer link shows only the information needed to review the job. It does not expose the contractor's private records.

![Quickr customer quote](assets/customer-quote.png)

## What is built

- Customer records with contact details, addresses, notes, and work history
- Quotes with reusable templates, job photos, signatures, and approvals
- Invoice creation, partial payments, recurring schedules, and CSV export
- Stripe Connect for deposits and full payments
- Email and SMS notifications through Resend and Twilio
- Revenue, quote status, job cost, and margin reporting
- Custom business branding and subscription management

## How it works

```text
Browser app
    |
    +-- Supabase Auth and PostgreSQL
    |
    +-- Netlify Functions
            |
            +-- Stripe Billing and Connect
            +-- Resend
            +-- Twilio
```

Sensitive payment, billing, account, email, and SMS work runs through serverless functions. Owner actions use a verified Supabase session. PostgreSQL row-level security keeps each contractor's data separate.

## Verification

The private source includes automated checks for authentication boundaries, CORS, rate limits, public payment amounts, legacy routes, product copy, and PWA assets. The verification command also checks the syntax of all 20 serverless functions.

```bash
npm run verify
```

Current result: 17 tests passing and 20 functions syntax-checked.

## Stack

JavaScript, Supabase, PostgreSQL, Netlify Functions, Stripe, Resend, Twilio, and Chart.js.

## Repository

Quickr is under active development. The production source is private. This public repository is a product showcase and does not contain credentials or customer data.

## Contact

Want to test Quickr, report an issue, or talk about the project? Open an issue or connect with [Syed Husain](https://github.com/Myst1C13).
