# Ruang Rencana

A wedding planning platform for couples: budget, guests, event rundown and digital invitations in one place.

**Live:** https://ruangrencana.my.id

> This repository is a project overview. The source code is private because the product is live. I am happy to walk through the code on a call.

## What it does

- **Shared planning:** two partners work on the same wedding through an invite code.
- **Budget:** categories, expenses, savings target and automatic progress per item.
- **Guests and RSVP:** Excel/CSV import, seats per guest, personal RSVP links and guest wishes.
- **Digital invitations:** three original templates, gallery, music, digital envelope and a photo frame that runs fully in the guest's browser.
- **WhatsApp sending:** queued messages with pacing, daily limits and delivery status.
- **Event rundown:** multi-day schedule with a public read-only link and print view.
- **Google Calendar sync (in testing):** one-way sync into a calendar the app creates.
- **Two languages:** Indonesian and English.

## Architecture

```mermaid
flowchart LR
  U[Browser] --> F[Next.js frontend]
  F --> A[Laravel API]
  A --> D[(MySQL)]
  A --> Q[Queue and scheduler]
  Q --> W[Node.js WhatsApp service]
  Q --> G[Google Calendar API]
  U -- presigned upload --> R[(Cloudflare R2)]
```

| Part | Stack |
|---|---|
| Frontend | Next.js 16, TypeScript, Tailwind CSS, shadcn/ui, next-intl |
| Backend | Laravel, MySQL, Sanctum |
| WhatsApp service | Node.js 22, Express 5, Baileys |
| Delivery | GitHub Actions, separate staging and production, health checks, code rollback |

## Quality

- 180+ backend feature tests, plus tests for the WhatsApp service
- TypeScript strict mode and lint rules that block `any`, `console.*` and direct API calls from components
- CI runs tests, translation checks and type checks before every deployment

## Read more

- [Key decisions](docs/decisions.md): what I chose and why
- [Working with AI](docs/ai-workflow.md): the process behind this project
- [Project rules](docs/project-rules.md): the brief I give the AI, shortened

## Contact

Teguh Prabowo Leksono · lteguhprabowo@gmail.com · https://www.teguhprabowo.my.id

© 2026 Teguh Prabowo Leksono. All rights reserved.
