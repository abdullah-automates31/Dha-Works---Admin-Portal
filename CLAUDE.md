# CLAUDE.md

Guidance for Claude Code (claude.ai/code) in this repository: the **DHA Works admin portal** (Next.js 16, TypeScript). It was split from `apps/admin` of [DHA-Works-Platform](https://github.com/abdullah-automates31/DHA-Works-Platform) on 15 Nov 2026 with its history. The database, worker app and product documents stay in that repository; read `README.md` first.

## Rules that must not be broken

- **Never the service-role key** in this app or its environment. The portal acts as the signed-in staff member; the database decides what is allowed.
- **Every page and server action calls `requireAdmin()`** (layout and actions) or `requireSession()` for reads that the database checks again. New admin database functions live in the platform repository and need `is_admin()`, an audit row and tests there.
- No `select('*')`. Lists are paged. Signed URLs are short-lived (5 minutes). Forms use `ActionForm` (it keeps typed text across a refusal or the code page). Database refusals go through `refusal()` in `src/lib/action.ts`, which turns "confirm with a new code" into a redirect to `/confirm`.
- Security headers and the nonce CSP are built in `src/proxy.ts` and `src/lib/security-headers.ts`; do not add inline scripts or loosen `script-src`.
- Sign-in: password, Turnstile (server-side), then a six-digit code emailed by the platform Edge Function `admin-2fa` (`admin_verify_code`, migration 0055; the authenticator app of 0052 is no longer used and `/signin/enroll` is gone). The code is asked only at sign-in (platform migration 0060) and the sign-in lasts 2 days, then a new code is needed (0110; the limit lives in the database). No idle logout, no authenticator app; only the owner changes this. With `ADMIN_SIGNIN_TICKETS=on` the Turnstile check runs in the Edge Function `admin-signin-ticket` instead of the portal. A production build without `TURNSTILE_SECRET_KEY` refuses every sign-in.
- Never print or commit secrets. Only `.env.example` is committed. Do not weaken a security rule to make something work: stop and explain.

## Commands

`npm install`, `npm run dev`, `npm run typecheck`, `npm run lint`, `npm test`, `npm run build`. Build needs `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (placeholders are fine, see `.github/workflows/ci.yml`).

## Database types

`vendor/supabase/database.types.ts` is generated in the platform repository and copied here with `npm run types:sync -- <file>`. Never hand-edit it. When a database change adds or renames an RPC the portal calls, sync the types in the same commit as the portal change.

## Working agreements

A tested portal change goes straight to `main` (owner, 22 Dec 2026); a push deploys on Vercel. The same change goes into `apps/admin` on the platform repository's `dev`. A change that needs a new migration waits until that migration is on DEV; `db push`, function deploys and secrets need the owner's yes each time. Keep the platform repository's `docs/ADMIN-PORTAL.md` in step when behaviour changes (this repository keeps a copy in `docs/`).

## Rules for new code

- Reads of people go through the `admin_*` functions, never `from('profiles')`.
- A detail loader uses `missingOrThrow` (`lib/status.ts`); a count loader returns null on an error and the list shows "Not loaded" (`failed` on `EmptyRow` / `PagerBar`).
- A settings form sends the values it showed; a hand-written form uses `useKeepTyped`, and `useKeptNotice` when it can leave the page after a success.
- **An unsafe report sent without a call** ("Alert DHA only" in the customer app) must never tell staff to phone the customer first. The portal recognises it by its sentence (`isQuietAlert` in `src/features/reports/rules.ts`; the sentence is `unsafe_report_alert_only` in the customer app): change both together.
- Never run `npm audit fix` in the platform repository (it moves the Expo packages); here update one package at a time and run the checks.
- A stored document is shown with `DocFile`. A link to a person's jobs uses the person's ID (`features/jobs/filters.ts`), never the name.
- A menu, tab, filter or page link contains `<LinkPending />`, so a click reacts at once (guard in `lib/phoneLayout.test.ts`); a slow part of a page gets its own `Suspense`.

## State (23 Dec 2026)

- Live on Vercel: https://dhaworks-admin-portal.vercel.app (project `dhaworks-admin-portal`), built from `main`; portal code at `a9dfed1` (only documents after it). The DEV database has the platform migrations up to 0147; the portal needs no change for 0140 to 0147. There is no production database: the live portal shows DEV data (fake).
- Sign-in with the emailed code works (Brevo IP blocking was switched off on 18 Nov). `ADMIN_SIGNIN_TICKETS` is on in Vercel since 20 Dec; a password sign-in with the database hook on is not confirmed yet.
- Tests: 275 pass and 2 are skipped here (they read platform files); 294 in the platform copy.
- Pull requests #1 and #2 of this repository are old and stay open: #1 is the screenshot check, which is off.
- **This copy deliberately lacks the dues screenshot check** in `features/dues`: apply patches from the platform repository, never copy whole files.
- There is no `.env` here: a local build needs placeholder `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
- Full history: `docs/HANDOVER.md` section 0 and `docs/ADMIN-PORTAL.md` in the platform repository.
