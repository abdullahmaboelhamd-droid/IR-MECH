# Product scope, success criteria and non-functional requirements

Terms: [00-index.md](00-index.md). Architecture: [03-architecture.md](03-architecture.md).

## 1. Purpose

SouthMech lets a mechanical site team request Inspection Requests (IRs) from a phone, follow them
through Document Control and the consultant, answer Code C returns, and see open work, progress and
earned value per villa. It replaces the legacy app and its spreadsheet back end with one tested set
of rules, real accounts and an admin console, while the company sources stay where they are.
Success criteria: section 4.

## 2. Users and what each needs

| User (role) | Needs |
|---|---|
| Site engineer (`engineer`) | Request IRs in under a minute on site, also offline; follow own requests; answer Code C; find open work and drawings. |
| Manager (`manager`) | Everything an engineer does ([OD-09](25-owner-decisions.md)); everyone's history; progress, earned value, ranking ([OD-10](25-owner-decisions.md)). |
| Viewer (`viewer`) | Read status, open work, map, villas, drawings, news. Never writes. |
| Owner (`super_admin`) | Maintain accounts, lists, rules and EV setup; see data health; approve held imports. |
| Document Control | Not an app user. Receives IR packages in the IR delivery folder exactly as today. |
| PC agent (`agent`) | Service identity: transports data between the network drive and the server ([16](16-pc-agent.md)). |

## 3. Legacy capability inventory

Every legacy capability is accounted for. "Replaced" means the need stays but the mechanism changes.
**Observed (legacy)** descriptions only; the V1 column is the decision.

