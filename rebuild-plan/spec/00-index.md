# Spec index, glossary and ID schemes

This is the map of the whole plan. Read it first in any session that touches the spec. If a term in
any file is unclear, it is defined here; if it is not here, add it here (one line) before using it.

## 1. Every file and its purpose

Paths are relative to `rebuild-plan/` (in the new private repository: `docs/`, see AD-01 in
[03-architecture.md](03-architecture.md)).

| File | Purpose |
|---|---|
| [README.md](../README.md) | Owner start page: what this is, the first message to paste to the AI, reading map |
| [AGENTS.md](../AGENTS.md) | Binding rules for the AI: session protocol, hard rules, where things live |
| [method/01-orchestration.md](../method/01-orchestration.md) | Main session is orchestrator only; sub-agent workflow; briefs; DECIDED block |
| [method/02-spec-driven-loop.md](../method/02-spec-driven-loop.md) | The 12-step loop for every work package; definition of done |
| [method/03-owner-decisions-and-gates.md](../method/03-owner-decisions-and-gates.md) | Decisions first; gate reports; talking to a non-programmer; estimates |
| [method/04-evidence.md](../method/04-evidence.md) | PROVEN-LIVE / PROVEN-BY-TEST / NOT PROVEN; evidence files; status list |
| [method/05-testing.md](../method/05-testing.md) | Test design from requirements; levels; data; environments; bug reports |
| [method/06-ui-verification.md](../method/06-ui-verification.md) | Demo data, state matrix, viewports, themes, sweeps, fresh audit, fix rounds |
| [method/07-ui-glitch-guards.md](../method/07-ui-glitch-guards.md) | Known UI glitch classes, each with a guard and how it is caught |
| [method/08-code-and-repo-rules.md](../method/08-code-and-repo-rules.md) | Branches, commits, file-size limits, dependencies, secrets, docs in repo |
| [method/09-instruction-cleanup.md](../method/09-instruction-cleanup.md) | Retiring the old instructions and notes; keep / rewrite / retire |
| [spec/00-index.md](00-index.md) | This file: index, glossary, ID schemes |
| [spec/01-product-scope.md](01-product-scope.md) | Purpose, users, legacy inventory, V1 scope, success criteria, NFR-nn |
| [spec/02-roles-permissions.md](02-roles-permissions.md) | Roles, permission matrix, account rules BR-ACC-nn |
| [spec/03-architecture.md](03-architecture.md) | Components, data flows, AD-01..AD-16, trust boundaries, failure table |
| [spec/04-environments-accounts.md](04-environments-accounts.md) | Environments; accounts the Owner creates (AI-guided); secrets placement |
| [spec/05-data-model-core.md](05-data-model-core.md) | Core tables: people, villas, register, IRs, requests, Code C, notifications |
| [spec/06-data-model-config.md](06-data-model-config.md) | Config, earned-value, drawings, audit and operations tables; storage buckets |
| [spec/07-security.md](07-security.md) | Security and privacy requirements SEC-nn; RLS policy matrix; verification |
| [spec/08-server-api.md](08-server-api.md) | API-<name> operations and Edge Functions; scheduled jobs; idempotency; errors |
| [spec/09-rules-register.md](09-rules-register.md) | Register import, IR identity, current revision, mapping to villa and IR type |
| [spec/10-rules-ir-requests.md](10-rules-ir-requests.md) | Request lifecycle, duplicates, IR package creation and delivery, resubmits |
| [spec/11-rules-code-c.md](11-rules-code-c.md) | Code C lifecycle and comment extraction |
| [spec/12-rules-notifications.md](12-rules-notifications.md) | Notification triggers, audiences, wording, push delivery |
| [spec/13-rules-open-work.md](13-rules-open-work.md) | Civil status, open-work rule format, open-work evaluation |
| [spec/14-rules-earned-value.md](14-rules-earned-value.md) | Earned-value model and calculation |
| [spec/15-rules-progress.md](15-rules-progress.md) | Progress figures and contractor ranking |
| [spec/16-pc-agent.md](16-pc-agent.md) | V1 PC agent: jobs, contracts, settings, scheduling |
| [spec/17-pc-agent-safety.md](17-pc-agent-safety.md) | Shadow/live modes, publish protocol, failure handling, legacy coexistence |
| [spec/18-screens-field.md](18-screens-field.md) | Sign-in, home, new IR, history, outbox, Code C, notifications, settings |
| [spec/19-screens-insight.md](19-screens-insight.md) | Map, villa, open work, progress, earned value, contractors, drawings, news |
| [spec/20-admin-console.md](20-admin-console.md) | `super_admin` pages: accounts, lists, mapping, rules, EV, news, health, audit |
| [spec/21-design-system.md](21-design-system.md) | Tokens, components, wording, accessibility, motion, PWA install |
| [spec/22-test-catalogue.md](22-test-catalogue.md) | Acceptance-test catalogue, parity run, UAT script, golden data |
| [spec/23-migration-cutover.md](23-migration-cutover.md) | Data migration, parallel run, cutover, rollback, retiring legacy pieces |
| [spec/24-v2-off-the-network-drive.md](24-v2-off-the-network-drive.md) | What V2 changes and what V1 does now to make V2 a small step |
| [spec/25-owner-decisions.md](25-owner-decisions.md) | Open questions for the Owner OD-nn, multiple choice, recommended first |
| [work/00-index.md](../work/00-index.md) | Phases, gates, dependency order, how to pick the next work package |
| [work/phase-0-safety-setup.md](../work/phase-0-safety-setup.md) | WP-0.x: safety, instruction cleanup, legacy inventory, decisions |
| [work/phase-1-foundations.md](../work/phase-1-foundations.md) | WP-1.x: accounts, repo, environments, CI, spikes SP-1..SP-6 |
| [work/phase-2-data-rules.md](../work/phase-2-data-rules.md) | WP-2.x: schema, auth, RLS, domain rules with fixtures |
| [work/phase-3-pc-agent.md](../work/phase-3-pc-agent.md) | WP-3.x: PC agent in shadow mode, imports, parity |
| [work/phase-4-app.md](../work/phase-4-app.md) | WP-4.x: screens on demo data, then real data read-only, then writes |
| [work/phase-5-admin-ev.md](../work/phase-5-admin-ev.md) | WP-5.x: admin console, earned-value rework |
| [work/phase-6-cutover.md](../work/phase-6-cutover.md) | WP-6.x: parallel run, cutover, retirement |
| [templates/STATUS.md](../templates/STATUS.md) | The single status file the AI updates at the end of every session |
| [templates/WORK-BRIEF.md](../templates/WORK-BRIEF.md) | Brief handed to one sub-agent for one job |
| [templates/GATE-REPORT.md](../templates/GATE-REPORT.md) | Plain-language gate report with evidence labels |
| [templates/DECISION-RECORD.md](../templates/DECISION-RECORD.md) | Record of one decision: need, options, choice, reason |
| [templates/TEST-CASE.md](../templates/TEST-CASE.md) | One test case, naming the BR / AC / SEC it proves |
| [templates/BUG-REPORT.md](../templates/BUG-REPORT.md) | Area-tagged title, Steps, Actual Result, Expected Result, evidence, severity |

