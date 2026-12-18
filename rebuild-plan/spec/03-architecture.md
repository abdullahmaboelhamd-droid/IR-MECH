# Architecture

Terms: [00-index.md](00-index.md). Tables: [05](05-data-model-core.md), [06](06-data-model-config.md).
Operations: [08](08-server-api.md). PC agent: [16](16-pc-agent.md), [17](17-pc-agent-safety.md).

## 1. Components

| Component | Runs on | Responsible for | Never does |
|---|---|---|---|
| Web app `apps/web` | Browser, installed PWA | Screens, offline cache, outbox, instant previews | Decide an authoritative value; hold a secret |
| Domain `packages/domain` | Inside recompute; web app for previews | Every business rule, pure functions, JSON fixtures | Any I/O |
| Database | Backend (Postgres) | Tables, RLS deny-by-default, role-checking functions | Trust a role the caller claims |
| Auth and Storage | Backend | Sessions; private buckets for drawings and reply pages | Public sign-up; public file links |
| Edge Functions | Backend | `recompute`, `sync-daily-report`, `push-send`, account admin, `agent_*` operations | Hold rules outside `packages/domain` |
| Scheduled jobs | Backend | Start Daily Report sync, recompute, push retries, retention | — |
| PC agent `agent/` | Office PC, every 15 min | `register-sync`, `make-irs`, `reply-comments`, `drawings-sync`, `health` | Interpret rules |
| Legacy IR generator | Inside the PC agent, behind one adapter | Make IR documents | Change without characterization tests |
| Daily Report reader `google/` | Owner's Google account | Return the Daily Report tabs as JSON | Write anything |
| Hosting | Cloudflare Pages | Serve the built app; preview builds use staging | Run business logic |
| CI | GitHub Actions, private repo | Checks, tests (local stack or staging), nightly backup | Deploy to production |

Backend deploys (migrations, functions) are run by the AI from the Owner's PC on a CLI session he
signed in himself (SP-6): to staging freely, to production only after gate approval (M-GATE). The
first production web deploy is WP-6.4, after its deploy approval; until then a merge to `main`
deploys nothing to production ([04](04-environments-accounts.md) A3); after it, a gated merge does.

## 2. Why one implementation of each rule

**Observed (legacy):** the same decision is made in several places that disagree. "The latest
revision of an IR" is computed five different ways, "is this a mechanical IR" five ways, and the
work type of an IR subject by five separate keyword classifiers; open work is computed by a
spreadsheet report, an Excel formula, a Python mirror and again in the browser, and these can
disagree. Hence AD-03: exactly one definition of each, in `packages/domain`.

## 3. Main data flows

**F1 Register sync** (every 15 minutes)
1. `register-sync` copies the register file (`paths.register_file`) to a local temporary file and
   reads the copy, because DC may have the original open.
2. If the file hash equals the last imported hash, it stops with outcome "unchanged".
3. It extracts every row of the project zone, all disciplines, only the columns listed in
   [09](09-rules-register.md).
4. It sends one import through an `agent_*` operation, with file hash and modified time.
5. The server validates it. An import that would remove or shrink more than the guard share of
   rows is held for `super_admin` (F6); otherwise it is stored and F5 starts, which derives `irs`
   and `ir_villas` from it.

**F2 Request to delivered IR package**
1. The user fills SCR-new-ir; `packages/domain` previews problems (unknown villa, missing floor).
2. The action enters the outbox with a client UUID and is sent when online.
3. The server checks role and input, applies the duplicate rule ([10](10-rules-ir-requests.md)),
   and stores the request as `queued` or `duplicate`, idempotent on the UUID.
4. `make-irs` claims queued requests (`claimed`), one claim per request.
5. The adapter runs the legacy generator (AD-08) with the IR form folder; the package is verified
   (no unfilled placeholders, valid PDFs, no leftovers from earlier runs).
6. Shadow: the package goes to a local comparison folder. Live: it is published atomically to the
   IR delivery folder (setting key in [16](16-pc-agent.md)), see [17](17-pc-agent-safety.md).
7. The agent reports `delivered` or `failed` with a plain reason; the requester is notified (F6).
8. DC takes the package from the delivery folder outside the app; it later appears in F1.

**F3 Code C loop**
1. After F1, recompute creates a `code_c_items` row (`awaiting_answer`) for each current revision
   with code C that has none, and notifies (F6).
2. `reply-comments` reads page one of the reply PDF, best effort, sends the text and uploads the
   page as [16](16-pc-agent.md) defines; with no text the item says "Comment not read yet - open
   the reply".
3. An allowed user ([02](02-roles-permissions.md)) answers `not_ready` or `resubmit_requested`.
4. A resubmit becomes a request for the next revision and follows F2 (`resubmitted` on delivery).
5. When the register shows a newer current revision, the item is `closed` ([11](11-rules-code-c.md)).

