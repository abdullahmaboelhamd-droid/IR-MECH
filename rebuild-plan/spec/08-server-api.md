# 08 Server API, scheduled jobs and errors

Every server write, by caller. Tables: [05](05-data-model-core.md), [06](06-data-model-config.md);
SEC-nn, access matrix: [07](07-security.md). Schedulers and platform limits: verify first (M-DOC).

## 1. Common rules
1. **EF** = Edge Function `supabase/functions/<name>`, HTTPS POST, JSON body; **RPC** = SQL function
   `public.<name>`. Anything that applies a business rule, uses a secret, or serves the agent or a
   job is an EF; RPC only for writes with no rule. Callers: a person's or the agent's session, or a
   job with the job token (SEC-21); SEC-10/SEC-11 apply first, then the entry's "Who".
2. Inputs are checked against a schema exported by `packages/domain` (the app uses the same one);
   unknown fields are refused (SEC-15); bodies are at most 1 MB unless stated. Canonical JSON (for
   checksums): UTF-8, keys sorted, no insignificant spaces; SHA-256 in lower-case hex.
3. Writes: the EF decides with `packages/domain`, then calls one `private.*` SQL function that
   re-checks preconditions (state, `updated_at`) and writes rows, events and audit row in one
   transaction. Why: the rule runs once, and a stale or concurrent change is still refused.
4. Idempotency (M-IDEMP): person operations carry `client_uuid` (AD-11); the first result is kept in
   `audit_log.result`, a replay returns it. Agent keys: AG-47 ([17](17-pc-agent-safety.md)). Success
   is `{"ok": true, ...}`. Screens read under RLS ([07](07-security.md)) except API-freshness-summary.

## 2. Error model
EF: HTTP status below, body `{"ok": false, "error": {"code", "field", "detail"}}` (SEC-27). RPC:
`raise exception`, errcode `P0001`, message = code, detail = that JSON. The app shows the text
below (DS-13, [21](21-design-system.md)), `{…}` filled from `detail`; unknown code: SERVER_ERROR's.

| Code | HTTP | When | The app shows |
|---|---|---|---|
| NOT_SIGNED_IN | 401 | no or expired session | "Your sign-in has ended. Please sign in again." |
| PASSWORD_CHANGE_REQUIRED | 403 | SEC-04 | "Choose a new password to continue." |
| ACCOUNT_DISABLED | 403 | `is_active` false | "This account is turned off. Ask the administrator." |
| FORBIDDEN | 403 | role not allowed | "Your account cannot do this." |
| INVALID_INPUT | 400 | schema check failed | "Something in this form is not valid: {field}." |
| NOT_FOUND | 404 | id unknown or not visible | "This item no longer exists. Refresh and try again." |
| STALE_VERSION | 409 | `updated_at` changed meanwhile | "Someone changed this first. Refresh to see the latest." |
| INVALID_STATE | 409 | transition not allowed now | "This can no longer be done: {reason}." |
| UNKNOWN_VILLA | 422 | villa not in `villas` | "Villa {villa} is not in the villa list." |
| FLOOR_REQUIRED | 422 | BR-REQ-01 | "Choose a floor for {work}." |
| INACTIVE_OPTION | 422 | list row inactive | "{name} is no longer offered. Refresh the lists." |
| TOO_MANY_ITEMS | 422 | above a limit | "Too many ({count}). At most {max} per send: split it." |
| NOT_CURRENT | 409 | BR-CC-11 | "Rev{seen} is no longer current: Rev{current} is in the register." |
| ASSIGNED_TO_OTHER | 403 | BR-CC-03 | "This item is assigned to {name}." |
| USER_NAME_TAKEN | 409 | BR-ACC-02 | "This user name is already used." |
| WEAK_PASSWORD | 422 | SEC-03 | "Use 12 to 64 characters, not common and without your user name." |
| WRONG_PASSWORD | 403 | current password wrong | "The current password is wrong." |
| LAST_SUPER_ADMIN | 409 | BR-ACC-04 | "There must always be one active administrator." |
| RATE_LIMITED | 429 | SEC-06 | "Too many attempts. Wait {minutes} minutes." |
| VALIDATION_FAILED | 422 | a config rule refused the save | "Not saved: {reason}." |
| SERVER_ERROR | 500 | anything else (logged, SEC-27) | "Something went wrong. Try again; if it repeats, tell the administrator." |

Agent-only (texts: [20](20-admin-console.md)): VERSION_TOO_OLD 426; MODE_MISMATCH, REGISTER_STALE,
CLAIM_LOST 409; IMPORT_INCOMPLETE, MISSING_FILES 422. App-only: SIGN_IN_FAILED "User name or password
is wrong." (SEC-01); OFFLINE "No connection. Saved on this phone; it will be sent when you are online."

