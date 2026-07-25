# XCelerate AI Concierge

**An autonomous AI customer-service agent for WhatsApp, Instagram and Messenger.**

The AI Concierge is a full front desk for a business — it replies to every customer in seconds,
day or night, in the customer's own words. It answers questions, shares products and prices,
books appointments, takes Mobile Money payments, captures leads, and hands off to a human the
moment one is needed. One AI brain works across every channel and inbox.

> Built for African businesses: Mobile Money, local languages, and West-African business
> reality are at the core — not bolted on.

## What it does

- **One AI across every channel** — WhatsApp, Instagram, Facebook Messenger, and a website chat
  widget, all on a single shared brain.
- **Always on** — replies in seconds, 24/7, so no customer is ever left on read.
- **Knows the business** — products, prices, hours and FAQs power answers that sound like the
  owner's best staff member.
- **Gets paid in the chat** — Mobile Money (MTN, Telecel, AirtelTigo) and card via Paystack,
  deposits included, without the customer leaving the conversation.
- **Books appointments** — checks live availability and books through Google Calendar or
  Calendly, inside the chat.
- **Sends photos & video** — shares product media from a per-business gallery.
- **Understands voice notes** — transcribes an inbound voice message and replies.
- **Never drops a lead** — every enquiry is captured and scored, with automatic follow-ups and
  reminders (booking reminders, review requests, re-engagement).
- **Knows when to step back** — detects when a teammate replies directly, pauses, learns from
  how they answered, and alerts the team when a customer needs a human.
- **Learns your business on its own** — an optional "Learn Mode" quietly observes real
  conversations, then drafts the AI's knowledge, product catalogue and voice for the owner to
  review and approve before going live.
- **Reporting & CRM** — a dashboard with full conversation history, revenue analytics, and
  customer tags & segments.
- **Speaks your trade** — terminology and defaults adapt to the business type (hospitality,
  clinics, retail, schools, restaurants, and more).

## How it's built (high level)

- **Multi-tenant Node.js/TypeScript service** — one deployment serves many businesses, each with
  isolated data, configuration and connected channels.
- **Messaging integrations** — the Meta Graph API for Instagram and Messenger, and both the
  WhatsApp Cloud API and a resilient WhatsApp session layer for businesses using their existing
  number.
- **LLM reasoning core** with a retrieval layer over each business's knowledge base and product
  catalogue, plus a tool-calling layer for actions (payments, bookings, media, hand-off).
- **PostgreSQL** for durable state (conversations, orders, leads, bookings) and **Redis** for
  caching and real-time coordination.
- **Payments** via Paystack and Mobile Money, with in-chat checkout, deposits and reconciliation.
- Containerised with Docker; observability via Prometheus/Grafana.

## Trust & compliance

- Approved through **Meta's App Review** for Instagram and Messenger messaging (public delivery).
- **Google OAuth verified** for the Calendar scopes used in booking.
- Passkeys / two-factor sign-in, encrypted secrets, and strict per-tenant isolation.

## Availability

Available now, on a self-serve free trial. See **[xcelerateak.com](https://xcelerateak.com)**.
