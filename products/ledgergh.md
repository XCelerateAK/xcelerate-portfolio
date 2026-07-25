# LedgerGH

**WhatsApp-first bookkeeping and GRA tax compliance for Ghanaian SMEs.**

LedgerGH turns a WhatsApp chat into a compliant set of books. A business owner records a sale
or expense by simply texting it — *"+480 sold 6 kente pieces"* — and LedgerGH parses,
categorises and posts it to an append-only ledger, keeps running totals, and produces
GRA-ready VAT invoices, tax estimates and reports. No spreadsheets, no desktop accounting suite.

## What it does

- **Chat bookkeeping** — natural-language transaction capture (`+480 …` income, `-800 …`
  expense), auto-categorised, confirmed in one tap, and posted to an **append-only ledger** with
  a full audit trail.
- **Ghana tax, done right** — a VAT engine covering both the **VAT Flat Rate Scheme (3%)** and
  the **Standard scheme (15% output less recoverable input)** plus the **NHIL, GETFund and
  COVID-19 levies**, and a **graduated income-tax** estimator — all computed in integer pesewas
  with versioned, date-resolved tax rates.
- **Company-grade invoicing** — draft → send (delivered to the customer's WhatsApp and locked)
  → mark paid; branded **PDF tax invoices** with buyer TIN, full levy breakdown, and a **GRA
  e-VAT fiscal code + QR** on issue. Corrections are made with **credit notes** (an append-only
  ledger reversal), never a silent edit — preserving the audit trail a limited company needs.
- **Reports on demand** — monthly P&L, year-to-date tax position, and more, requested straight
  from chat.
- **Connected accounts (Enterprise)** — link Mobile Money and bank feeds so transactions record
  themselves: provider transactions are ingested idempotently, normalised, categorised, matched
  to open invoices, screened for transfers and duplicates, and queued in a **Review inbox** for
  one-tap confirm (or auto-post).
- **Web dashboard + PWA** — a responsive React app (Overview, Transactions with audit drilldown,
  Invoices, Payroll, Reports, Tax & VAT) with a business switcher and role-scoped actions;
  installable to the home screen and works offline.
- **Secure by design** — sign-in is a **WhatsApp one-time passcode** exchanged for an httpOnly
  session; every write is bound to that verified session and role-checked (owner / accountant).

## How it's built

```
packages/core   Pure domain logic — parser, categoriser, money (integer pesewas),
                VAT engine (VFRS + Standard + levies), graduated income tax, reports.
apps/api        Fastify (Node 22 / TypeScript) — WhatsApp webhook (signature verify +
                message idempotency), conversation state machine, append-only ledger,
                REST API, and serving of the web SPA.
apps/web        React 18 + Vite 5 + TypeScript SPA (dashboard + chat simulator).
db              PostgreSQL 16 — ledger, invoices, filings, payments, versioned tax config,
                audit events; all financial writes are transactional and append-only.
```

- **Idempotent messaging** — inbound WhatsApp messages are de-duplicated by message id before any
  ledger work, so retries and redeliveries never double-post.
- **Provider integrations** — a payments provider (STK-push style Mobile Money) and the GRA
  filing API, both abstracted behind a clean interface (with high-fidelity mocks for development
  and demos).
- **Deployment** — containerised with Docker; the public webhook is exposed via a Cloudflare
  tunnel in production.

## Design principles

- **Append-only, always auditable.** Nothing is edited in place; corrections are new,
  linked entries. A limited company can always show how a figure was reached.
- **Integer money.** All amounts are in pesewas as integers — no floating-point drift.
- **Compliance as data, not code.** Tax rates and bands are versioned configuration resolved by
  the transaction's period date, so rate changes are a data update, not a redeploy.

## Status

Built by XCelerate AK. In production use with Ghanaian SMEs.