## 3. Signed-in person operations
- **API-submit-ir-requests** (EF `submit-ir-requests`). Who: `engineer`, `manager` (OD-09),
  `super_admin`. Key: `batch_id` and each `client_uuid`. In: `{batch_id, contractor_id,
  request_stage_id, requested_at, items: [{client_uuid, villa_no, ir_type_id, floor_id|null}]}`.
  Out: `{items: [{client_uuid, request_id, state, outcome_code}]}`. Effects: BR-REQ-01 on every
  item (one failure refuses the whole send, naming the field); pairs (BR-REQ-03); duplicates stored
  as `duplicate` (BR-REQ-05), the rest `queued`; a `submitted` event each. Limits:
  `requests.max_per_send` items; `requested_at` within the last 30 days, at most 5 minutes ahead.
- **API-cancel-ir-request** (EF `cancel-ir-request`). Who: the requester, `manager`, `super_admin`.
  In: `{client_uuid, request_id}`. Out: `{state}`. Effects: `queued` -> `cancelled` (BR-REQ-06);
  `claimed`: INVALID_STATE; a `resubmit` is cancelled only by answering "Not ready" (BR-CC-02).
- **API-answer-code-c** (EF `answer-code-c`). Who: BR-CC-03 (OD-11). In: `{client_uuid,
  code_c_item_id, answer: "resubmit"|"not_ready", seen_revision}`. Out: `{state, request_id}`.
  Effects: BR-CC-02. Errors: NOT_CURRENT, ASSIGNED_TO_OTHER, INVALID_STATE.
- **API-type-code-c-comment** (EF `type-code-c-comment`). Who: as BR-CC-03. In: `{client_uuid,
  code_c_item_id, comment}` (1-900 characters). Effects: stored as `typed` with typist (BR-CC-09).
- **API-assign-code-c** (EF `assign-code-c`). Who: `manager`, `super_admin`. In: `{client_uuid,
  code_c_item_id, assignee_id|null}`, an active `engineer`. Effects: BR-CC-07; assignee notified.
- **API-mark-notifications-read** (RPC `mark_notifications_read`). Who: any person. In: `{ids}`
  (1-200) or `{all_before}`. Effects: `read_at` on the caller's own rows; a repeat changes nothing.
- **API-push-subscribe**, **API-push-unsubscribe** (RPC `push_subscribe`, `push_unsubscribe`).
  Who: any person. In: `{endpoint, p256dh, auth, device_label}`; `{endpoint}`. Effects (BR-NOT-06):
  upsert by endpoint, owner = caller; at most `push.max_devices_per_user` devices per user, oldest
  removed; unsubscribe: own row only.
- **API-change-password** (EF `change-password`). Who: any person, also in the SEC-04 state. In:
  `{current_password, new_password}`. Effects: current checked by the auth service; SEC-03; set;
  `must_change_password` cleared; other sessions ended; audited without values. Online only.
- **API-freshness-summary** (RPC `freshness_summary`, `security definer`). Who: any person. In:
  `{}`. Out, nothing else: `{register_as_of, daily_report_as_of, calculated_at, drawings_as_of,
  agent_last_seen_at}`, each a time or null, meaning as in AC-common-03 ([18](18-screens-field.md)),
  from `register_imports.created_at`, `derived_runs.finished_at` (`daily-report-sync`, `recompute`),
  `agent_runs` (`jobs.drawings-sync.last_success_at`, `last_seen_at`); those tables stay closed.

## 4. `super_admin` operations (each audited with before and after)
- **API-admin-create-account**, **API-admin-set-role**, **API-admin-set-active**,
  **API-admin-reset-password** (EF `admin-accounts`, field `action`). In: `{client_uuid, action}`
  plus `user_name, display_name, role` (create), `profile_id, role` (set-role), `profile_id,
  active` (set-active) or `profile_id` (reset). Effects: BR-ACC-02..07; create, reset and re-enable
  return `temporary_password` once (a replay returns `null`; never stored readable or logged);
  disable ends sessions and deletes push subscriptions. Role `agent` only at create, if none is
  active. Errors: USER_NAME_TAKEN, LAST_SUPER_ADMIN, FORBIDDEN (own role).
- **API-admin-config-change** (EF `admin-config`). In: `{client_uuid, reason?, changes: [{table,
  op: "insert"|"update"|"deactivate"|"delete"|"publish", key_or_id, values,
  expected_updated_at}]}`, at most 500 (an EV weight grid fits), `table` a config table of 05/06.
  Effects: each change validated by its rules (for example BR-OW-07, BR-EV-09, BR-MAKE-04, unique
  mapping priority, `app_settings` key checks), then all written in one transaction or none
  (VALIDATION_FAILED, STALE_VERSION); recompute requested if a rule input changed; news notifies.
