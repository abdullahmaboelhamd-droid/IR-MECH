# 16. PC agent: runtime, settings, jobs, scheduling

The PC agent is the V1 program on one office PC and the only component that touches the network
drive ([AD-07](03-architecture.md), [OD-01](25-owner-decisions.md)). It **extracts and transports;
it interprets nothing**: every decision about IR identity, villas, codes, zones or duplicates is
made on the server by `packages/domain` (AD-03), because the legacy decided these in several places
that disagreed. Modes, publishing, failures, tests and the doctor: [17](17-pc-agent-safety.md).
IDs: AG-01..29 here, AG-30..59 in spec/17.

## 1. Runtime and layout

- **AG-01** Python: the current stable release at the start of the work, pinned exactly in
  `agent/.python-version` and `requires-python`, installed from the vendor's official installer.
- **AG-02** Each installed version has its own virtual environment. Dependencies are pinned exactly,
  with hashes, in a lock file; installing MUST fail on an unpinned or hash-mismatched package. Each
  dependency has a decision record (M-DEP); check the PDF library's licence (some are copyleft).
- **AG-03** Code layout in the private repository (AD-04):

```
agent/  pyproject.toml, lock file, .python-version, settings.example.toml (keys, no values)
  install/  task template, install and update scripts     migrate/  one-off imports (spec/23)
  tests/    unit, characterization (AG-50), fake backend
  southmech_agent/  cli, settings, credential, lock, state, logs, api (backend client), publish
            (AG-36), fsguard (the only module that touches files, AG-41), compare/ (spec/23)
    jobs/        register_sync, make_irs, reply_comments, drawings_sync, health
    generator/   adapter.py (the one adapter function, AD-08) and legacy/ (copied unchanged)
```

