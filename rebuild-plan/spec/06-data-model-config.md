# 06 Data model: configuration, earned value, operations, storage

Conventions (ids, `x?`, `->`, text limits, no direct writes, SNAPSHOT): [05](05-data-model-core.md).
Config tables are written only by API-admin-config-change ([08](08-server-api.md)), which validates,
audits and queues a recompute, unless another writer is named. Rows that JSON or fixtures refer to
have `key text unique` (`^[a-z0-9][a-z0-9-]{1,47}$`), immutable once inserted (trigger). Why: rules
and fixtures must survive a rename. `ir_types`, `civil_items`, `boq_items` and `ev_activities` also
have `sort_order int` and `active boolean`; `mapping_rules` has `active`.

## IR types (the generator's configuration, AD-08; rules [10](10-rules-ir-requests.md))

| Table | Column | Type | Meaning |
|---|---|---|---|
| ir_types | key, label, group_label | text x3 | slug; short name in the app (80); group, e.g. "Drainage" (40) |
| ir_types | answer_text | text | what the requester picks; unique among active rows (200) |
| ir_types | official_text | text? | wording printed on the IR (300); may hold `{FLOOR}` |
| ir_types | short_code | text? | `^[A-Z0-9]{1,8}$`, shared only as BR-MAKE-08 allows: used in folder names |
| ir_types | floor_rule, fixed_level | text, text? | `none` `before` `after` `placeholder`; `all` `ground` `first` `roof` (BR-MAKE-03) |
| ir_types | allowed_floor_keys | text[] | floors the requester may pick; empty = no floor asked (BR-REQ-01) |
| ir_types | covers_floor_keys | text[] | level `all` only: the floors an "All Floors" IR or request stands for (BR-MAP-05) |
| ir_types | split_parent_id | uuid? -> ir_types | set on each part of a split type (BR-MAKE-02) |
| ir_types | contract_section, contract_item | text?, text? | references printed on the IR (20 each) |
| ir_types | discipline, is_requestable | text, boolean | `MECH` or another discipline (needed for mapping, BR-OW-01); offered on SCR-new-ir |
| ir_type_attachment_steps | ir_type_id, step_no | uuid, smallint | unique together; run in `step_no` order (BR-MAKE-06) |
| ir_type_attachment_steps | discipline_folder | text | `^[A-Z]{2,6}$`, e.g. `DR`; drawings sit at type / discipline / floor |
| ir_type_attachment_steps | floor_source, fixed_floor_key | text, text? | `request` `fixed` `none`; the floor when `fixed` |
| ir_type_attachment_steps | role, include_subfolders | text, boolean | `main` or `backup` (only if main found nothing) |

Checks: a requestable type without parts has `official_text` and `short_code`; `placeholder`
needs `{FLOOR}` in `official_text`; a part is never itself split; a fixed level has empty
`allowed_floor_keys`; `covers_floor_keys` is non-empty exactly when the level is `all`.

## Mapping ([09](09-rules-register.md) BR-MAP-04, BR-MAP-06)

| Table | Column | Type | Meaning |
|---|---|---|---|
| mapping_rules | priority, action, ir_type_id | int, text, uuid? | unique, lower first; `map` (type required) or `ignore` |
| mapping_rules | keywords, exclusions | text[], text[] | any keyword at a word start; no exclusion present |
| mapping_rules | also_groups | jsonb | e.g. `[["riser"],["water","supply"]]`: each group needs one member |
| mapping_overrides | ir_no, reason | text, text | base number, unique, every revision; required (300) |
| mapping_overrides | action, ir_type_id, floor_id, villa_nos | text, uuid?, uuid?, text[]? | `set` or `ignore`; replacements when `set` |

## Civil status and open work ([13](13-rules-open-work.md))

