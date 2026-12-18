# 20 Admin console

The `super_admin` pages: everything the Owner maintains (AD-15), with no file, sheet or database
edit ever needed (SC-05). Entry format, routes, AC IDs and common rules: [18](18-screens-field.md).
Operations: [08](08-server-api.md) section 4. Tables: [05](05-data-model-core.md),
[06](06-data-model-config.md). Only `super_admin` opens these screens ([02](02-roles-permissions.md)
rows 13-16); the server refuses everyone else whatever the app shows.

Why so many rules below: the Owner is not a programmer and works alone. A change he cannot preview,
understand, find later or undo is a change he will be afraid to make, and the old system's habit of
editing sheets and formulas by hand comes back.

## Console rules (every screen in this file)

| ID | Rule |
|---|---|
| AC-console-01 | Validated: every change goes through API-admin-config-change or the operation the screen names; the screen runs the same `packages/domain` checks while typing and shows the server's VALIDATION_FAILED reason at the field or row. |
| AC-console-02 | Previewed: a change that affects computed results (IR types, mapping, open-work rules and items, EV setup and status, rule settings) shows its impact before saving, computed by `packages/domain` on current data: counts and the list of what changes. The next `recompute` result is authoritative. |
| AC-console-03 | Confirmed in plain words: Save opens an inline confirm stating the change and its effect in one sentence, for example "Save rule 20 (drainage riser)? 14 IRs change type."; the button names the action. |
| AC-console-04 | Audited: every save writes `audit_log` with before, after and reason (SEC-20); a reason box (300 characters) is always offered and is required where a screen says so. |
| AC-console-05 | Reversible: a configuration change is undone on SCR-admin-audit (API-admin-config-revert); an account change by the opposite action; what cannot be undone (a temporary password shown) says so in its confirm. |
| AC-console-06 | Concurrency: every edit sends the `updated_at` it read; a refused save keeps the typed input and shows STALE_VERSION (M-GLITCH item 9). |
| AC-console-07 | Paste from a spreadsheet, where offered: tab-separated text with a header row; a preview table marks every error by row and column; nothing is saved while any error remains (one transaction, at most 500 changes). |
| AC-console-08 | A referenced row is never deleted: "Turn off" sets `active = false`, hides it from new use, and old records keep its name. |
| AC-console-09 | Online only: offline, each admin screen shows "The admin console needs a connection." (previews and version checks need current data). |
| AC-console-10 | Built for 1440x900 and usable at 390x844: tables become stacked cards; order changes with Move up and Move down, never by drag alone. |
| AC-console-11 | Plain labels with one help line each; table names and setting keys appear only as small secondary text. |

## SCR-admin-accounts

| Item | Requirement |
|---|---|
| Purpose | Create accounts and change role, access and passwords ([02](02-roles-permissions.md) BR-ACC-02 to 07). |
| Shows | `profiles`: display name, user name, role, active, "Waiting for first sign-in" (`must_change_password`) with expiry; search; filter by role and active; the `agent` row labelled "Office PC account" |
| Actions | Create (user name checked live against BR-ACC-02, display name, role); Change role; Turn off / Turn on; Reset password (API-admin-* of [08](08-server-api.md)); `agent` only at create when none is active (BR-ACC-07; its password: [04](04-environments-accounts.md)) |
| Temporary password | shown once in a box with Copy and "I have noted it"; never shown again, never in the audit (BR-ACC-03) |
| Confirms | role: "Change eng.demo1 from engineer to viewer? It applies within a minute."; turn off: "eng.demo1 is signed out everywhere, phone alerts stop, and actions waiting on their phone will be refused." (reason required) |
| States | one account, many, long names, turned off, waiting for first sign-in, temporary password box, errors (USER_NAME_TAKEN, LAST_SUPER_ADMIN, FORBIDDEN), loading |
| AC-admin-accounts-01 | `Eng Demo` is refused with the rule shown; an existing name shows USER_NAME_TAKEN; the user name field is locked after creation, with the reason. |
| AC-admin-accounts-02 | The temporary password cannot be shown again after leaving the box; a replayed create returns none. |
| AC-admin-accounts-03 | Changing your own role, or turning off or demoting the last active `super_admin`, is refused with its text. |
| AC-admin-accounts-04 | After "Turn off", the user's next call is refused, and SCR-admin-audit shows before and after. |
| Changed from legacy | accounts are no longer sheet rows; no sign-up review list unless OD-04 is answered yes |

