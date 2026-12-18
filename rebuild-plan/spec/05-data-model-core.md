# 05 Data model: core tables

People, places, lists, register, IRs, requests, Code C and notifications. Configuration, earned
value, drawings, operations tables, storage and migrations: [06](06-data-model-config.md). Who may
read what: access matrix in [07](07-security.md). Writing operations: [08](08-server-api.md).

## Conventions (bind every table in 05 and 06)

1. Names are exactly as written here; a new column needs a migration and an edit here, together.
2. Every table has `id uuid primary key default gen_random_uuid()` and `created_at timestamptz`
   (default `now()`) unless stated. Mutable tables also have `updated_at timestamptz` and
   `updated_by uuid?` (a profile; null = a job). Tables below list only the other columns.
3. `x?` = nullable, all else `not null`; `-> t` = foreign key to `t`. Times are `timestamptz` in UTC
   (NFR-13); register dates are `date`; money and quantities are `numeric`, never float.
4. Enums: `app_role`, `request_state`, `code_c_state`, `reply_code`, values as listed below. Other
   closed sets are `text` with a `check` listing the values.
5. Every text column has a length `check`: the number in its meaning, else 200 (SEC-15).
6. Referenced list rows are never deleted; `active = false` hides them (old requests keep them).
7. RLS is on everywhere and no role has a direct insert, update or delete policy: every write goes
   through an operation in [08](08-server-api.md) (SEC-09).
8. SNAPSHOT tables are written only by the named job, have columns `derived_run_id -> derived_runs`
   and `computed_at`, and change in one transaction per run ([06](06-data-model-config.md)); a
   link or line table (`ir_villas`, `ev_snapshot_lines`) has neither and follows its parent row.

## People: profiles (one row per account, person or agent)

Writers: API-admin-create-account, API-admin-set-role, API-admin-set-active,
API-admin-reset-password, API-change-password.

| Column | Type | Meaning |
|---|---|---|
| id | uuid | = the auth user id (no default) |
| user_name | text | unique; `^[a-z0-9][a-z0-9._-]{2,39}$`; never changes (BR-ACC-02) |
| display_name | text | name shown in the app, 2-60 characters |
| role | app_role | `viewer` `engineer` `manager` `super_admin` `agent` |
| is_active | boolean | false = disabled, refused everywhere at once (SEC-07) |
| must_change_password, temp_password_expires_at | boolean, timestamptz? | set by create, reset and re-enable (7 days, BR-ACC-03) |
| legacy_name | text? | name in legacy requests; used once by migration ([23](23-migration-cutover.md)) |

Partial unique index: one active `agent` row. No email, phone or location column (NFR-12).

## Places and lists (writer: API-admin-config-change; first load by migration)

| Table | Column | Type | Meaning |
|---|---|---|---|
| villa_types | key, code | text, text | unique slug of the base type (`t01`) and shown code (`T01`); never a mirror |
| villa_types | mirror_suffix | text? | appended as is to `code` for a mirrored villa's printed type (BR-MAKE-04): `M` gives `T9M`, `(M)` gives `S9A(M)`; null = none (8) |
| villa_types | is_twin, villa_numbers_per_unit | boolean, smallint | two villas per building; `npu` of BR-EV-01, whole number >= 1 |
| villa_types | photo_path | text? | object in bucket `reference` |
| villas | villa_no, sort_no | text, int | normalised number (BR-MAP-02), unique (`101`, `101A`); numeric part for ordering |
| villas | villa_type_id, is_mirror, sea_view | uuid -> villa_types, boolean, boolean | base type; mirrored build uses base drawings |
| villas | twin_villa_id | uuid? -> villas | the other villa of the same building |
| floors | key, label, short_label | text x3 | `ground` `first` `roof` `upper-roof` (seed); "Ground Floor"; "Ground" |
| floors | aliases | text[] | other spellings in subjects and folders, e.g. `GF` (BR-MAP-05) |
| request_stages | key, label | text, text | stage a requester picks (legacy "weight"), e.g. "Installation" |
| contractors | name, aliases | text, text[] | unique ignoring case, 80, any script; old spellings ([15](15-rules-progress.md)) |
| contractors | is_own_labour | boolean | the company's own workers ([15](15-rules-progress.md)) |
| all of these | sort_order, active | int, boolean | list order; hidden when false |

A deferred constraint trigger keeps twin links mutual, within one type, and only on `is_twin` types.
Map shapes live in the site map file (`reference.site_map`, [06](06-data-model-config.md)). IR types
are configuration: `ir_types` in [06](06-data-model-config.md).

## Register and IRs