| Table | Column | Type | Meaning |
|---|---|---|---|
| civil_items | key, label, kind | text x3 | slug; shown (80); `daily_report` `own_ir` `other_ir` (BR-OW-01) |
| civil_items | report_tab, heading, sub_heading | text? x3 | `daily_report` only (BR-OW-02) |
| civil_items | work_ir_type_id, work_floor_id | uuid?, uuid? | `own_ir` only: the work whose IR counts |
| civil_items | disciplines, words | text[]?, jsonb? | `other_ir` only; `{"any":[],"also":[[]],"none":[]}` |
| civil_items | code_set | text[]? | IR kinds: subset of `A` `B` `C` `D` `pending` (BR-OW-06) |
| civil_status | villa_id, civil_item_id | uuid, uuid | SNAPSHOT (sync-daily-report); primary key, no `id`; `daily_report` items only |
| civil_status | is_done, cell_text | boolean, text? | BR-OW-04; raw cell (40) |
| open_work_rules | ir_type_id, floor_id, item_keys | uuid, uuid?, text[] | the work (unique); `civil_items.key` list, empty = never opens |
| open_work | villa_id, ir_type_id, floor_id | uuid, uuid, uuid? | SNAPSHOT (recompute); unique together |
| open_work | state, governing_ir_id, missing | text, uuid? -> irs, text[] | BR-OW-10 state; BR-OW-09; unmet item keys |

A rule as fixtures, `packages/domain` and the admin API exchange it (keys, never ids):

```json
{ "work": { "ir_type": "dr-toilets", "floor": "ground" },
  "items": ["gf-plaster", "gf-toilet-membrane", "own-risers-ir"], "active": true }
```

A computed open-work row as the app reads it:

```json
{ "villa": "101", "ir_type": "dr-toilets", "floor": "ground", "state": "not_open",
  "governing_ir": null, "missing": ["gf-plaster"], "computed_at": "2027-01-05T08:00:00Z" }
```

## Earned value ([14](14-rules-earned-value.md); `npu` is `villa_types.villa_numbers_per_unit`)

| Table | Column | Type | Meaning |
|---|---|---|---|
| boq_items | key, villa_type_id, section, name | text, uuid, text, text | one priced contract line per type (20, 300) |
| boq_items | unit, level | text, text | one spelling each: `m` `m2` `m3` `no` `ls` `set` `kg`; `roof` `first` `ground` `below_slab` `outside` |
| boq_items | qty_per_unit, contract_units, rate | numeric x3 | `qpu`, `cu`, `rate` of BR-EV-01 |
| ev_activities | key, name, work_group, combine | text x4 | path (200); totals line (80); `any` or `all` (BR-EV-02) |
| ev_activity_ir_types | activity_id, ir_type_id, floor_id | uuid, uuid, uuid? | one work per link; unique together |
| ev_activity_ir_types | code_set | text[] | non-empty subset of `A` `B` `C` `pending` (BR-EV-09, OD-06) |
| ev_weights | boq_item_id, activity_id, weight | uuid, uuid, numeric | primary key pair; 0-1; per item total 1 or 0 |
| ev_status_periods | as_of, label, source_note | date, text, text? | unique `as_of`; where the figures came from (OD-08, 300) |
| ev_status_periods | state, published_by, published_at | text, uuid?, timestamptz? | `draft` or `published` |
| ev_status_quantities | period_id, boq_item_id, quantity | uuid, uuid, numeric | primary key pair; cumulative; supply delivered for 0% items (OD-07) |
| ev_snapshots | as_of, closes_month, status_period_id | date, text?, uuid? | SNAPSHOT (recompute); `YYYY-MM` when it freezes a month (BR-EV-11) |
| ev_snapshots | contract_value, earned_value | numeric, numeric | unrounded totals (BR-EV-10) |
| ev_snapshot_lines | snapshot_id, line_kind, ref_key | uuid, text, text | `item` `work` `villa` `month` `villa_activity` `kept` `supply` `contractor_month` `contractor_all` |
| ev_snapshot_lines | contract_value, quantity, earned_value, percent, detail | numeric? x4, jsonb? | per kind ([14](14-rules-earned-value.md), [15](15-rules-progress.md)); drill-down detail 4 KB |

Ranking lines live here because ranking shares the audience of earned value (OD-10, BR-PRG-08).

## Drawings, news, reference (drawings writer: API-agent-publish-catalogue)