- **API-admin-config-revert** (EF `admin-config`, `op: "revert"`). In: `{client_uuid, audit_id}`.
  Effects: writes back the audited `before` if the row still equals `after`, else STALE_VERSION.
- **API-admin-confirm-import** (EF `admin-confirm-import`). In: `{client_uuid, source:
  "register"|"daily_report", id, decision: "apply"|"reject", reason}`. Effects: only on a `held`
  import or sync; apply makes it current and requests a recompute (BR-REG-09, BR-OW-05).
- **API-admin-requeue-request** (EF `admin-requeue-request`). In: `{client_uuid, request_id,
  reason}`. Effects: `failed` -> `queued`, attempts reset, event `requeued` (AG-38).
- **API-admin-request-recompute** (EF `admin-recompute`). In: `{client_uuid, reclose_month?}`
  (`YYYY-MM`). Effects: requests a recompute now; with a month, re-closes it (BR-EV-11).
- **API-admin-import-legacy** (EF `admin-import-legacy`; AG-60, deleted after G6). In:
  `{client_uuid, table, rows: [{legacy_key, values}]}`, at most 1,000 rows, `table` one of the
  migrated tables of [23](23-migration-cutover.md). Effects: upsert on the legacy key (requests:
  `client_uuid` per AG-62; config rows: `key`), `origin = legacy_import`, no notifications.
  Staging only: the AG-66 task may call it with the AG-60 import token (SEC-21) instead.

## 5. Agent operations (role `agent` only, used by [16](16-pc-agent.md); internal names in brackets)
- **API-agent-config** [`agent_config`] begins a run, once per cycle (AG-08). Key: `run_uuid`.
  In: `{run_uuid, instance_name, agent_version, mode}`. Out: `{run_id, server_time, project_date,
  live_enabled, min_version, settings` (`agent_visible` keys)`, last_register_sha256,
  catalogue_version}`; below `min_version`: VERSION_TOO_OLD (AG-08: exit 2).
- **API-agent-register-import** [`agent_register_import`], field `phase`. **begin** `{run_id, source:
  "pc_file"|"cloud_sheet", source_sha256, source_modified_at, row_count, batch_count,
  parser_version}` -> `{import_id, status: "new"|"resume"|"duplicate", batches_received}`;
  `duplicate` = the last applied file, recorded `unchanged` (BR-REG-02). **batch** `{import_id,
  batch_no, checksum, rows}`: at most 1,000 rows and 2 MB, `checksum` = SHA-256 of the canonical
  rows, a stored `batch_no` replies `duplicate`, rows outside `register.zones` counted, not stored
  (BR-REG-05). **finish** `{import_id, row_count, checksum}` (SHA-256 of the batch checksums joined
  in order) -> `applied` (recompute requested), `held` (BR-REG-09, admin told) or `rejected`
  (IMPORT_INCOMPLETE).
- **API-agent-claim-request** [`agent_claim_request`]. In: `{run_id, mode, dry_run}`. Refused:
  MODE_MISMATCH unless `mode` is `live` exactly when `agent.live_enabled` is true (AG-32);
  REGISTER_STALE (BR-REQ-06). Effects: expired claims return to `queued` (event `released`); the
  oldest `queued` request is locked (`for update skip locked`; shadow mode skips those with
  `shadow_result_at`); BR-REQ-05 and BR-MAKE-09 are re-checked (failing: `duplicate`, or
  `cancelled` with `register_changed`; then the next one); it becomes `claimed`: new `claim_token`,
  lease `make.claim_timeout_minutes`, `generated_on` set at the first claim only. Out: `{request:
  null}` or `{request_id, claim_token, claim_expires_at, generated_on, kind, attachments_required,
  parts}`, the orders stored at first claim (AG-46). `dry_run`: same output, nothing changed.
- **API-agent-claim-shadow** [`agent_claim_shadow`] (AG-66; never deployed to production). In:
  `{run_id, request_id}` of a processed `legacy_import` request. Out: as a claim, without token or
  lease, plus `register_import_id`: orders from the last import applied before the legacy made it
  (`legacy_raw`), dated that day, or the failed re-check's `outcome_code`. Changes nothing.