### register_imports: one row per register snapshot received
Writers: API-agent-register-import, API-admin-confirm-import. States: `receiving` -> `unchanged` |
`applied` | `held` | `rejected`; `held` -> `applied` | `rejected` (`super_admin`). At most one
`receiving` row per `source_sha256` (partial unique index): a resumed push continues it.

| Column | Type | Meaning |
|---|---|---|
| source, agent_run_id | text, uuid? -> agent_runs | `pc_file` (V1) or `cloud_sheet` (V2, AD-16) |
| source_sha256, source_modified_at | text, timestamptz? | SHA-256 of the file, 64 hex (BR-REG-02); file time |
| parser_version, batch_checksums | text?, text[] | sender's parser version; SHA-256 per batch, in order |
| batch_count, rows_received, rows_out_of_zone | int, int, int | announced; received; not stored (BR-REG-05) |
| state | text | values above |
| rows_removed, codes_to_pending | int?, int? | versus the last applied import (BR-REG-09) |
| decided_by, decided_at, decision_reason | uuid?, timestamptz?, text? | `super_admin` decision on a held import (300) |
| error_code | text? | code from [08](08-server-api.md) when `rejected` by a check |

### register_rows: raw rows of one import, never changed (writer: API-agent-register-import)
`id bigint generated always as identity`; no `updated_*`. Holds the normalised row of
[09](09-rules-register.md), uninterpreted. Why: one parser, and the V2 reader sends the same shape.

| Column | Type | Meaning |
|---|---|---|
| import_id | uuid -> register_imports | |
| source_ref | text | sheet name + row number; unique per import |
| ir_number, revision, discipline, zone | text, text?, text, text | as written (80, 20, 40, 40) |
| subject, villa_cell | text, text? | 500, 120 |
| reply_code, register_serial, current_flag | text? x3 | 20, 40, 40 |
| date_sent, reply_date | date?, date? | |
| row_key | text | upper-cased trimmed `ir_number` + `|` + `revision`: the guard key |

### irs: SNAPSHOT (recompute), one row per IR revision in the applied register
| Column | Type | Meaning |
|---|---|---|
| ir_no, revision | text, smallint | base number and revision (BR-REG-03); unique together |
| discipline, is_mechanical, subject | text, boolean, text | BR-REG-04; subject 500 |
| ir_type_id, floor_id | uuid? -> ir_types, uuid? -> floors | BR-MAP-04, BR-MAP-05; null = none found |
| mapped_by, mapping_rule_id, mapping_override_id | text, uuid?, uuid? | `rule` `override` `none`; which one |
| reply_code, reply_code_raw | reply_code, text? | `A` `B` `C` `D` `pending` `unknown` (BR-REG-07) |
| date_sent, reply_date, register_serial | date?, date?, text? | |
| flag_says_current, is_current | boolean?, boolean | register flag; the one definition (BR-REG-06) |
| unmatched_villas | text[] | villa tokens matching no villa (data health) |
| source_row_id, removed_at | bigint -> register_rows, timestamptz? | origin row; set when it leaves the register |

Recompute upserts on (`ir_no`, `revision`) and never deletes, so `id` stays stable for the Code C
items and requests that point at it.

**ir_villas**: SNAPSHOT (recompute), one row per villa an IR revision covers (BR-MAP-03). Primary
key (`ir_id -> irs`, `villa_id -> villas`); no other columns (convention 8).

## Requests (lifecycle: [10](10-rules-ir-requests.md))

### ir_requests: one row per villa x IR type x floor requested
Writers: API-submit-ir-requests, API-cancel-ir-request, API-answer-code-c (resubmits),
API-agent-claim-request, API-agent-report-request, API-admin-requeue-request; recompute sets only
`parts[].matched_ir_id`, and only on `delivered` rows, which nothing else changes again.

| Column | Type | Meaning |
|---|---|---|
| client_uuid, batch_id | uuid, uuid | per item, unique (AD-11); the phone's send action |
| origin, kind | text, text | `app` or `legacy_import`; `new` or `resubmit` |
| villa_id, pair_villa_id | uuid -> villas, uuid? -> villas | the item's villa; its twin when the item covers the pair (BR-REQ-03) |
| ir_type_id, floor_id | uuid? -> ir_types, uuid? -> floors | type null only for `legacy_import`; floor as BR-REQ-01 |
| contractor_id, request_stage_id | uuid?, uuid? | both required when `origin = 'app'` |
| requested_by, requested_at | uuid -> profiles, timestamptz | from the session, never from input; phone time |
| state | request_state | `queued` `claimed` `delivered` `duplicate` `failed` `cancelled` |
| outcome_code, outcome_note | text?, text? | codes in API-agent-report-request; note 300 |
| code_c_item_id | uuid? -> code_c_items | set exactly when `kind = 'resubmit'` |
| parts | jsonb? | per part (BR-MAKE-02): `[{"ir_type":key,"outcome":…,"ir_no":…,"revision":0,"folder":…,"villas":["101"],"matched_ir_id":null}]` |
| claim_token, claim_expires_at | uuid?, timestamptz? | current claim (AG-46) |
| generated_on, attempts, shadow_result_at | date?, smallint, timestamptz? | fixed at first claim; publish retries; last shadow build |
| legacy_raw | jsonb? | original values, `legacy_import` only |