| Table | Column | Type | Meaning |
|---|---|---|---|
| drawings | sha256, size_bytes | text, bigint | unique, 64 hex; object `drawings/<sha256>.pdf` (AD-12) |
| drawings | villa_type_key, discipline, floor_key, file_name | text, text, text?, text | type / discipline / floor; name (250) |
| drawings | revision_text, catalogue_version, removed_at | text?, text, timestamptz? | set by the server from the name: the digits after the first word `rev` (case ignored; `.` `_` `-` or spaces may sit between), leading zeros kept (`…-Rev02.pdf` gives `02`); no match gives null (20); published catalogue SHA-256; set when it leaves |
| news | title, body, is_published, published_at | text, text, boolean, timestamptz? | 120, 2000, plain text (SEC-16); first publish notifies |
| villa_type_rooms | villa_type_id, floor_id, room_name, room_count | uuid, uuid, text, smallint | wet rooms per type (60) |
| villa_type_rooms | fixtures, sort_order | jsonb, int | `[{"name":"WC","value":"1"}]`, at most 20 |
| villa_type_info | villa_type_id, facts, note | uuid, jsonb, text? | unique type; `[{"group":"ac","label":"Ground","value":"2"}]`, at most 12; 500 |

## Operations

**app_settings**: `key text primary key` (no `id`), `value jsonb`, `description text`,
`agent_visible boolean` (sent by API-agent-config). Each key has a type and range check in
API-admin-config-change. Non-secret values only: secrets are function secrets
([04](04-environments-accounts.md)); office-PC paths (`paths.*`) and agent `limits.*` and
`timings.*` live only in the agent's settings file ([16](16-pc-agent.md)). Why: the database is
reachable from the internet and does not need the network layout.

| Keys | Default | Owner |
|---|---|---|
| `project.name`, `project.time_zone` | `SouthMech`; IANA name set at setup | NFR-11, NFR-13 |
| `freshness.amber_hours`, `freshness.red_hours` | 2, 24 | NFR-05 |
| `register.*` except below (zones, aliases, patterns, prefix, guard) | as stated in [09](09-rules-register.md) | BR-REG, BR-MAP |
| `register.keep_imports` | 10 | retention, below |
| `requests.*`, `make.*` | as stated in [10](10-rules-ir-requests.md) | BR-REQ, BR-MAKE |
| `requests.max_attempts` | 3 | AG-37 ([17](17-pc-agent-safety.md)) |
| `code_c.*` except below | as stated in [11](11-rules-code-c.md) | BR-CC-08 |
| `code_c.upload_reply_pages` | false; on only once OD-02 allows copying replies | BR-CC-10, AG-12 |
| `daily_report.tabs`, `daily_report.max_done_drop_share` | set at setup; 0.05 | BR-OW-02, BR-OW-05 |
| `ev.close_day`; `progress.months_shown`; `ranking.*` | as stated in [14](14-rules-earned-value.md), [15](15-rules-progress.md) | BR-EV, BR-PRG |
| `notifications.*` (`keep_days` 90, OD-15) | as stated in [12](12-rules-notifications.md) | BR-NOT-03, -08, -10; admin alerts |
| `push.ttl_seconds`, `push.expire_hours`, `push.max_attempts`, `push.max_devices_per_user` | 172800, 48, 6, 5 | BR-NOT-06, BR-NOT-07 |
| `agent.live_enabled`, `agent.min_version` | false; set per release | AG-32, AG-08 |
| `agent.stale_after_minutes`, `agent.expected_hours` | 30; `{"from":"06:00","to":"22:00"}` | NFR-04, AG-31 |
| `recompute.debounce_seconds`, `recompute.lease_minutes` | 60, 10 | API-job-recompute |
| `storage.signed_url_seconds` | 300 | SEC-18 |
| `reference.site_map`; `ops.usage_reading` | `{"path":null,"sha256":null}`; null | SCR-map; NFR-08 |

