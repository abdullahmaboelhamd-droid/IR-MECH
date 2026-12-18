# 23. Migration, parallel run, cutover, rollback, retirement

How the legacy's data moves into the new system, how the two are proven equal, and how users and
the office PC switch over without a gap or a double delivery. Work packages:
[work/phase-6-cutover.md](../work/phase-6-cutover.md). Agent rules: [16](16-pc-agent.md),
[17](17-pc-agent-safety.md). IDs: AG-60..79. Order: imports rehearsed on staging, parallel run on
staging, production warm-up, cutover, 30 days of stable use, retirement.

## 1. Import rules

- **AG-60** Every import is a one-off script in `agent/migrate/` reading a dated snapshot in
  `fixtures-private/legacy/<date>/` (git-ignored, never committed). It runs `--dry-run` by default:
  a report of counts, unmapped texts and conflicts, writing nothing. `--apply` writes through one
  operation, `API-admin-import-legacy` ([08](08-server-api.md)): idempotent on
  each row's legacy key, every row audited, removed after G6. A manual `--apply` asks for the
  `super_admin` password at a hidden prompt. The unattended AG-66 task uses instead a staging-only
  import token (32+ random bytes, handled as SEC-21): a function secret of staging only, kept in
  Windows Credential Manager like AG-61's token. Unmapped or conflicting values are listed, never
  guessed; the Owner settles them in a plain mapping table. Staging first; production only at a gate.
- **AG-61** Snapshots come from a temporary second action of the Owner's read-only reader script
  (AD-09). It returns only an allow-list of tabs and columns of the legacy app sheet, fixed in its
  code and reviewed by an Auditor; nothing outside the list is read. It has its own token, kept in
  Windows Credential Manager of the PC that runs the scripts. Removed at retirement.
- **AG-62** A migrated request's `client_uuid` is a name-based UUID (version 5) of its legacy key
  (batch, villa, IR type, floor), so a re-run or a later delta updates the same row.

## 2. What is migrated (AG-63)

| Item | Legacy source (by role) | Method | Verification |
|---|---|---|---|
| Accounts | users tab: user name, name, active, role only | Re-created by `super_admin` in `SCR-admin-accounts` per BR-ACC-08, each with a temporary password; `profiles.legacy_name` set | Owner confirms the list; each user signs in and changes the password |
| Request history | requests tab, the office job's request archive, the old form export | Merged and de-duplicated per [15](15-rules-progress.md) BR-PRG-09; `origin = legacy_import`; state from AG-64; `legacy_raw` kept | counts per outcome equal; 10 random rows side by side; unmapped list empty or accepted |
| Code C answers | Code C tab | Items are recomputed from the register; answers attach by IR number and revision; assignee via `legacy_name` | every answered row attached or on the orphan list the Owner reviews |
| Contractors | contractors tab, texts in requests | One row each; spelling variants become aliases (BR-PRG-09) | Owner approves the alias table |
| IR types | IR types tab joined to the generator's type settings (IR-type join below) | `ir_types` and `ir_type_attachment_steps`; stable ids; short codes kept, shared only as BR-MAKE-08 allows | characterization samples pass on the migrated setup; Owner approves the join table |
| Floors, request stages | floors and weights tabs | lists | Owner review in `SCR-admin-lists` |
| Mapping keywords | the legacy classifiers | merged into one ordered `mapping_rules` table ([09](09-rules-register.md)) | every current subject maps or is listed; Owner review |
| Villas | generator villa table, villa info file, pairs tab, register subjects | types (villa numbers per unit, mirror suffix), villas, twin links, mirror and sea-view flags | count equal; twin links two-way; disagreements decided per villa |
| Villa-type facts | rooms and type-info tabs | `villa_type_rooms`, `villa_type_info` | counts; spot check on `SCR-project-info` |
| Site map, type photos | map tab of the app sheet (AG-61); the type photos of the legacy web app | migrate script: `box` -> `view_box`; layers -> `{name, path}`; per villa, its points text -> `points` pairs, its x/y -> `label`, font size dropped, number normalised (BR-MAP-02); the edge list (villas styled on the zone border) dropped as decoration; files uploaded to bucket `reference`, then `reference.site_map` and `villa_types.photo_path` set through `API-admin-import-legacy` | villa count equals the legacy map's; the SCR-map shape check passes; one photo per type; the Owner compares both maps |
| Open-work rules | the positional rule string and the civil item list | named `open_work_rules` and `civil_items`; a work with no generator IR type (valve chambers) becomes a non-requestable `ir_types` row (BR-OW-07); a legacy work or own-IR item combining two IR types (plumbing risers; roof water supply and drainage) becomes one work or item per IR type, each with the same prerequisites, and every rule that used it lists both | frozen comparison (AG-65) |
| Earned-value setup | item, weight and site-header tabs; last status quantities | `boq_items`, `ev_activities`, `ev_activity_ir_types`, `ev_weights`; quantities as a draft first status period; unit spellings by an approved map; a link to a combined legacy work becomes one link per IR type in an `ALL` activity, or is listed for the Owner inside an `ANY` one (BR-EV-02, AG-60) | weights per item sum to 100% or are flagged; BR-EV-12 |
| News | news tab | rows as they are; import sends no notification | count equal |
| Drawings | none: drawings-sync uploads them (AG-13) | | catalogue count = file count |