Partial unique index on (`villa_id`, `ir_type_id`, `floor_id`, null as a fixed nil uuid) where
`state in ('queued','claimed')`; a pair always uses its lower villa as `villa_id`. Why: two live
requests for one work must be impossible, not just unlikely. In `parts`, `ir_no` is the number
printed (a new IR's is the placeholder, BR-MAKE-04); "the IR a request made" is always the part's
`matched_ir_id`: the `irs` row it became (BR-REQ-06), null until imported, never `ir_no`.

### ir_request_events: append-only request history (writer: the request operations above)
No `updated_*`; never updated or deleted.

| Column | Type | Meaning |
|---|---|---|
| request_id | uuid -> ir_requests | |
| event | text | `submitted` `claimed` `released` `requeued` `delivered` `duplicate` `failed` `cancelled` `shadow_result` |
| from_state, to_state | request_state? x2 | |
| actor_id, agent_run_id | uuid?, uuid? | the person, or the agent run |
| claim_token, detail | uuid?, jsonb? | the claim a report closed (AG-47 replay key); at most 2 KB |

## Code C (lifecycle: [11](11-rules-code-c.md))

### code_c_items: one row per IR revision returned with code C
Writers: recompute (create, close, reopen), API-answer-code-c, API-type-code-c-comment,
API-assign-code-c, API-agent-report-reply, API-agent-report-request. History (BR-CC-02): every
change writes an `audit_log` row with target `code_c_items`.

| Column | Type | Meaning |
|---|---|---|
| ir_id | uuid -> irs | the C revision; unique |
| state | code_c_state | `awaiting_answer` `resubmit_requested` `not_ready` `resubmitted` `closed` |
| assigned_to | uuid? -> profiles | null = any allowed person may answer (OD-11) |
| answer, answered_by, answered_at | text?, uuid?, timestamptz? | `resubmit` or `not_ready` |
| comment_text, comment_source | text?, text? | 900; `extracted` or `typed` (typed is never overwritten) |
| comment_by, comment_at | uuid?, timestamptz? | typist (null if extracted); when |
| extraction | jsonb? | last agent result: `{file_sha256, settings_version, result, rule, at}` (BR-CC-08) |
| reply_page_sha256 | text? | page one of the reply, bucket `reply-pages` |
| resubmit_request_id | uuid? -> ir_requests | |
| closed_reason, closed_at | text?, timestamptz? | `new_revision` `code_changed` `left_register` |
| derived_run_id | uuid -> derived_runs | the run that created it |

## Notifications (rules: [12](12-rules-notifications.md))

| Table | Column | Type | Meaning |
|---|---|---|---|
| notifications | recipient_id | uuid -> profiles | one row per message per recipient |
| notifications | kind, event | text, text | `code_c` `request` `news` `admin`; event code from [12](12-rules-notifications.md) (40) |
| notifications | title, body, page | text x3 | 120; 300; app route to open, e.g. `code-c` |
| notifications | ref_table, ref_id | text?, uuid? | the row it is about |
| notifications | dedupe_key, read_at | text, timestamptz? | unique: one per recipient, event and row |
| push_subscriptions | user_id, device_label | uuid -> profiles, text? | one row per device with push on; label 60 |
| push_subscriptions | endpoint | text | unique; `https://` only; 900 |
| push_subscriptions | p256dh, auth | text, text | `^[A-Za-z0-9_-]{16,200}$` |
| push_subscriptions | last_success_at, failure_count | timestamptz?, smallint | |
| push_outbox | notification_id, subscription_id | uuid, uuid | one row per message per device |
| push_outbox | payload | jsonb | exactly `{title, body, tag, page}` (SEC-22) |
| push_outbox | state | text | `pending` `sent` `gone` `failed` `expired` |
| push_outbox | attempts, next_attempt_at, last_status, expires_at | smallint, timestamptz, smallint?, timestamptz | expiry = created + `push.expire_hours` |

Writers: the operations and jobs named in [12](12-rules-notifications.md) create notifications and
outbox rows; API-mark-notifications-read sets `read_at`; API-job-push-send updates the outbox and
counters; API-push-subscribe / API-push-unsubscribe manage own devices; API-admin-set-active
deletes a disabled user's devices. Notifications are kept `notifications.keep_days` (OD-15).