**F4 Daily Report sync** (schedule in [08](08-server-api.md))
1. A scheduled job starts `sync-daily-report`, which posts to the reader script with the token in
   the body; the script checks it, reads the tabs read-only and returns JSON.
2. The function validates the shape; on any error it keeps the last good data and records why.
3. It stores `civil_status` with the source time and starts F5 if anything changed.

**F5 Recompute**
1. Starts after an import, a Daily Report change, an admin setup change, on schedule, or when
   `super_admin` asks.
2. Loads register-derived IR states, civil status, rules and EV setup; runs `packages/domain`.
3. Writes every snapshot table and a `derived_runs` row in one transaction, so readers see the old
   set or the new set, never a mix.
4. Emits events for changes that notify (for example a new current Code C).

**F6 Notification**
1. An event (new Code C, request delivered or failed, news published, import held) writes
   `notifications` rows for its audience ([12](12-rules-notifications.md)) and `push_outbox` rows.
2. `push-send` sends Web Push, retries temporary failures and deletes dead subscriptions.
3. The in-app list shows every notification whether or not the push arrived.

## 4. Architecture decisions (fixed)

Not re-decided in any work package; changing one needs a decision record and Owner approval at a gate.

- **AD-01 New private repository.** All new code lives in a new private repository created by the
  Owner; the public repository only receives `rebuild-plan/` and keeps serving the legacy app until
  cutover; first act in the new repo: copy `rebuild-plan/` to `docs/`, then the private copy is the
  living spec. Why: code, settings and real-data fixtures must not be public. Rejected: building in
  the existing public repository.
- **AD-02 Stack.** Web app: React + TypeScript (strict) + Vite, installable offline-first PWA,
  hosted on Cloudflare Pages from the private repo. Backend: Supabase (Postgres with Row Level
  Security, Auth, Storage, Edge Functions, scheduled jobs). PC agent: Python on the Owner's office
  PC, started by Windows Task Scheduler. CI: GitHub Actions in the private repo. Everything on free
  plans. The Android wrapper is retired: the PWA is installed from the browser. Why: one typed
  language for app and rules, a real database with row security, no running cost. Rejected:
  Next.js (a signed-in offline app has nothing to server-render); Vercel's free plan
  (non-commercial terms); a spreadsheet as the database.
- **AD-03 One implementation of every business rule.** All rules live in one pure TypeScript
  package `packages/domain` (no I/O), driven by language-neutral JSON fixtures; the Edge Function
  `recompute` runs it and stores results in snapshot tables; the web app only displays results (it
  may import the package for instant previews, never for the authoritative value); the PC agent
  interprets nothing: it extracts and transports. Why: section 2. Rejected: rules copied into SQL,
  browser and Python.
- **AD-04 Repository layout.** `apps/web/`, `packages/domain/`, `supabase/migrations/`,
  `supabase/functions/`, `supabase/tests/`, `agent/` (Python), `google/` (Daily Report reader),
  `docs/` (spec, method, work, decisions, status, evidence), `fixtures/` (synthetic, committed),
  `fixtures-private/` (real snapshots, git-ignored, never committed). Why: spec, code and tests
  change together; real data has one ignored home. Rejected: one repository per component.
- **AD-05 Sign-in.** User name + password. Accounts are created only by `super_admin` in the admin
  console; no public sign-up, no anonymous write endpoint. Supabase email+password auth with a
  synthetic, never-emailed address derived from the user name; first sign-in forces a password
  change; reset by `super_admin`. SP-1 proves the synthetic address on day one; fallback: real
  email as the auth identity with a server-side user-name lookup. The role is read from `profiles`
  by a database helper, never from user-editable metadata. Self-service requests: OD-04 (default
  no). Why: staff sign in with a user name today and not all have a work email. Rejected: a shared
  PIN; public sign-up; email links.
- **AD-06 Access control in the database.** Every table has RLS enabled, deny by default. The web
  app uses only the public (anon) key plus the user's session. Privileged work happens only in
  Edge Functions or `security definer` functions that re-check the caller's role. The service-role
  key exists only as a server-side secret. Why: a rule in the database cannot be skipped by calling
  the API directly. Rejected: checks only in the UI.
- **AD-07 V1 network-drive bridge = PC agent.** One Python program on the Owner's office PC, the
  only component touching the network drive. Jobs: `register-sync`, `make-irs`, `reply-comments`,
  `drawings-sync`, `health`. It signs in as a dedicated `agent` account and calls only `agent_*`
  operations. Modes: `shadow` (reads company sources, writes NOTHING to them, IR packages go to a
  local comparison folder) and `live`. Runs every 15 minutes with a single-instance lock; every
  job is idempotent and supports `--dry-run`. Why: the drive is reachable only inside the office
  network. Rejected: a desktop window someone must keep open.