No file outside this map may be created in `rebuild-plan/`. In `docs/` of the private repository
the only additions are the status, decision, work and evidence files that
[AGENTS.md](../AGENTS.md) defines.

## 2. Glossary

Working terms (how the work is run):

| Term | Meaning |
|---|---|
| Owner | The human who owns the product, answers business questions and approves gates. Not a programmer. |
| Orchestrator | The AI's main session. Plans, delegates, verifies evidence, talks to the Owner. Never builds. |
| Scout / Builder / Tester / Auditor / Fixer | Sub-agent roles, one job each ([method/01](../method/01-orchestration.md)). |
| Gate | Checkpoint `G0`..`G6` where the Owner approves from a plain-language report with evidence. |
| Spike | A tiny throwaway proof of one risky assumption, with a written result (`SP-n`). |
| Work package | One unit of work `WP-<phase>.<n>`, run through the 12-step loop. |
| Legacy | The existing system: public web app, the private "IR App" package, the app's own Google Sheet used as a database, two Apps Scripts, the hourly PC job, the Android wrapper. |
| Observed (legacy) | A fact about what the legacy does. Evidence only, never a requirement by itself. |
| V1 / V2 | V1: the PC agent bridges the network drive. V2: sources moved online, PC agent removed. |
| Demo data | Invented data covering every UI state; the only data allowed on screenshots. |

System terms:

| Term | Meaning |
|---|---|
| PC agent | The V1 Python program on one office PC; the only component that touches the network drive. |
| Shadow / Live | PC agent modes. Shadow reads company sources and writes nothing to them; live may publish. |
| Company sources | Owned by the company, never replaced by the app: the register file, the Daily Report, consultant reply PDFs, the IR delivery folder, the IR form folder (template and attachment drawings). |
| Recompute | The Edge Function that runs `packages/domain` and stores results in snapshot tables. |
| Snapshot | A stored, timestamped result of recompute (open work, progress, earned value). |
| Outbox | The per-user list on the phone of actions waiting to reach the server ([AD-11](03-architecture.md)). |
| Role | One of `viewer`, `engineer`, `manager`, `super_admin`; service identity `agent` ([02](02-roles-permissions.md)). |
| Freshness | The age of the source behind a screen's data, always shown (NFR-05 in [01](01-product-scope.md)). |

