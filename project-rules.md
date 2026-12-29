> A shortened English version of the brief I load into Claude for this project. The full version is private.

# Project rules

## Product
- Multi-tenant wedding planner. One wedding = one workspace, used by two people (owner + partner by invite code).
- Three areas: internal app (mobile first), CMS (desktop first), public invitation pages (mobile first).
- UI in Indonesian and English. Everything a guest sees stays Indonesian.

## Stack
- Backend: Laravel 12, PHP 8.3, Sanctum SPA cookies.
- Frontend: Next.js 16 App Router, React 19, TypeScript strict, Tailwind 4, shadcn/ui, TanStack Query, react-hook-form + zod.
- WhatsApp service: separate Node.js 22 + Express 5 service. Laravel owns the queue and status. The service only sends and reports back.
- Files: direct browser upload to Cloudflare R2 with presigned URLs.

## Code rules
- Code, comments, columns and API messages in English. UI text only through messages/{id,en}.json. Same keys in both files, checked by a script.
- API fields = database column names, snake_case, on both sides. No aliases.
- Thin controller -> FormRequest -> Service -> Model -> Resource. No validation in controllers.
- Every weddings/{wedding}/... route needs auth, verified email, a policy check and scoped bindings.
- One response shape: { success, message, data, errors }. One central exception renderer. Business errors are thrown as DomainException.
- Product limits that may change live in one config file, not in code.
- Public routes: separate file, always rate limited, random tokens instead of sequential IDs.
- Frontend: thin page.tsx. Components never call axios directly, only through features/*/api.ts and hooks.
- No any, alert(), confirm() or console.*. ESLint enforces this.
- Short comments. Every difference or decision goes into docs/decisions.md.

## Data rules
- Money is whole rupiah in unsigned bigint.
- Enums are varchar + PHP enum, validated in the request. No native MySQL ENUM.
- Derived values (budget status, realised amount) are calculated on the server, never stored.
- Avoid SQL that only works on MySQL or only on MariaDB.
- Never point phpunit.xml at the dev database. RefreshDatabase wipes it.

## Business rules that are easy to break
- An unverified email account is never taken over by Google login.
- A link without a guest token can view the invitation but cannot RSVP.
- A WhatsApp message follows the guest's side. Never fall back to another connected number.
- A message stuck in "sending" becomes failed after 5 minutes. Never re-send it blindly, it may have arrived.
- Technical failures (service down, wrong API key) put the message back in the queue. They are not send results.
- No user-uploaded HTML or JS.

## Working agreement
- I install frameworks and packages. Give me the command, do not generate a skeleton.
- Deliver only new or changed files, with paths from the repo root. Name every file that overwrites an existing one and every file to delete.
- Each phase ships with: README, Postman collection, updated decisions, migrate and test commands, one conventional commit message and a manual test checklist.
- Always list what was verified and what was NOT verified. "Tests pass with faked HTTP" is not "works with real Google".
- Summarise and ask before coding when a phase has open product questions.
- Never commit or push. I run git.

## Decisions
- Each has an ID, one line, and a status: accepted (I confirmed it), proposed (waiting for me) or superseded.
- Do not reopen an accepted decision. If a change conflicts with one, say so and add a new entry.
