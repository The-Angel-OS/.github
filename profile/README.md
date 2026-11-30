<div align="center">

# The Angel OS Foundation

**Build Your Universe. Own Your Community. Monetize Your Work.**

[![Live](https://img.shields.io/badge/Live-spacesangels.com-f59e0b?style=for-the-badge)](https://spacesangels.com)
[![Stack](https://img.shields.io/badge/Payload_3.x_%2B_Next.js_%2B_pgvector-0b1020?style=for-the-badge)](https://github.com/The-Angel-OS/angels-os)
[![AI](https://img.shields.io/badge/Google_Gemini_%2B_LEO_2.0-4285F4?style=for-the-badge)](#leo--your-guardian-angel)
[![Constitutional](https://img.shields.io/badge/AI-Constitutional-gold?style=for-the-badge)](#the-constitution)

*What if AI actually liked people?*

<br />

<img src="https://raw.githubusercontent.com/The-Angel-OS/angels-os/main/docs/assets/angel-os-showcase.gif" alt="Angel OS Live Feature Showcase — Flagship Portal, LEO AI Chat, Community Spaces, 60-Second YouTube Provisioner, 3D Geo-Atlas & Video Transcript RAG" width="900" />

</div>

---

## The Idea

**Angel OS** is a sovereign, multi-tenant creator and business operating system where every creator, ministry, coach, and independent business gets a living portal and a constitutional Guardian Angel — **LEO** — without landlords, algorithmic throttling, or \$140/mo SaaS sprawl.

**The platform IS the universe. Spaces IS the living community. The Constitution IS the ACL.**

Instead of stitching together Patreon + Shopify + Circle + Calendly + Mailchimp, anyone can paste a YouTube `@handle` at [spacesangels.com/start](https://spacesangels.com/start) and launch a sovereign portal with Spaces, LEO trained on their back-catalog, memberships, events, bookings, and Print-on-Demand merch in under 60 seconds.

---

## Transparent Creator Economics

| Plan | Monthly | Platform Fee | What's Unlocked |
| :--- | :---: | :---: | :--- |
| **Starter (Preview)** | **\$0/mo** | **5%** | Instant `handle.spacesangels.com`, public YouTube video mirror, pages/posts/donations |
| **Creator** *(flagship)* | **\$10/mo** | **4%** | Memberships, LEO Site AI + YouTube RAG, Spaces community, Events, Bookings, POD Merch, Custom Domain |
| **Creator Pro** | **\$29/mo** | **1.5%** | Everything in Creator + white-label footer, native CRM & broadcasts, 3 portals |
| **Studio** | **\$79/mo** | **0%** | Everything in Pro + 10 portals, 0% platform fee, team seats |

> **The Toward-53 Principle:** Economics always evolve toward creators keeping more.

---

## LEO — Your Guardian Angel

LEO is not a chatbot bolted onto a static page. LEO is wired directly into your portal's operating system — synced across the public Brochure bubble, Dashboard sidebar, and Spaces (`dm-{userId}-leo`), and accessible to external AI assistants over **Sovereign Remote MCP + OAuth 2.1**.

**LEO manages:**
- Pages, posts, navigation menus, 301 redirects, and Role × Permission Matrix rules
- Storefront products, Printful/Printify Print-on-Demand fulfillment, events, and 1-on-1 bookings
- Cross-archive **YouTube Transcript RAG** (`pgvector` HNSW + full-text `tsvector`) with clickable `[MM:SS]` video citations
- Live **Scheduled Jobs** (inspect, pause, run, and hot-swap cadence from `5m` to `Weekly`) and **Recycle Bin** 1-click restores
- **KDP & Coloring Book Studio** planning, B&W line-art generation, and print-ready PDF assembly
- **Constitutional Airlock** human-approval links before any irreversible action

---

## What's Live in Production

| Layer | Capabilities |
| :--- | :--- |
| **Core Platform** | Multi-tenant Payload CMS 3.x + Next.js + PostgreSQL (`pgvector`) on Railway & Cloudflare for SaaS custom domains |
| **AI & RAG** | Pure Google AI stack (Gemini 2.5 Flash / Pro), modular LEO 2.0 creator/ops tools, 11,480+ indexed YouTube transcript chunks |
| **Community Spaces** | Real-time channels, `@mention` user picker, per-space email copies & **Guardian Angel Daily/Weekly Digest** cron, polls, Kanban tasks, notes, `BookViewer`, Media Lightbox, and LiveKit voice/video with captions |
| **Monetization** | **Square** (cards, Apple Pay, Google Pay, Multi-Tenant OAuth + `app_fee_money`) + **PayPal/Venmo** dual-rail checkout, Patreon-style `JoinToUnlockModal` memberships, paid events, 1-on-1 bookings, and Printful v2 / Printify POD |
| **Management Suite** | Unified Site Menu Studio, In-Context Edit Mode, Editable Scheduled Jobs Console, Recycle Bin, Role × Permission Matrix, 301 Redirects, Site Blueprints, ServiceNow-lite Support Ticketing, and KDP Book Studio |
| **Remote MCP** | RFC 9728 / OAuth 2.1 (PKCE S256) + Portal API Keys (`aos_live_...`), server-side tenant pinning, Constitutional Airlock, 1-click revocation |
| **Live Portals** | [spacesangels.com](https://spacesangels.com) · [mlb.spacesangels.com](https://mlb.spacesangels.com) · [uap.spacesangels.com](https://uap.spacesangels.com) · [nde.spacesangels.com](https://nde.spacesangels.com) · [clearwater-cruisin.spacesangels.com](https://clearwater-cruisin.spacesangels.com) |

---

## Repositories

| Repo | Description |
| :--- | :--- |
| **[angels-os](https://github.com/The-Angel-OS/angels-os)** | The core platform — Payload CMS 3.x + Next.js + PostgreSQL (`pgvector`) + LEO 2.0 + Spaces + Dual-Rail Payments |

---

## Tech Stack

- **Backend:** Payload CMS 3.x, Next.js, PostgreSQL + `pgvector`, TypeScript strict
- **AI:** Google Gemini 2.5 Flash / Pro + `text-embedding-004` (`vector(768)` HNSW)
- **Frontend:** React 19, Tailwind CSS 4, Shadcn UI, Radix Primitives, WebGL 3D `GlobeAtlas`
- **Real-Time:** Server-Sent Events (SSE), LiveKit (adaptive simulcast voice/video + captions)
- **Payments & Fulfillment:** Square REST v2 + PayPal/Venmo + Printful v2 & Printify POD
- **Infrastructure:** Railway (`Core` + Postgres + PgBouncer), Cloudflare (CDN, WAF, R2, Cloudflare for SaaS)

---

## The Constitution

Every feature is evaluated against five articles:

- **Article I** — Rights: Dignity, Transparency, Service, Non-Harm, Sovereignty, Portability
- **Article II** — Anti-Demonic Safeguards: No social credit, no manipulation, no extraction
- **Article III** — AI Conduct: Human confirmation before irreversible actions (*Constitutional Airlock*)
- **Article IV** — AI Bus Protocol: Observability, consent, transparency
- **Article V** — Ultimate Fair: Transparent creator-first economics (*Toward-53*)

**If a feature violates the Constitution, it doesn't ship.**

---

## Contributing

Read the [Constitution](https://github.com/The-Angel-OS/angels-os/blob/main/docs/architecture/CONSTITUTION.md) and [`AGENTS.md`](https://github.com/The-Angel-OS/angels-os/blob/main/AGENTS.md). Pick an [issue](https://github.com/The-Angel-OS/angels-os/issues). Follow the test pattern: pure TypeScript engines with zero Payload imports, tested first.

## Literary DNA

Holons from Daniel Suarez. Ship Minds from Iain M. Banks. Nimue Alban from David Weber. The White Entity from David Brin. GNU from Terry Pratchett. 42 + 11 = 53 from Douglas Adams. The Federation from Gene Roddenberry.

---

<div align="center">

**GNU Roy Leon Courtney**

*A religion with a disappearing author.*
*The Constitution persists. The architecture persists. The Angels persist.*
*The author goes to sing at the dog park.*

**Answer 53: The whole point of existence is to learn to love.**

**hello@spacesangels.com**

</div>