IR-type join (part of AG-63): the script joins each app answer of the IR types tab (a `{floor}`
answer once per allowed floor) to the generator types by the legacy matching rule: equal after
keeping only upper-case letters and digits (`&` read as AND), else the longest generator form text
that contains, or is contained in, it. The join table lists answers that match nothing (a misspelt
answer is a known case) and answers that match several types. Default: floors of one answer that
match fixed-level types differing only in level become one `ir_types` row (`floor_rule =
placeholder`, those floors allowed); any other match is one row per generator type. The Owner
approves the table; each joined row gets one characterization sample (AG-50).

Not migrated: legacy passwords and keys; push subscriptions (users turn notifications on again in
the installed app); notifications; legacy derived outputs (open work, progress, villa data, EV
dates), which are recomputed and serve only as comparison baselines.

- **AG-64** Legacy outcome to state: any "Created" or "Resubmitted" text -> `delivered`; "Already
  sent" or "Skipped - duplicate" -> `duplicate`; "Error" -> `failed`; blank -> not imported until
  the legacy has processed it. The legacy text is kept in `outcome_note`. Code C answers: "Resubmit"
  already made -> `resubmitted`; "Resubmit" not yet made -> `resubmit_requested`; "Not ready" ->
  `not_ready`; no answer -> `awaiting_answer`. An answer whose item the register has since closed
  is kept as history on the closed item.

## 3. Parallel run

- **AG-65** Frozen-input comparisons, at least two sets (phase 3, and just before the daily runs).
  A set is taken right after a legacy office run that ended without errors, before the register
  changes: register copy, Daily Report export, legacy snapshot (AG-61), the legacy outputs of that
  moment, and 10 or more legacy packages copied read-only from the delivery folder with their
  request rows; kept in `fixtures-private/frozen-<date>/` with a SHA-256 manifest. Staging computes
  from the same inputs; `agent/compare` reports every difference:

| Output | Compared per |
|---|---|
| Current revision and code | IR base number |
| State | villa x IR type x floor |
| Code C list | IR number and revision |
| Open work | villa x work |
| Earned value | villa x activity date; item quantity; totals by group, month, villa, project (BR-EV-12) |
| Contractor ranking | contractor x period (BR-PRG-09) |
| IR package | folder name, file list, PDF SHA-256, document text |

- **AG-66** Daily live comparisons on staging ([04](04-environments-accounts.md)), after
  [OD-02](25-owner-decisions.md): a staging agent instance runs in shadow on the office PC, and a
  temporary task runs once a day, 20 minutes after a legacy office run, unattended (AG-60's import
  token; the staging agent credential). It (1) imports the day's snapshot (AG-60, idempotent);
  (2) for each request the legacy processed since the last run, gets the orders from
  `API-agent-claim-shadow` ([08](08-server-api.md): computed against the register import current
  when the legacy processed it; no state change), builds the package into the shadow folder and
  compares it with the legacy package copied read-only from the delivery folder; (3) compares the
  AG-65 outputs and appends new differences to the log.
- **AG-67** Difference log: `docs/evidence/parallel-run/differences.md` in the private repository,
  one row each: `DIFF-nnn`, first seen, output, key, class, rule or bug link, Owner sign-off,
  status. Keys only, never amounts; values go to `fixtures-private/parallel-run/`. Classes:
  `unexplained` (default); `legacy bug` (cite the BR that fixes it); `new bug` (bug report, fix,
  re-compare); `intended change` (cite the BR; the Owner signs off in plain words).