- **AD-08 IR documents by the proven legacy generator, wrapped.** A black box behind one adapter
  function, pinned by characterization tests (golden outputs for sample requests); copied into the
  private repo only after a secrets scan; rewritten only if tests prove it cannot be adapted; the
  adapter isolates its GUI-toolkit import (headless import) and its clock (injectable clock)
  without editing its logic. Why: it is the
  highest-risk piece to rewrite and it works today. Rejected: rewriting it first.
- **AD-09 Daily Report access in V1.** A minimal read-only Google Apps Script owned by the Owner
  returns the Daily Report tabs as JSON to the scheduled Edge Function `sync-daily-report`,
  authenticated by a long random token in the request body. SP-4 proves it. A robot
  (service-account) viewer is the V2 hardening. Why: needs no permission from anyone else.
  Rejected for V1: a service-account viewer (needs the sheet owner to share the sheet).
- **AD-10 Notifications.** In-app notification rows plus Web Push sent by the Edge Function
  `push-send` from an outbox table, with VAPID keys stored as function secrets. SP-3 proves
  delivery on a real iPhone (installed PWA) and a real Android phone before any feature depends on
  it. Why: alerts must not depend on the office PC. Rejected: sending push from the PC.
- **AD-11 Offline.** Cached reads and an outbox of user actions in IndexedDB; every action carries
  a client-generated UUID and server operations are idempotent on it; the user can see, retry and
  discard waiting actions; outboxes are per user. Why: site coverage is patchy and a resend must
  never create a second request. Rejected: a hidden queue where one failure blocks the rest.
- **AD-12 Drawings.** Private Storage bucket, files named by SHA-256, a catalogue table; the phone
  downloads a drawing only when opened, verifies the hash and keeps it for offline use. Why: the
  egress budget (NFR-08) and offline site use. Rejected: syncing the whole library to every phone.
- **AD-13 Environments.** `local` (demo data, no network), `staging` (a second free Supabase
  project + Cloudflare preview deployments), `production`. Automated tests MUST NOT run against
  production. Why: no test may touch real users or data. Rejected: one shared project.
- **AD-14 Recompute placement risk.** SP-2 proves a full recompute at three times today's data
  size fits Edge Function limits. Fallback (same code): run `packages/domain` from a scheduled
  GitHub Actions job. Why: function limits are the hard ceiling of the free plan (M-DOC).
  Rejected: Cloudflare Workers (per-call CPU limit far too small, M-DOC).
- **AD-15 Everything the Owner maintains is in the admin console.** Accounts, IR types, mapping
  keywords, open-work rules, earned-value setup (contract items, rates, activities, weights, status
  quantities, which codes count), contractors, news, data health. Every change is validated,
  audited (who, when, before, after) and reversible. The Owner never edits a database, a sheet or a
  file. Why: the Owner is not a programmer. Rejected: setup kept in spreadsheets and code.
- **AD-16 V2 seam.** The server contract for a register import is source-neutral. V2 replaces
  `register-sync` with a cloud job reading the register from a Google Sheet without changing
  tables, rules or screens ([24](24-v2-off-the-network-drive.md)). Why: leaving the network drive
  must be a small step. Rejected: an import shaped by the Excel file layout.

## 5. Trust boundaries

| Party | Trusted to | Not trusted to | Holds |
|---|---|---|---|
| Browser | Show data, collect input, preview | Anything it sends (all re-validated); its claimed role | Public key, user session, own cache |
| PC agent | Read company sources; in live mode write only to the IR delivery folder | Interpret rules; call non-`agent_*` operations | Agent password in the Windows credential store |
| Server | Permissions, rule results, state changes | — (still validates every input) | Service-role key, VAPID private key, Daily Report token |
| Reader script | Read the Daily Report | Write anything | Daily Report token |
| CI | Build, test, back up | Deploy to production; write to production | Read-only backup credential, backup passphrase |

## 6. Failure behaviour

| Failure | Users see | `super_admin` sees | Recovery |
|---|---|---|---|
| Office PC off | Requests "Waiting for the office PC (offline since <time>)"; register freshness ages | Agent heartbeat red after 30 min | Agent resumes; queued requests are processed oldest first |
| Network drive unreachable | Same as PC off for packages and register | Job outcome "drive unreachable" per run | Bounded retries; never a partial package ([17](17-pc-agent-safety.md)) |
| Backend paused or unreachable | Banner "Server unreachable - your actions are saved"; cached reads; outbox grows | Agent run log on the PC; heartbeat gap afterwards | Outbox and agent resend; a paused project is resumed by the Owner ([04](04-environments-accounts.md)) |
| Phone offline | "Offline" label; data ages; outbox count | Nothing | Outbox sends on reconnect |
| Daily Report unreadable | Daily Report freshness amber or red; last good open work stays | Sync failure with cause (token, changed layout, script) | Fix, next sync; last good data is never overwritten by a failed read |