## SCR-admin-lists

| Item | Requirement |
|---|---|
| Purpose | Maintain the lists, IR types, villas, reference data and settings every other screen uses. |
| Tabs | IR types; floors (with aliases); request stages; contractors (aliases, own labour, BR-PRG-06); villa types (code, mirror suffix, twin, villa numbers per unit, photo); villas (type, mirror, sea view, pair); type reference data (`villa_type_rooms`, `villa_type_info`); reference files (site map, type photos, bucket `reference`); settings (`app_settings` by group) |
| IR type editor | every `ir_types` column of [06](06-data-model-config.md) in plain labels, split parts, ordered attachment steps; live examples for villa 101, First: printed wording (BR-MAKE-03), folder name (BR-MAKE-08), description and its parse-back result (BR-MAKE-04) |
| Where used | before turning off or changing a row: counts of mapping rules, open-work rules, EV links and waiting requests that use it |
| Villas paste | villa, type code, mirror, sea view, pair: normalised (BR-MAP-02), pairs mutual and within one twin type (AC-console-07) |
| Site map upload | JSON shape of [19](19-screens-insight.md) SCR-map, at most 5 MB; villas not in `villas` listed; drawn as a preview before saving |
| Settings | each key with its description, type and allowed range; a refused value names the range; `agent.live_enabled` has its own confirm naming the cutover checklist of [23](23-migration-cutover.md) (AG-32) |
| States | per tab: empty, many, long; preview shown; error; overlays; loading |
| AC-admin-lists-01 | A turned-off row disappears from SCR-new-ir after the lists refresh; old requests still show its name. |
| AC-admin-lists-02 | An IR type whose description parses back to another type is refused, naming the matching rule (BR-MAKE-04); a short code shared against BR-MAKE-08 or a placeholder rule without `{FLOOR}` is refused. |
| AC-admin-lists-03 | A villas paste with an unknown type or a one-sided pair saves nothing and marks the rows. |
| AC-admin-lists-04 | A site map file with a malformed shape is refused; one with unknown villas is saved only after a confirm listing them. |
| Changed from legacy | lists, IR wording and settings move from sheets, code and the PC's files into one console |

## SCR-admin-mapping

| Item | Requirement |
|---|---|
| Purpose | Keep the one subject-to-IR-type table right (BR-MAP-04, BR-MAP-06), and see what it misses. |
| Rules | `mapping_rules` in priority order: priority, map or ignore, IR type, keywords, "also" groups, exclusions, active, subjects matched in the last `recompute` |
| Overrides | `mapping_overrides`: base number, set or ignore, IR type, floor, villas, reason (required), "stale" when the base left the register (BR-MAP-06) |
| Test a subject | paste any subject: work text, matched rule and keyword, IR type, floor (BR-MAP-05), villas (BR-MAP-01), or "No rule matches"; uses the rules as edited, before saving |
| Unmapped | subjects of current mechanical IRs with no IR type (`irs.mapped_by = none`), with count, "Add a rule from this" (keywords pre-filled) and "Override this IR" |
| Preview | before save: "{n} IRs change IR type" with from -> to per IR (AC-console-02) |
| States | empty unmapped ("Every subject is mapped."), many rules, long subjects (500 characters), preview, error, loading |
| AC-admin-mapping-01 | With rules p10 "water supply riser", p20 "drainage riser", p90 "riser", testing "Drainage Riser Installation" shows p20 (BR-MAP-04). |
| AC-admin-mapping-02 | The test box and the preview give what the next `recompute` assigns (same function, a fixture test). |
| AC-admin-mapping-03 | The unmapped list equals the current mechanical IRs with `mapped_by = none`. |
| AC-admin-mapping-04 | A duplicate priority, or an override without a reason, is refused. |
| Changed from legacy | one keyword table instead of five classifiers; a test box; a visible unmapped list |

