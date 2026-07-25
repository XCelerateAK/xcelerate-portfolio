# Content Engine

**AI social-content creation and multi-platform publishing — one place for a business's whole
social presence.** *(In active development.)*

The Content Engine helps a business plan, generate and publish social content without juggling
separate apps and logins. It drafts on-brand posts and captions, keeps a content calendar, and
publishes directly to the major networks.

## What it will do

- **Create** — AI-drafted posts, captions and carousels in the business's own brand voice.
- **Publish** — direct publishing to **Instagram, Facebook, LinkedIn and Threads**.
- **Schedule** — a content calendar with planned, multi-platform posting.
- **Multi-tenant** — one platform serving many businesses, each with isolated brand settings,
  connected accounts and media library.

## How it's built (high level)

- A multi-tenant TypeScript service with a React front-end, sharing the same tenant and
  connected-account foundations as the AI Concierge.
- Publishing through the Meta Graph and LinkedIn APIs, with per-platform handling of media
  containers, formats and rate limits.

## Status

**In active development.** Availability and connected platforms will be announced on
**[xcelerateak.com](https://xcelerateak.com)**. Timelines are not yet committed.