| # | Legacy capability (Observed) | V1 decision | Spec |
|---|---|---|---|
| 1 | Sign-in overlay with user name and password | V1: SCR-sign-in | [18](18-screens-field.md), [02](02-roles-permissions.md) |
| 2 | Settings: connection and access card | Out: replaced by SCR-sign-in (AD-05) | [02](02-roles-permissions.md), [18](18-screens-field.md) |
| 3 | Account request on sign-in screen; admin review of requests | OD-04 (default out) | [02](02-roles-permissions.md), [20](20-admin-console.md) |
| 4 | Home: greeting, four counters, quick actions, recent activity | V1: SCR-home | [18](18-screens-field.md) |
| 5 | Shell: bottom bar on phones, sidebar on desktop, More menu, badges | V1 | [18](18-screens-field.md), [21](21-design-system.md) |
| 6 | New IR: villas with ranges and twins, works with floors, contractor, stage, large-send confirm | V1: SCR-new-ir | [18](18-screens-field.md), [10](10-rules-ir-requests.md) |
| 7 | Attachment preview from New IR | V1: inside SCR-new-ir / SCR-drawings | [18](18-screens-field.md), [19](19-screens-insight.md) |
| 8 | Request history and on-phone send queue | V1: SCR-history, SCR-outbox | [18](18-screens-field.md) |
| 9 | Code C list; answers resubmit / not ready | V1: SCR-code-c | [18](18-screens-field.md), [11](11-rules-code-c.md) |
| 10 | News page; news typed in the sheet | V1: SCR-news, written in SCR-admin-news | [19](19-screens-insight.md), [20](20-admin-console.md) |
| 11 | Financial progress (earned value by level and month) | V1 reworked: SCR-earned-value | [19](19-screens-insight.md), [14](14-rules-earned-value.md) |
| 12 | Contractor ranking (amount and quality) | V1: SCR-contractors | [19](19-screens-insight.md), [15](15-rules-progress.md) |
| 13 | Villa progress: facts, done %, open / sent / finished / not open, comments | V1: SCR-villa | [19](19-screens-insight.md), [13](13-rules-open-work.md) |
| 14 | Project: villa types, details, bathrooms | V1: SCR-project-info | [19](19-screens-insight.md) |
| 15 | Site map: filters, find, zoom, villa panel | V1: SCR-map | [19](19-screens-insight.md) |
| 16 | Open work by work and floor | V1: SCR-open-work | [19](19-screens-insight.md), [13](13-rules-open-work.md) |
| 17 | Drawings library and PDF reader | V1: SCR-drawings (AD-12) | [19](19-screens-insight.md) |
| 18 | Settings: notifications, about, sign out | V1: SCR-settings | [18](18-screens-field.md) |
| 19 | Demo mode with fake local data | Replaced: `local` environment demo fixture | [04](04-environments-accounts.md) |
| 20 | Android wrapper app | Out (AD-02): PWA installed from the browser | [23](23-migration-cutover.md) |
| 21 | Server: configuration and lists (types, floors, contractors, stages, villas) | V1: tables + SCR-admin-lists | [05](05-data-model-core.md), [20](20-admin-console.md) |
| 22 | Server: sign-in and session | V1 (AD-05) | [07](07-security.md), [08](08-server-api.md) |
| 23 | Server: submit requests; history | V1 | [08](08-server-api.md), [10](10-rules-ir-requests.md) |
| 24 | Server: PC request queue (pending, mark, archive) | V1: `agent_*` operations | [08](08-server-api.md), [16](16-pc-agent.md) |
| 25 | Server: Code C notices, answers, resubmit queue | V1 | [08](08-server-api.md), [11](11-rules-code-c.md) |
| 26 | Server: Daily Report read | V1 (AD-09) | [08](08-server-api.md), [13](13-rules-open-work.md) |
| 27 | Server: stores results the PC computed (open work, villas, progress, EV) | Replaced: computed by recompute (AD-03) | [13](13-rules-open-work.md)-[15](15-rules-progress.md) |
| 28 | Server: project info and map geometry | V1: reference tables | [06](06-data-model-config.md), [19](19-screens-insight.md) |
| 29 | Server: phone subscriptions, push relay, dead-phone removal | Replaced: push-send (AD-10) | [12](12-rules-notifications.md) |
| 30 | Drawings service: upload, publish, library, file | V1 (AD-12) | [06](06-data-model-config.md), [16](16-pc-agent.md) |
| 31 | PC job: make IR packages from queued requests | V1: `make-irs` (AD-08) | [10](10-rules-ir-requests.md), [16](16-pc-agent.md) |
| 32 | PC job: read register for duplicates, Code C, per-villa IR detail | V1: `register-sync` + recompute | [09](09-rules-register.md), [16](16-pc-agent.md) |
| 33 | PC job: read consultant comments from reply PDFs | V1: `reply-comments`, best effort | [11](11-rules-code-c.md), [16](16-pc-agent.md) |
| 34 | PC job: drawings sync | V1: `drawings-sync` | [16](16-pc-agent.md) |
| 35 | PC job: news check and push sending | Replaced: server notifications | [12](12-rules-notifications.md) |
| 36 | PC job: open-work report, workbook and cross-check | Replaced: recompute | [13](13-rules-open-work.md) |
| 37 | PC job: earned value and progress calculation | Replaced: recompute, model reworked | [14](14-rules-earned-value.md), [15](15-rules-progress.md) |
| 38 | PC job: three daily PDF reports | OD-03 (default out) | [23](23-migration-cutover.md) |
| 39 | PC job: register audit workbook | Replaced: SCR-admin-data-health | [09](09-rules-register.md), [20](20-admin-console.md) |
| 40 | Desktop bridge window; light Code C run; dry-run flag; hourly schedule | Replaced: agent schedule, shadow mode, `--dry-run` | [16](16-pc-agent.md), [17](17-pc-agent-safety.md) |
| 41 | EV setup, keyword guide and open-work rules kept in sheets and formulas | V1: admin console (AD-15) | [20](20-admin-console.md) |
| 42 | The app's Google Sheet as database | Replaced: Postgres; data migrated | [05](05-data-model-core.md), [23](23-migration-cutover.md) |
| 43 | Generator window: paste rows, manual resubmit list, IR type editor, register test | Replaced: requests in SCR-new-ir; resubmits only from SCR-code-c answers (BR-MAKE-09, used by `super_admin` too); types in SCR-admin-lists; register check by `doctor` (AG-55) and SCR-admin-data-health | [10](10-rules-ir-requests.md), [17](17-pc-agent-safety.md), [20](20-admin-console.md) |

Rows marked OD stay out of V1 until the Owner answers otherwise. A legacy capability found later
that is not in this table is added here before any work on it.

## 4. Success criteria

- **SC-01** Every row marked V1 or Replaced has passing acceptance tests ([22](22-test-catalogue.md))
  and is PROVEN-LIVE on staging before its gate.
- **SC-02** The parallel run ([OD-14](25-owner-decisions.md)) ends with zero unexplained differences
  in IR state per villa and IR type, open work, and the Code C list.
- **SC-03** With the office PC on, a request entered on a phone is a verified IR package in the
  delivery folder within 20 minutes (one agent cycle plus processing).
- **SC-04** With the office PC on, a new current Code C reaches subscribed phones within 20 minutes
  of the register file changing.
- **SC-05** The Owner does every AD-15 maintenance task in the admin console, with no database,
  sheet or file edit, in a recorded UAT session at G5.
- **SC-06** All services stay on free plans and within the NFR-08 budgets for the first full month
  after cutover.
- **SC-07** Secret scan and real-data check pass on every commit of every repository.
- **SC-08** No business rule exists outside `packages/domain` (audit at G2, G4 and G6).

## 5. Non-functional requirements

- **NFR-01 Devices.** The app MUST work as an installed PWA on iPhone (Safari) and Android (Chrome),
  current and previous major OS release, and in current desktop Chrome, Edge, Safari and Firefox,
  from 360x640 up. Proven on one real iPhone and one real Android phone at G4.