## SCR-admin-open-work-rules

| Item | Requirement |
|---|---|
| Purpose | Say which prerequisites open each work ([13](13-rules-open-work.md)), and see the effect first. |
| Items | `civil_items`: label, kind; `daily_report`: tab, heading, sub-heading and the column matched in the last good copy, or "0 matches" or "2 matches" (BR-OW-02); `own_ir`: the work; `other_ir`: disciplines, words; code set with defaults of BR-OW-06 |
| Rules | per work, the ordered list of items (`open_work_rules`); an empty list is shown as "Never opens" |
| Test a villa | pick villa and work: each item met or not, and why; the resulting state (BR-OW-10) |
| Preview | before save: "{n} would open, {m} would close" with the villa x work list; a save that changes any state needs the confirm, and the audit keeps both counts (BR-OW-12) |
| States | empty, many, long, preview with changes, preview without, refused, loading |
| AC-admin-open-work-rules-01 | Removing an item from a rule shows the counts and list before saving; renaming an item shows 0 and 0 and needs no confirm. |
| AC-admin-open-work-rules-02 | A cycle between two works, a self reference or an unknown item is refused, naming them (BR-OW-07). |
| AC-admin-open-work-rules-03 | Turning off an item still used is refused and names the rules. |
| Changed from legacy | no positional formula text; items by name; impact before saving |

## SCR-admin-ev-setup

| Item | Requirement |
|---|---|
| Purpose | Maintain the earned-value model ([14](14-rules-earned-value.md) BR-EV-01): items, activities, weights. |
| Tabs | contract items (`boq_items` per villa type: section, name, unit from the list, level, quantity per unit, contract units, rate, budget shown); activities (name, work group, Any or All, links to works with code sets); weights grid (items x activities, each row total live); units per villa type (`villa_numbers_per_unit`) |
| Validation | BR-EV-09 live at the cell and row; refused saves name the rule |
| Always-visible lists | activities whose code sets contain `pending` (BR-EV-08, OD-06); items that cannot be earned by IRs (BR-EV-07); villas of a type / units per unit differing from contract units (warning) |
| Paste | contract items and the weights grid (AC-console-07) |
| Preview | before save: project earned value before and after, and the villas whose % changes |
| States | empty, many (68 activities x 100 items), long names, invalid rows, preview, loading, error |
| AC-admin-ev-setup-01 | Weights 60 + 40 save; 60 + 30 are refused at the row; all 0 save and list the item as "cannot be earned by IRs". |
| AC-admin-ev-setup-02 | A code set that is empty or contains D, or a unit outside the list, is refused. |
| AC-admin-ev-setup-03 | A paste with any row error saves nothing and lists every error by row and column. |
| AC-admin-ev-setup-04 | The before/after preview equals the next snapshot within rounding (BR-EV-10). |
| Changed from legacy | setup leaves sheet tabs and formulas; links point at IR types, not typed names |

## SCR-admin-ev-status

| Item | Requirement |
|---|---|
| Purpose | Enter status quantities by period (OD-08) and manage closed months (BR-EV-11). |
| Periods | `ev_status_periods`: as-of date (unique, not in the future), label, where the figures came from (OD-08), draft or published, by and when |
| Quantities | per contract item, grouped by villa type and section: this period's cumulative quantity beside the previous period's; supply-only items take the delivered quantity (OD-07); paste offered |
| Publish | preview of earned value before and after; confirm "Publish {label}? Figures change after the next calculation."; a recompute is requested; undo through SCR-admin-audit |
| Months | closed months with their frozen totals; "Re-close {month}" (API-admin-request-recompute, reason required, BR-EV-11); "Recompute now" |
| States | no period, draft, published, quantity lower than previous, paste errors, preview, loading, error |
| AC-admin-ev-status-01 | A draft changes no figure; publishing does, after the next calculation. |
| AC-admin-ev-status-02 | A quantity below the previous period's asks for a confirm with both values (a correction may be real), never silently. |
| AC-admin-ev-status-03 | A duplicate or future as-of date is refused; a re-close without a reason is refused. |
| Changed from legacy | status quantities are dated, audited periods instead of a hand-edited column |

## SCR-admin-news