- **AG-04** On the PC everything lives under the **agent root** (variable `SOUTHMECH_AGENT_HOME`;
  default: `SouthMech\agent` under the Windows ProgramData folder): `versions\<version>\`,
  `agent-settings.toml`, `state\`, `work\`, `shadow-output\`, `logs\`, `agent.lock`. The scheduler
  runs only an installed tagged release, never a working copy: a half-done branch must never run.

## 2. Settings and credential

- **AG-05** One TOML file, `agent-settings.toml` in the agent root, never in a repository. Unknown
  keys are an error (a typo must fail loudly). A missing or unknown `mode` means `shadow`.
- **AG-06** Network locations MUST be in UNC form (`\\server\share\...`), never a drive letter:
  mapped letters belong to an interactive logon and are usually absent when the task runs with no
  one logged on (verify: M-DOC). Write paths in single quotes, where backslash is not an escape.

| Key | Meaning | Default |
|---|---|---|
| `mode` | `shadow` or `live` ([17](17-pc-agent-safety.md) section 1) | `shadow` |
| `agent.instance_name` | Host label on `SCR-admin-data-health`, at most 60 characters | required |
| `backend.url`, `backend.anon_key` | Backend project address and its public key (kept out of the repo) | required |
| `backend.agent_user` | User name of the `agent` account | required |
| `backend.credential_name` | Credential Manager entry holding that account's password | `SouthMech agent` |
| `paths.register_file` | The DC register, an Excel binary workbook. Read-only | required |
| `paths.reply_folders` | Consultant reply PDF folders, searched in order. Read-only | required |
| `paths.ir_form_folder`, `paths.ir_template_file`, `paths.attachments_folder` | IR form folder, the tree the live legacy generator really uses (recorded in WP-0.3); the IR template the adapter fills (AD-08); the attachment tree of BR-MAKE-06, villa type / discipline / floor. Read-only | required; `<ir_form_folder>\IR_TEMPLATE.docx`; `<ir_form_folder>\ATTACHMENT` |
| `paths.drawings_folder` | Drawing tree uploaded by drawings-sync: villa type / discipline / floor. Read-only | = `paths.attachments_folder` |
| `paths.ir_delivery_folder` | Where DC picks up IR packages. Written only in live mode | required |
| `paths.shadow_output_folder` | Shadow packages; MUST be on a local disk | `<root>\shadow-output` |
| `paths.work_folder`, `paths.log_folder` | Local scratch (copies, builds); logs | `<root>\work`, `<root>\logs` |
| `jobs.register_sync`, `jobs.make_irs`, `jobs.reply_comments`, `jobs.drawings_sync` | Run this job each cycle (health always runs) | `true` |
| `timings.cycle_budget_minutes` | No new work starts after this | 12 |
| `timings.http_timeout_seconds`, `timings.backend_retry_delays_seconds`, `timings.path_timeout_seconds` | One backend call; waits between its retries; reachability check of one network path | 30; [5, 15, 45]; 10 |
| `timings.register_copy_attempts`, `timings.register_copy_wait_seconds`, `timings.rename_attempts`, `timings.rename_wait_seconds` | Copy tries and wait (BR-REG-02); publish rename tries and wait | 3; 20; 5; 3 |
| `limits.packages_per_cycle`, `limits.register_batch_rows`, `limits.min_free_disk_mb` | Work caps | 10; 500; 2048 |
| `logging.keep_days`, `logging.max_file_mb` | Log rotation | 30; 10 |
| `live.legacy_task_name` | Legacy scheduled job checked by the coexistence guard (AG-33) | required in live |

Example with the required keys (`settings.example.toml`; every other key takes its default):

```toml
mode = "shadow"
agent = { instance_name = "" }
backend = { url = "", anon_key = "", agent_user = "" }
paths = { register_file = '', reply_folders = [''], ir_form_folder = '', ir_delivery_folder = '' }
live = { legacy_task_name = '' }
```

- **AG-07** The `agent` account's password lives only in Windows Credential Manager under
  `backend.credential_name`, written by `set-credential` at a hidden prompt; never in a file, log,
  command line or chat (M-SECRET). An entry is visible only to the Windows account that stored it,
  so it MUST be stored by the account the scheduled task runs as.
- **AG-08** Each cycle calls `API-agent-config` once, before its first job. It returns the run id,
  the agent-visible app settings ([06](06-data-model-config.md): header aliases, Code C box and
  markers, reply upload switch), `live_enabled`, the minimum agent version (below it:
  VERSION_TOO_OLD, exit 2), server time, the last applied register SHA-256 and the catalogue
  version. Why: one definition, shared with the V2 importer ([24](24-v2-off-the-network-drive.md)).

## 3. Server operations used

Signed in as `agent`, it calls only these; [08](08-server-api.md) section 5 holds every contract,
and its names and fields win: `API-agent-config` (AG-08); `API-agent-register-import`, phases
`begin`, `batch`, `finish` (AG-10); `API-agent-claim-request`, `API-agent-report-request` (AG-11);
`API-agent-reply-targets`, `API-agent-report-reply` (AG-12); `API-agent-drawings-status`,
`API-agent-publish-catalogue` (AG-13); `API-agent-heartbeat` (AG-14); on staging only,
`API-agent-claim-shadow` (AG-66). Files go to the private buckets `drawings` and `reply-pages` as
`<sha256>.pdf`, so every upload is idempotent.

## 4. Jobs (one cycle = these, in this order)

Each job records outcome `ok`, `partial`, `failed` or `skipped` (the values of `agent_runs.outcome`,
[06](06-data-model-config.md)) and, unless plain `ok`, one code: `unchanged`, `held`,
`register_busy`, `register_stale`, `source_unreachable`, `parse_failed`, `backend_unreachable`,
`auth_failed`, `budget`, `safety_stop`, `crash`. One job's failure never stops the next.

**AG-10 register-sync.** In: `paths.register_file`. Out: one import ([09](09-rules-register.md)).
1. Not reachable within `timings.path_timeout_seconds`: `source_unreachable`.
2. Copy it into `work\` and fingerprint it as BR-REG-02 says; still changing or locked after the
   tries: `register_busy`. Same SHA-256 as the last applied one (AG-08): `unchanged`, stop.
3. Parse the copy into normalised rows by BR-REG-01, adding `source_ref`. Send every row: zone
   filtering and all meaning are server rules. A missing header: `parse_failed`, naming it.
4. `API-agent-register-import` phase `begin`: `source = pc_file`, file SHA-256, modified time, row
   and batch counts (batches of `limits.register_batch_rows`), parser version; it returns
   `import_id`. `duplicate`: `unchanged`, stop; `resume`: send only batches missing from
   `batches_received`. Then phase `batch` per `batch_no` with its checksum, then phase `finish`.
5. `finish` gives `applied`: `ok`; `held` (BR-REG-09): `held`, never re-sent, `super_admin`
   decides on `SCR-admin-data-health`; `rejected`: `failed` with the server's code. Delete the copy;
   save state (AG-45).

**AG-11 make-irs.** In: queued requests ([10](10-rules-ir-requests.md)), the template and attachment tree.
1. `API-agent-claim-request` (`run_id`, `mode`, `dry_run`) returns at most one request: claim
   token, lease end and one package order per part (BR-MAKE-01, BR-MAKE-02). `request: null`: stop.
   REGISTER_STALE (BR-REQ-06): `skipped`, `register_stale`; MODE_MISMATCH: `safety_stop` (AG-48).
2. For each part: build under `work\` through the adapter with the order unchanged and the clock set
   to the order's make date (a wrong PC clock must not misdate an IR); verify (AG-35); publish
   (AG-36), which also handles an existing folder (AG-38).
3. Generator or verification error, or "name taken": the part `failed` with its reason; a
   temporary write problem: `publish_retry` (AG-37).
4. `API-agent-report-request`: claim token, destination `delivery` or `shadow`, note (300) and,
   per part, outcome, folder name, manifest (file, size, SHA-256). Delete the build.
5. Repeat until `limits.packages_per_cycle` or the cycle budget is reached.

**AG-12 reply-comments.** In: `paths.reply_folders`; `API-agent-reply-targets` (Code C items due a
read: file name, last file hash, last settings version; the server applies BR-CC-08's retry window).
1. Find the file by exact name (case ignored) in each folder in order. None: result `not_found`.
2. Copy to `work\`, hash it. Same hash and same settings version as last time: skip (deterministic).
3. Extract the raw text and annotation text inside the configured box on the configured page, only
   if the page holds every marker text (BR-CC-08). No cleaning, no OCR: the domain filters.
4. When `code_c.upload_reply_pages` is on and [OD-02](25-owner-decisions.md) allows, upload page
   one as a one-page PDF to `reply-pages`. `API-agent-report-reply`: item, file hash, settings
   version, result (`read`, `no_text`, `not_found`), raw text, page hash.

**AG-13 drawings-sync.** In: `paths.drawings_folder`.
1. List `*.pdf` exactly at villa type / discipline / floor / file; skip names starting `~` or `.`;
   report any other PDF as `bad_path` (not fatal).
2. Hash each file, reusing the local cache when (path, size, modified time) is unchanged; one that
   does not start with `%PDF` or lacks `%%EOF` in its last 4 KiB is reported `bad_pdf`.
3. `API-agent-drawings-status`; upload only hashes not yet stored; past the budget: next cycle.
4. Catalogue = sorted rows (villa type, discipline, floor, file name, size, SHA-256); version = the
   SHA-256 of the canonical rows ([08](08-server-api.md)). Same as the server's: `unchanged`; else
   `API-agent-publish-catalogue` (swapped in one step; MISSING_FILES unless every hash is stored).
   Never deletes stored files. Names go unchanged: the server derives `revision_text`
   ([06](06-data-model-config.md)); what the library shows, mirrors included: AC-drawings-06
   ([19](19-screens-insight.md)).

**AG-14 health.** Always last, even after another job crashed. `API-agent-heartbeat`: run id,
times, run outcome (the first of `failed`, `partial`, `ok`, `skipped` that any job has), per job
outcome, code, counts and last success, reachability of each `paths.*` key (never contents), free
disk, PC-to-server clock offset, settings fingerprint (no secrets).

## 5. Command line and exit codes

- **AG-20** `southmech-agent run [--job NAME] [--dry-run]`, `doctor` (AG-55), `set-credential`,
  `version`; each accepts `--home PATH` to pick the agent root (one root per environment).
  `--dry-run` reads sources, builds in a temporary folder deleted before exit, calls only
  `API-agent-config` and reads (`API-agent-claim-request` with `dry_run: true`, reply targets,
  drawings status), writes nothing but its log. Observed (legacy): its test mode wrote files and
  made real calls anyway.
- **AG-21** Exit codes: 0 every job `ok` or `skipped`; 1 a job failed (retryable); 2 settings,
  credential or version problem (will not fix itself); 3 another instance holds the lock; 4 safety
  stop (AG-33); 5 unexpected crash, logged with its trace, secrets removed.

## 6. Scheduling, lock, logs, updates

- **AG-22** Task Scheduler task `SouthMech PC agent`: every 15 minutes indefinitely; run whether the
  user is logged on or not, password stored; no new instance while one runs; stop after 14 minutes;
  start when available. Verify each setting with Microsoft's current documentation (M-DOC). Observed
  (legacy): hourly, only while one user was logged on, no lock; one run in three ended in errors.
- **AG-23** It runs as the Owner's Windows account; after a Windows password change he re-enters it
  in the task (the silence alarm, AG-31, catches a forgotten one). If policy forbids it: ask him.
- **AG-24** Lock: an operating-system exclusive lock on `agent.lock` for the whole run, released by
  the system if the process dies, so a crash never blocks later runs. Busy: exit 3 at once.
- **AG-25** Logs rotate by `logging.*`; a line = ISO time with offset, run id, job, level, message.
  Never logged: passwords, tokens, keys, authorization headers, register rows, comment texts (counts
  and IDs only). A test logs a fake secret and asserts it never appears.
- **AG-26** Update: install the new tag beside the old; `doctor`; `run --dry-run`; point the task at
  the new folder; watch one heartbeat. Rollback: point it back. Keep the previous two versions.

## 7. AI-guided install (AG-27): the Owner clicks, the AI runs commands and explains each step

The commands run by runbook ([M-RUNBOOK](../method/01-orchestration.md#m-runbook-merges-deploys-and-guided-operations)).

1. The AI checks Windows and installs the pinned Python; the Owner approves the installer prompt.
2. The AI installs the tagged release and writes the settings file. The Owner opens each network
   folder in File Explorer; the AI turns drive letters into UNC form from the mapped-drive list.
3. Before WP-5.1 builds `SCR-admin-accounts`, the Owner runs the install script
   `create_agent_account`: hidden prompts for his `super_admin` user name and password, then
   `API-admin-create-account` with role `agent`; the temporary password goes in memory to the
   `set-credential` first-sign-in change, seen by nobody. Later: `SCR-admin-accounts`, then
   `set-credential` with the password typed at its hidden prompt, never in the chat.
4. `doctor` until every check passes; then `run --dry-run`; the AI explains the report plainly.
5. The Owner imports the task template in Task Scheduler (the AI gives each click), types his
   Windows password when asked, then right-clicks the task and chooses Run.
6. Within two minutes `SCR-admin-data-health` shows a heartbeat in `shadow` mode: record it as
   PROVEN-LIVE (M-EVID). Live mode comes only at cutover ([23](23-migration-cutover.md)).