| Table | Column | Type | Meaning |
|---|---|---|---|
| audit_log | id, at, target_table, target_key | bigint identity, timestamptz, text, text | no `updated_*`, never changed (SEC-20); the row changed |
| audit_log | actor_id, actor_role, action | uuid?, text, text | null actor = a job; e.g. `config.update`, `code_c.answer` |
| audit_log | before, after, reason | jsonb?, jsonb?, text? | full row images; reason 300 |
| audit_log | client_uuid, result | uuid?, jsonb? | unique: a replay returns `result` (idempotency) |
| agent_runs | run_uuid, instance_name, agent_version, mode | uuid, text, text, text | one row per agent cycle; unique run; `shadow` or `live` |
| agent_runs | started_at, last_seen_at, finished_at | timestamptz x2, timestamptz? | `last_seen_at` = heartbeat |
| agent_runs | outcome, jobs, checks | text?, jsonb?, jsonb? | checked: `ok` `partial` `failed` `skipped` (the same values per job); per-job outcome, code and counts; reachability, disk, clock (AG-14) |
| derived_runs | kind, trigger, state | text x3 | `recompute` `daily-report-sync` `push-send` `cleanup`; what asked; below |
| derived_runs | not_before, started_at, lease_expires_at, finished_at | timestamptz? x4 | debounce and lease ([08](08-server-api.md)) |
| derived_runs | inputs, outputs, findings | jsonb? x3 | versions read; counts written; data-health items |
| derived_runs | held_payload, decided_by, decided_at, error_code | jsonb?, uuid?, timestamptz?, text? | a held Daily Report parse (BR-OW-05) and its decision |

`derived_runs.state`: `queued` `running` `succeeded` `failed` `held` `abandoned` `skipped`, with one
`running` and one `queued` row per `kind` at most (partial unique indexes). `inputs` holds the ids
read: `register_import_id`, `daily_report_run_id`, `config_audit_id`, `status_period_id`; the
`config_audit_id` is the highest `audit_log.id` read, so every config change is traceable.
`findings` items: `{"kind":"unmapped_subject","ref":"IR base 00001 Rev00","detail":"…"}`.

**Snapshot tables.** `recompute` upserts `irs`, `ir_villas`, `code_c_items` (create, close) by
natural key and never deletes them; it replaces `open_work` and inserts `ev_snapshots` with lines.
`sync-daily-report` replaces `civil_status` whole, or leaves it unchanged when held. Screens show
a row's `computed_at` column (NFR-05); its `derived_run_id` leads to the run's `inputs`.

## Storage buckets (all private, SEC-18; company files copied only after OD-02)

| Bucket | Path | Read | Write | Limits |
|---|---|---|---|---|
| `drawings` | `<sha256>.pdf` | signed-in people, signed link | agent, insert only | PDF; per-file cap M-DOC |
| `reply-pages` | `<sha256>.pdf` (page one only) | signed-in people, signed link | agent, insert only | PDF, 5 MB |
| `reference` | `villa-types/<key>.jpg`, `site-map/<sha256>.json` | signed-in people | `super_admin` (admin console) | image 2 MB, JSON 5 MB |

## Retention (removed by API-job-cleanup unless stated)

| Data | Kept |
|---|---|
| `ir_requests`, `ir_request_events`, `code_c_items`, `irs` | forever (OD-15); left IRs keep `removed_at` |
| `notifications`; `push_outbox` | `notifications.keep_days`; 7 days after a final state |
| `register_rows` | last `register.keep_imports` applied imports; others 30 days |
| `register_imports`; `agent_runs`; `derived_runs` | 1 year; 180 days; 90 days (latest succeeded per kind kept) |
| `ev_snapshots` + lines | last 30, every month-closing one forever; `villa_activity` lines of the latest only |
| `audit_log` | at least 3 years (SEC-20) |
| `drawings`; `reply-pages` objects | 30 days after leaving the catalogue; as long as their item |
| Backups | NFR-09 (CI export, outside the database) |

## Migration rules (M-MIGR in [method/08](../method/08-code-and-repo-rules.md), plus:)

1. Hand-written SQL in `supabase/migrations/`, `<UTC timestamp>_<topic>.sql`, one topic each; no
   dashboard-generated diff, no schema change through any dashboard.
2. A migration adding a table also enables RLS and adds its policies, grants and `supabase/tests/`
   tests (SEC-09, SEC-28); a fresh Auditor reviews it before merge (M-AUDIT).
3. Order: `local`, then `staging` with all tests green, then `production` only at a gate with the
   Owner's approval (M-GATE). CI checks staging's schema equals the migrations (command: M-DOC).
4. Destructive change in two releases: stop using the column or table, then drop it. Data
   migrations are idempotent; demo seed data exists only in `local` and `staging`.