- **API-agent-report-request** [`agent_report_request`]. Key: request id + claim token (stale:
  CLAIM_LOST, logged, AG-46). In: `{request_id, claim_token, destination: "delivery"|"shadow",
  note?, parts: [{ir_type, outcome: "delivered"|"already_present"|"publish_retry"|"failed",
  reason?, folder?, manifest: [{file, size, sha256}]}]}`. Effects: `shadow` -> `queued`,
  `shadow_result_at`, event `shadow_result`. `delivery`: BR-MAKE-02 gives `delivered`
  (`already_present` counts) or `failed`; `publish_retry` -> `queued`, attempts + 1, `failed`
  (`publish_failed`) at `requests.max_attempts`; resubmits move their Code C item (BR-CC-02);
  notifications per [12](12-rules-notifications.md). `outcome_code`: `delivered`,
  `delivered_no_drawings`, `delivered_partial`, `duplicate_request`, `duplicate_register`,
  `duplicate_code_c`, `register_changed`, `publish_failed`, `generator_error`, `name_taken` (AG-38),
  or an AG-35 reason.
- **API-agent-reply-targets** [`agent_reply_targets`]. Out: `{settings_version, settings`
  (`code_c.*`)`, upload_reply_pages, items: [{code_c_item_id, file_name, last_file_sha256,
  last_settings_version, need_page}]}`, at most 500: open items lacking a comment (within
  `code_c.comment_retry_days`) or an uploaded page.
- **API-agent-report-reply** [`agent_report_reply`]. Key: item + file hash + settings version.
  In: `{run_id, results: [{code_c_item_id, file_sha256, settings_version, result:
  "read"|"no_text"|"not_found", raw_text?, page_sha256?}]}`, at most 100. Effects:
  `packages/domain` applies BR-CC-08 to `raw_text`; the result is stored as `extracted` unless a
  typed comment exists; `reply_page_sha256` is set only if that object is in `reply-pages`.
- **API-agent-drawings-status** [`agent_drawings_status`]. Out: `{catalogue_version, stored}`.
- **API-agent-publish-catalogue** [`agent_publish_catalogue`]. In: `{version, files:
  [{villa_type, discipline, floor, file_name, size, sha256}]}`, at most 2,000. Checks: `version`
  = SHA-256 of the canonical `files`; each file stored with that size, else MISSING_FILES.
  Effects: same version -> `unchanged`; else `drawings` swapped in one transaction (`removed_at`).
- **API-agent-heartbeat** [`agent_heartbeat`] ends a run (AG-14). Key: `run_id`. In: `{run_id,
  started_at, ended_at?, outcome, jobs: {<job>: {outcome, code?, counts, last_success_at}}, checks:
  {reachable: {<paths key>: bool}, free_disk_mb, clock_offset_seconds, settings_fingerprint}}`.
  Effects: `agent_runs.last_seen_at`; `finished_at` when `ended_at` is given.

## 6. Scheduled jobs (database scheduler + job token, else a CI schedule, AD-14; project time)
- **API-job-sync-daily-report** (EF `sync-daily-report`): every 30 minutes 05:00-21:00 and at 02:00
  posts the token to the reader (SEC-21), parses (BR-OW-02..05): unchanged: skip; large drop: `held`;
  else replaces `civil_status`, requests a recompute. Failure keeps the last good data and its cause.
- **API-job-recompute** (EF `recompute`): section 7. Each EF job run is a `derived_runs` row.
- **API-job-push-send** (EF `push-send`): every minute, due `pending` rows oldest first, at most 500
  per run; BR-NOT-06/07 ([12](12-rules-notifications.md)) set `sent`, `gone`, `failed` or `expired`.
- **API-job-nightly-export**: the CI backup of NFR-09, 01:30, read-only credential, so no
  `derived_runs` row; the CI service emails a failed run.
- **API-job-cleanup** (EF `cleanup`, 03:00): applies the retention of [06](06-data-model-config.md).
- **API-job-watch** (SQL, every 5 minutes): runs past their lease -> `abandoned`; raises and clears
  the `admin.agent_silent` and `admin.queue_stale` alerts (BR-NOT-08; NFR-04, AG-31).

## 7. Recompute triggers and single-flight
Triggers: an applied register import; a changed or accepted Daily Report sync; a config change or
revert touching a rule input; a request or Code C state change (BR-OW-08); a manual request; 02:30
nightly, which also closes months on `ev.close_day` (BR-EV-11).

1. A trigger upserts the one `queued` `recompute` row in `derived_runs`, keeping the earliest
   `not_before` (now + `recompute.debounce_seconds`): a burst of changes costs one run. Every
   minute the scheduler calls `recompute` if that row is due.
2. The run turns it `running` with `lease_expires_at` = now + `recompute.lease_minutes`; the
   partial unique index allows one `running` row per kind, so a second caller exits `skipped`.
   Triggers during the run make a new `queued` row: no change is lost. API-job-watch frees a slot
   whose lease passed.
3. It records `inputs`, runs `packages/domain`, then calls `private.recompute_apply(run_id, result)`:
   one transaction that writes nothing unless the lease is still its own and unexpired. Why: a slow,
   stale run must never overwrite a newer result. `sync-daily-report` uses the same pattern.
