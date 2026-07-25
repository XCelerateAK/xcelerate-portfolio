# XCelerate AK

**AI and fintech products for African businesses — built in Ghana. 🇬🇭**

XCelerate AK builds practical, revenue-focused software for the way African businesses
actually operate: on WhatsApp, on Mobile Money, and in the languages their customers speak.
Our products put a world-class AI assistant on the channels businesses already use, and bring
bookkeeping and tax compliance into the same chat window.

This repository is a **public product showcase**. It documents what we build and how it's put
together. Product source code is proprietary and is not published here.

---

## Products

| Product | What it does | Status |
|---|---|---|
| **[AI Concierge](products/ai-concierge.md)** | An autonomous AI that replies to customers 24/7 across WhatsApp, Instagram & Messenger — answering questions, booking appointments, and taking Mobile Money payments right in the chat. | Live |
| **[LedgerGH](products/ledgergh.md)** | WhatsApp-first bookkeeping and Ghana Revenue Authority (GRA) tax compliance for SMEs — record a sale by texting it, get GRA-ready VAT invoices and tax estimates. | Live |
| **[Content Engine](products/content-engine.md)** | AI social-content creation and multi-platform publishing (Instagram, Facebook, LinkedIn, Threads) from one place. | In development |

---

## What makes our work different

- **WhatsApp-native.** We meet customers where the conversation already happens — no app to
  download, no behaviour to change.
- **Mobile Money at the core.** MTN MoMo, Telecel Cash and AirtelTigo Money are first-class,
  not an afterthought — payments and reconciliation happen in-flow.
- **Built for local reality.** Ghanaian tax rules, local languages (English, plus Twi, Pidgin
  and Hausa where useful), and pricing that fits an SME budget.
- **Autonomous, not just automated.** Our AI resolves conversations end-to-end and knows when
  to hand off to a human.

## Trust & compliance

- ✅ **Approved through Meta's App Review** for Instagram and Messenger messaging (public
  delivery — not limited to test accounts). *We are not a "Meta Partner"; this is standard
  App Review approval for the messaging permissions our products use.*
- ✅ **Google OAuth verified** for the Calendar scopes used in appointment booking.
- 🔒 **Security-first:** passkeys and two-factor sign-in, least-privilege access, encrypted
  secrets, and per-tenant data isolation across our multi-tenant services.

## Technology

TypeScript / Node.js services, React (Vite) front-ends, PostgreSQL, Redis, Docker, and the
Meta Graph, Google, and Paystack/Hubtel APIs — with large-language-model reasoning at the core
of the AI products. Everything is multi-tenant and deployed as containerised services.

## Get in touch

- 🌐 Website: **[xcelerateak.com](https://xcelerateak.com)**
- 📧 Sales & partnerships: **sales@xcelerateak.com**
- 📧 General: **info@xcelerateak.com**
- 💬 WhatsApp: **+233 24 899 1980**

---

<sub>© XCelerate AK LLC. All rights reserved. Product names and trademarks belong to their
respective owners. This showcase describes proprietary software; no source code is distributed here.</sub>