Domain terms:

| Term | Meaning |
|---|---|
| IR | Inspection Request. One IR has a base number and revisions (Rev00, Rev01, ...). |
| IR type | A kind of mechanical inspection (for example "drainage riser"), with the wording printed on the IR and its attachment steps (`ir_types`). |
| IR package | The documents the PC agent makes for one request: the IR form plus attachment drawings. |
| Current revision | The one revision of an IR base number that counts now; defined once in [09](09-rules-register.md). |
| Reply code | Consultant decision on a revision: A or B approved, C returned with comments, D rejected; none yet = pending. |
| Code C item | A current revision returned with code C that needs the site's answer: resubmit, or not ready. |
| DC | Document Control, the department that registers IRs and sends them to the consultant. |
| Register | DC's Excel binary workbook listing every IR revision. Source of truth for IR status. |
| Daily Report | Company Google Sheet with civil-works progress per villa. |
| Villa | One villa number (text, for example `101` or `101A`). |
| Villa type | One house design; villas of a type share drawings and contract items (`villa_types`). |
| Twin | Two villa numbers built as one building; linked as a pair; for twin types two villa numbers make one contract unit. |
| Mirror | A villa built as the mirror image of its type; it uses the base type's drawings. |
| Floor | The level a request or drawing applies to, from the `floors` list (for example Ground, First, Roof). |
| Request stage | What the requester says the work has reached, picked from `request_stages` (for example "installation"). Legacy name: "weight". |
| Contractor | Who did the work, picked on each request (`contractors`); used for ranking. |
| Work | A piece of mechanical work per villa and floor that needs its own IR; the unit of open work; hangs off IR types. |
| Prerequisite | A condition before a work can be open: a civil item "done" in the Daily Report, or a qualifying IR. |
| Open work | A villa x work whose prerequisites are all met and which still has no IR. |
| Contract item | One priced line of the bill of quantities for a villa type (`boq_items`). |
| Activity | An earned-value step of contract work (for example "Pipes / Ground / Wet area"), proved by IR types (`ev_activities`). |
| Status quantity | Cumulative quantity of a contract item in a periodic status entered by `super_admin` ([14](14-rules-earned-value.md)). |
| Earned value (EV) | Value of contract work counted as done, from IR approvals and status quantities. |

## 3. ID schemes

| Kind | Format | Defined in |
|---|---|---|
| Architecture decision (fixed) | `AD-nn` | [03](03-architecture.md) |
| Success criterion | `SC-nn` | [01](01-product-scope.md) |
| Non-functional requirement | `NFR-nn` | [01](01-product-scope.md) |
| Security requirement | `SEC-nn` | [07](07-security.md) |
| Business rule | `BR-<AREA>-nn`; AREA = REG, MAP, REQ, MAKE, CC, NOT, OW, EV, PRG, DRW, ACC | [09](09-rules-register.md)-[15](15-rules-progress.md); ACC in [02](02-roles-permissions.md) |
| Screen; its acceptance criteria | `SCR-<kebab-name>`; `AC-<SCR name>-nn` | [18](18-screens-field.md)-[20](20-admin-console.md) |
| API operation | `API-<name>` | [08](08-server-api.md) |
| PC agent requirement | `AG-nn` | [16](16-pc-agent.md) AG-01..29, [17](17-pc-agent-safety.md) AG-30..59, [23](23-migration-cutover.md) AG-60..79, [24](24-v2-off-the-network-drive.md) AG-80..89 |
| Design requirement | `DS-nn` | [21](21-design-system.md) |
| Owner decision (open) | `OD-nn` | [25](25-owner-decisions.md) |
| Method rule | `M-<SHORT>`, for example `M-DOC`, `M-ORCH`, `M-200` | [method/](../method/01-orchestration.md) |
| Spike | `SP-n` | [work/phase-1](../work/phase-1-foundations.md) |
| Work package | `WP-<phase>.<n>` | [work/](../work/00-index.md) |
| Gate | `G0`..`G6`, one per phase | [work/00](../work/00-index.md) |
| Test case | `T-<AREA>-nnn`, naming the BR / AC / SEC it proves | [22](22-test-catalogue.md) |

Every business rule has exactly these fields: **Statement** (one testable sentence); **Observed
(legacy)** (what the old code or sheet does, with the legacy file name, no line numbers);
**Status**: `CONFIRM` (Owner confirms in plain words before build), `FIXED` (decided by this plan)
or `OPEN` (points to an OD-nn); **Examples** (a small table with at least one positive and one
negative case, usable as a test vector). Legacy behaviour is evidence, never authority.

IDs are never reused or renumbered: a withdrawn requirement keeps its ID with the word WITHDRAWN and
a reason, because tests, evidence and decisions point at IDs.
