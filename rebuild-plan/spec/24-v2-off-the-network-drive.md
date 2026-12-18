# 24. V2: off the network drive

V2 moves the company sources online so that no program has to run on an office PC. It is outside
V1 ([01](01-product-scope.md)) and starts only when the Owner has the agreements in section 2. V1
must make it a small step: one cloud job replaces one agent job, and nothing else moves
([AD-16](03-architecture.md)). IDs: AG-80..89.

## 1. What moves online

| Source | V1 (PC agent, [16](16-pc-agent.md)) | V2 | Replaces |
|---|---|---|---|
| DC register | Excel binary workbook on the network drive | A Google Sheet that DC itself maintains as its master | `register-sync` |
| IR delivery (only if DC agrees) | delivery folder on the network drive | an online folder DC watches | `make-irs` publishing |
| Consultant replies (only if agreed) | reply folders on the network drive | an online folder | `reply-comments` |
| Attachment drawings | the attachment tree (`paths.attachments_folder`: the generator's own folder or the network drive, WP-0.3) | upload in the admin console or an online folder | `drawings-sync` |
| Daily Report | the Owner's read-only script (AD-09) | a robot (service-account) viewer | AD-09 reader |

## 2. What the Owner must obtain before V2 starts

Each item in writing (an email is enough), filed as a decision record:
1. DC agrees to keep the register as a Google Sheet as its own master, not a copy, one row per IR
   revision as today, with stable column headers (the aliases of [09](09-rules-register.md)).
2. DC gives a robot account read-only access to that sheet; nobody in the app gets edit access.
3. The company's IT or document policy approves keeping the register (and, if moved, packages and
   replies) in Google storage; [OD-02](25-owner-decisions.md) is extended to cover it.
4. If delivery moves: DC names the online folder it will watch and accepts the same package format;
   the robot gets write access to that folder only.
5. If replies move: who stores consultant replies online, where, and under which file names.
6. A switch date after which the Excel register is no longer edited. Why: two registers edited at
   once give two truths, and no import rule can reconcile them.

## 3. What changes and what MUST NOT

- **AG-80** `register-sync` is replaced by a scheduled cloud job that reads the sheet with the robot
  account and delivers the same normalised rows ([09](09-rules-register.md)) through the same import
  operations with `source = cloud_sheet`, the same import guard and the same header aliases. Its
  fingerprint is the SHA-256 of the canonical rows, since there is no file. Sheet access, limits and
  authentication: verify against the vendor's current documentation (M-DOC).
- **AG-81** Unchanged: tables, business rules in `packages/domain`, screens, roles, RLS and the
  import contract. If V2 seems to need a change to any of these, that is a V1 defect: record it and
  fix it in V1 first, then continue V2.
- **AG-82** `make-irs` moves only when delivery is online. The generator's core needs only the
  Python standard library, so it runs in a scheduled cloud runner (the GitHub Actions route of
  AD-14; Edge Functions do not run Python) with the same adapter, verification and publish rules
  ([17](17-pc-agent-safety.md)). A spike first proves how the online folder can show a package all
  at once (the network-drive rename trick may not exist there). Exactly one writer at any time
  (AG-33): the PC job is switched off before the cloud one goes live.
- **AG-83** `reply-comments` moves when replies are online; `drawings-sync` moves when drawings are
  uploaded online. Both keep their server operations and outputs.

## 4. V1 obligations that keep V2 small (checked at G3)

| Obligation | Where | How it is checked |
|---|---|---|
| The import contract is source-neutral: `source` field, no file-only required field | [05](05-data-model-core.md), [08](08-server-api.md) | an import from a sheet-shaped fixture passes the same tests as one from a file |
| The agent interprets nothing | AD-03, AG-10 | agent output equals the raw normalised rows; every rule test lives in `packages/domain` |
| Header aliases and extraction settings are server settings | AG-08 | the cloud job and the agent read the same settings |
| Each agent job can be switched off alone | AG-05 `jobs.*` | turning one off changes no other job's output |
| Publishing goes through one module with a replaceable destination | AG-36 | the publish tests pass against a fake destination |
| The generator runs headless behind one adapter | AG-53 | characterization tests run on Linux in CI |
| No business data lives only on the PC | AG-44 | deleting the agent root loses nothing |

## 5. Retiring the PC agent, job by job

1. Register: run the cloud job beside `register-sync` for 7 days; imports of the same content MUST
   give identical register rows. Then set `jobs.register_sync = false` and record PROVEN-LIVE.
2. Replies: the same 7-day side-by-side run on extracted texts, then `jobs.reply_comments = false`.
3. Packages: the cloud runner builds into a test folder for 7 days, compared as in AG-65; then the
   PC job off (`jobs.make_irs = false`) before the cloud runner's own live switch goes on.
4. Drawings: `jobs.drawings_sync = false` once drawings are uploaded online.
5. When every job is off: delete the scheduled task, disable the `agent` account, delete its
   Credential Manager entry, move the agent root to an archive. Each step is a gate action (M-GATE).

## 6. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| DC declines | V2 cannot start | V1 keeps running; V2 is optional |
| Rows deleted or headers renamed in the sheet | a bad import | the import guard holds it (BR-REG-09); a missing header fails loudly |
| Excel and sheet both edited during the switch | two truths | the switch date in section 2; DC makes the Excel file read-only |
| Robot access removed or quota reached | imports stop | the freshness alarm on `SCR-admin-data-health`; the Owner asks DC |
| The online folder cannot show a package all at once | DC sees half a package | the AG-82 spike before any build |
| Company policy forbids cloud storage | V2 stops | item 3 of section 2 before any work |