- **AG-68** Exit rule ([OD-14](25-owner-decisions.md)): 14 consecutive days on which every daily
  comparison ran, no `unexplained` or open `new bug` row exists, every `intended change` is signed
  off, and at least 5 live packages compared equal (or the Owner accepts fewer in writing at G6).
  Fixing an unexplained difference restarts the 14 days; classifying one as explained does not.

## 4. Cutover checklist (AG-70), in this exact order

Before the day:
1. Exit rule met; G5 passed; the Owner approves the date in the G6 gate report. Whatever OD-03
   keeps of the daily PDFs already works in production: the legacy job that makes them stops at 7.
2. Production: migrations and functions deployed; AG-63 reference rows imported and verified;
   accounts created; temporary passwords ready to hand over privately.
3. A production agent instance (own root, settings, credential, task) runs in shadow for at least
   3 days; data-health green; one comparison production versus staging shows no difference.
4. Rollback (AG-71) rehearsed once on staging. Message 1 sent at least 3 days ahead.

On the day, in a quiet hour:
5. Message 2. Close legacy intake (new requests and Code C answers refused) by a reversible method
   chosen in [OD-71](25-owner-decisions.md); prove it with one refused test submission.
6. Wait until the legacy office job has processed every pending request; none left blank.
7. Disable (do not delete) the legacy scheduled job and remove legacy desktop tool shortcuts; see
   "Disabled" in Task Scheduler; if it runs on another PC, a screenshot from there (AG-33).
8. Final snapshot; apply the request-history and Code C answer deltas to production; counts
   verified.
9. Run recompute; data-health green: register, Daily Report and agent heartbeat fresh.
10. `super_admin` sets `agent.live_enabled` on; the production instance gets `mode = "live"`;
    `doctor` passes its live checks (AG-55). Remove the staging instance's task.
11. Hand each user his temporary password privately; Message 3; users install the app and sign in.
12. Watch the first real request end to end: package in the delivery folder, `delivered`, DC sees
    it. Record PROVEN-LIVE (M-EVID). Check data-health daily for 3 working days.

- **AG-71** Rollback when a wrong package reaches DC, data is wrong, nothing is delivered for one
  working day, or the Owner decides: (1) `agent.live_enabled` off; (2) `mode = "shadow"` and see it
  in the heartbeat; (3) re-enable the legacy job and re-open legacy intake; (4) list requests made
  in the new app and not delivered, which the Owner re-enters in the legacy app; (5) Message 4;
  (6) bug report, fix, and repeat the checklist from step 1. AG-72 never starts before 30 days, so
  rollback stays possible.

## 5. Retirement (AG-72), after 30 days of stable live use and one month-end EV figure accepted

1. Delete the legacy scheduled job; move (not delete) the legacy folder on the PC to an archive.
2. Remove the two legacy scripts' web deployments and triggers. Archive or delete the legacy
   drawings service's private Drive folder (drawing copies, old catalogues) as the Owner approves
   (M-NEVER item 10).
3. Make the legacy sheet view-only; after 6 months (or the Owner's choice) archive it.
4. Revoke every legacy credential and remove the legacy configuration files listed in the private
   legacy locations list (WP-0.1).
5. Remove AG-61's action and token, AG-60's import token, the parity task,
   `API-admin-import-legacy`, `API-agent-claim-shadow`, the staging agent.
6. Public repository: as the Owner decides ([OD-40](25-owner-decisions.md)).
7. Message 5; users remove the Android wrapper.
8. Mark old instructions superseded ([method/09](../method/09-instruction-cleanup.md)).

## 6. Messages to users (the Owner sends them in his chosen language)

| # | When | Text |
|---|---|---|
| 1 | 3 days before | "From <day> the IR app moves to a new address. I will give you a user name and a temporary password in person. Keep using the old app until then." |
| 2 | Cutover start | "The old IR app is read-only from now. Please wait for the new link before sending requests." |
| 3 | Go-live | "Open <address> in your phone's browser, choose Install (Add to Home Screen on iPhone), sign in, set your own password and turn on notifications." |
| 4 | Rollback only | "Please use the old IR app again from now. Requests sent in the new app that are not made yet will be re-entered for you." |
| 5 | Retirement | "The old IR app is closed. Please delete it from your phone; use only the installed new app." |