- **NFR-02 Performance** (reference: Lighthouse mobile profile plus one real mid-range Android
  phone). Installed start to usable Home from cache ≤ 2 s; first visit Largest Contentful Paint
  ≤ 2.5 s; interaction response ≤ 200 ms; initial JavaScript ≤ 200 KB compressed, each further
  route ≤ 100 KB; server reads p95 ≤ 1 s, writes p95 ≤ 2 s on staging; map pan and zoom ≥ 30 frames
  per second with every villa drawn. Measured in CI and recorded at G4.
- **NFR-03 Offline.** After one online sign-in, every read screen MUST open offline with its last
  data and its age. Writes go to the outbox (AD-11) and are sent when online; the server re-checks
  each on arrival and a refusal shows its reason in SCR-outbox. Drawings opened before stay
  available. Sign-in needs a connection. A new app version MUST NOT lose outbox entries.
- **NFR-04 Office PC off.** Reading, requests, Code C answers, news, Daily Report sync and
  notifications not needing the PC MUST keep working; requests wait as `queued` with no loss. When
  the agent heartbeat is older than 30 minutes (`agent.stale_after_minutes`), queued requests show
  "Waiting for the office PC (offline since <time>)" and the admin console shows the agent in red.
- **NFR-05 Freshness.** Every screen showing imported or derived data MUST show the time of its
  source ("Register as of", "Daily Report as of", "Calculated at"), amber after 2 hours and red
  after 24 hours by default (`freshness.amber_hours`, `freshness.red_hours`). Why: site decisions
  are made from this data, and an old figure that looks current leads to wrong requests.
- **NFR-06 Accessibility.** WCAG 2.2 AA contrast; touch targets ≥ 44x44 CSS px; every control
  labelled; keyboard use on desktop with visible focus; pinch-zoom never disabled; reduced motion
  respected; state never shown by colour alone. Automated check: zero serious or critical
  violations per route and state. Details in [21](21-design-system.md).
- **NFR-07 Capacity.** 100 accounts, 30 people active in the same 15 minutes and three times
  today's data (SP-2) MUST meet NFR-02 and NFR-08. Load-tested on staging with synthetic data
  before G4.
- **NFR-08 Free-plan budgets.** Each resource MUST stay under half its free limit; above 70 % the
  admin console alerts `super_admin`, who gets a written plan from the AI. Limits below were read
  from vendor pages in December 2026: verify against the vendor's current documentation before
  use (rule M-DOC).

| Resource | Free limit | Budget | Main risk |
|---|---|---|---|
| Database size | 500 MB | 250 MB | Register rows and history; OD-15 |
| File storage | 1 GB | 500 MB | Drawings (about 110 PDFs, about 250 MB today) |
| Egress per month | 5 GB | 2.5 GB | Drawings: one user opening all once is about 250 MB |
| CI minutes per month (private repo) | 2,000 | 1,000 | Test runs |
| Hosting builds per month | 500 | 250 | Preview builds |

  Drawings are downloaded only when opened, hash-checked and kept on the device (AD-12); there is
  no "download all". Production MUST NOT sit idle long enough to be paused (scheduled jobs keep it
  active). On the first working day of each month the AI asks the Owner to read the vendor usage
  pages; the figures are recorded on SCR-admin-data-health.
- **NFR-09 Backup.** A nightly scheduled CI job in the private repository MUST export the
  production database, encrypted, kept at least 30 days (artifact retention limits: M-DOC).
  Storage files are not exported: they are re-created from company sources. Before G6, and every
  3 months after, the latest export is restored into staging and row counts plus 20 sampled
  records are compared with production; the result is filed as evidence.
- **NFR-10 Observability.** Without a developer, `super_admin` MUST see on SCR-admin-data-health:
  agent heartbeat and last outcome per job; last register import (applied or held); last Daily
  Report sync; last recompute; push failures and refused outbox actions in the last 7 days; usage
  against NFR-08; unmapped subjects and current-revision disagreements. Each problem shows a plain
  cause and next step.
- **NFR-11 Localisation readiness.** All interface text comes from a string catalogue; dates and
  numbers are formatted by the platform in the project time zone (`project.time_zone`); layout uses
  start/end, not left/right; Arabic data shows with automatic direction; inputs accept Arabic-Indic
  digits. Language choice: [OD-05](25-owner-decisions.md).
- **NFR-12 Privacy.** The app stores only name, user name, role and the person's actions: no email,
  phone or location. No analytics or third-party trackers; fonts and libraries are self-hosted.
  Real data never enters the public repository, screenshots or committed fixtures. Retention:
  [OD-15](25-owner-decisions.md). No real company data is imported before [OD-02](25-owner-decisions.md)
  is answered.
- **NFR-13 Time.** Times are stored in UTC from the server clock and shown in the project time zone
  (`project.time_zone`, a setting), never the device's.
- **NFR-14 Security.** All of [07-security.md](07-security.md) applies in addition to this list.