| Item | Requirement |
|---|---|
| Purpose | Write and publish news for every account. |
| Shows, actions | drafts and published `news`; write title (120) and text (2,000, plain); preview as users see it (automatic direction); Publish: "Publish and notify {n} people?"; Hide; Edit (no new notification; marked "edited"); Delete with confirm |
| States | empty, draft, published, long, Arabic text, error, loading |
| AC-admin-news-01 | The first publish notifies every active account once (BR-NOT-02); editing or re-publishing does not. |
| AC-admin-news-02 | The preview shows markup as typed (SEC-16). |

## SCR-admin-data-health

| Item | Requirement |
|---|---|
| Purpose | One page saying whether every feed and calculation is working, and what to do if not (NFR-10). |
| Summary | one line per section with its worst status, OK, Warning or Problem, in words and icon; the title says "All good" or "{n} problems" |
| Office PC | mode, version, `agent.instance_name`, last report and its age, each job's last outcome and code, reachable sources by setting key, free disk, clock offset (AG-31); each condition of [17](17-pc-agent-safety.md) section 6 with the text of its last column, since when, and what to do; outside `agent.expected_hours` silence shows "Outside working hours", not Problem |
| Register | last applied import (file time, rows, changes); held imports with rows removed and codes back to pending, then Apply or Reject with a reason (API-admin-confirm-import) |
| Daily Report | last good copy, last attempt and its cause (BR-OW-05), held syncs with Apply or Reject and a reason (API-admin-confirm-import), unmatched villa rows (BR-OW-03) |
| Recompute, requests, push | last run, state and time, "Recompute now"; requests queued too long; failed requests with reason and "Requeue" (reason required, API-admin-requeue-request); push failures and refused outbox actions in the last 7 days |
| Findings | from the latest `derived_runs.findings`, grouped by kind with counts, each row with the item, problem and raw value: unmapped subjects (to SCR-admin-mapping), revision-flag disagreements, unknown codes, villa tokens, missing floors, discipline mismatches, conflicting IRs, items left the register, EV links without dates, requests without contractor, stale overrides |
| Usage | the month's readings (`ops.usage_reading`) against the NFR-08 budgets in %, Problem above 70%, and "Enter this month's readings" |
| Agent codes | VERSION_TOO_OLD "The office PC program is too old: update it."; MODE_MISMATCH "Delivery stopped: the PC and server modes differ."; REGISTER_STALE "Requests wait: the register copy is too old."; CLAIM_LOST "A request was taken back after a timeout; it will be retried."; IMPORT_INCOMPLETE "A register update arrived incomplete; the next cycle resends it."; MISSING_FILES "Drawings were not all uploaded; the next cycle retries." |
| States | all good, each section in warning and in problem, held import, held sync, many findings, offline, loading |
| AC-admin-data-health-01 | Every problem shows a plain cause, since when and a next step (NFR-10). |
| AC-admin-data-health-02 | A report older than `agent.stale_after_minutes` inside working hours shows Problem; outside them it does not. |
| AC-admin-data-health-03 | Apply or Reject of a held import needs a reason, is audited, and Apply requests a recompute. |
| AC-admin-data-health-04 | Finding counts equal those of the latest run. |
| Changed from legacy | replaces the PC log, the audit workbook and silent fall-backs with one page |

## SCR-admin-audit

| Item | Requirement |
|---|---|
| Purpose | Find, read and undo any change (SEC-20). |
| Shows | `audit_log` newest first: time, who and role, action in plain words, target in plain words ("Mapping rule 20"), reason; filters by person, action, target, date; search by key |
| Detail | before and after side by side, changed fields highlighted; "Undo" for configuration changes (API-admin-config-revert) |
| Download | "Download CSV" of the filtered list, formula-safe (SEC-17) |
| States | empty, many, long values, undo refused, loading, error |
| AC-admin-audit-01 | Every action of this file appears with before and after; no temporary password or secret appears. |
| AC-admin-audit-02 | Undo restores the before values; if the row changed since, STALE_VERSION shows and nothing changes. |
| AC-admin-audit-03 | No control edits or deletes a row, and the server refuses it (SEC-20). |
