# 17. PC agent safety: modes, publishing, recovery, failures, tests, doctor

Safety rules for the agent of [16](16-pc-agent.md). The agent writes into a folder that another
department (DC) acts on, so a wrong, partial or duplicate package is a real-world error. Every rule
below exists to make that impossible or visible. IDs: AG-30..59.

## 1. Shadow and live (hard rules)

- **AG-30** Modes:

| Action | `shadow` | `live` |
|---|---|---|
| Read register, reply folders, IR form folder, drawings folder | read-only | read-only |
| Write into `paths.ir_delivery_folder` | NEVER | only through AG-36, only while AG-32 holds |
| Destination of packages | `paths.shadow_output_folder` (local) | `paths.ir_delivery_folder` |
| Write into any other company folder | NEVER | NEVER |
| Backend writes (imports, reports, uploads, heartbeat) | yes | yes |

- **AG-31** Visibility: `SCR-admin-data-health` shows mode, version, last heartbeat and each job's
  last outcome and code. A heartbeat older than `agent.stale_after_minutes` (NFR-04) is the
  **silence alarm**: red on the page and a notification to `super_admin`
  ([12](12-rules-notifications.md)).
- **AG-32** Live needs three keys, each checked at the start of every cycle and again just before
  every publish: (1) `mode = "live"` in the settings file; (2) `agent.live_enabled` on, set only by
  `super_admin` at cutover and audited; (3) the coexistence guard AG-33 passes. If (1) and (2)
  disagree in either direction, make-irs ends `safety_stop` and claims nothing (requests wait, red
  "Mode mismatch"); other jobs run. Why: one edited file or one click must never start, or silently
  divert, deliveries into DC's folder.

## 2. Coexistence with the legacy office job

- **AG-33** Exactly one writer to the delivery folder at any time: the legacy office job until
  cutover, the agent after it. The guard passes only if Task Scheduler on this PC reports the task
  named in `live.legacy_task_name` as absent or disabled. An empty name, a query error or "enabled"
  fails it (unknown is not safe): make-irs `safety_stop`, exit 4, red "Two writers possible". If the
  legacy job runs on another PC, the guard cannot see it and the cutover checklist must prove it
  disabled there ([23](23-migration-cutover.md)).
- **AG-34** Order of switching. Cutover: disable the legacy job, then `agent.live_enabled` on, then
  `mode = "live"`. Rollback: `agent.live_enabled` off, then `mode = "shadow"`, then re-enable the
  legacy job. At worst there are zero writers for a few minutes, never two. Even so, AG-36 never
  overwrites, so a slip produces a visible collision, not a corrupted package.

## 3. Verification and publish

- **AG-35** Before publishing, in every mode, each built part MUST pass BR-MAKE-07 (document,
  placeholders, PDFs, no other file; else `package_check`) and these agent checks:

| # | Check | Failure reason |
|---|---|---|
| 1 | Folder and document names equal the order's folder name (BR-MAKE-08) | `order_mismatch` |
| 2 | The document's text (all text runs joined) holds the order's IR number, revision and inspection date as printed | `order_mismatch` |
| 3 | No empty file; file names unique ignoring case | `package_check` |
| 4 | Every destination path at most 240 characters (Windows tools fail on long paths; M-DOC) | `path_too_long` |

  Why 1 and 2: the order is authoritative (BR-MAKE-01); a generator that rendered something else
  must be caught here, not by DC.
- **AG-36** Publish. D = the mode's destination; F = `D\<name>`; T = a temporary folder in D named
  `~southmech-tmp-<run id>-<name>`:
1. F exists: apply AG-38 and stop.
2. Delete leftover folders in D named `~southmech-tmp-` plus another run id (left by a crash). Only
   that prefix is ever deleted: the agent never deletes anything it did not create.
3. Copy the build into T. List T: sorted (relative path, size) MUST equal the build's; SHA-256 of
   each file read back SHOULD match too. Mismatch: delete T, outcome `publish_retry`.
4. Rename T to F with an operation that fails if F exists (never replace). Access denied (someone
   has it open): retry per `timings.rename_*`, then delete T, `publish_retry`. F appeared meanwhile:
   delete T, apply AG-38.
5. List F again; report `delivered` with the manifest. Why temp-then-rename: DC must never see a
   half-copied package. SP-5 proves the rename behaviour on the real share.
- **AG-37** `publish_retry` returns the request to `queued` and counts one attempt; at
  `requests.max_attempts` ([06](06-data-model-config.md)) it becomes `failed` (`publish_failed`).
- **AG-38** Already present: compare F's sorted (relative path, size) with the local build. Equal:
  outcome `already_present`, which the server treats as delivered (this heals a crash between
  publish and report). Different: "name taken" (BR-MAKE-08), code `name_taken`, F untouched, red on
  data-health with the folder name; a person resolves it, then `super_admin` re-queues.

## 4. Read-only guarantees

- **AG-40** In every mode, dry-run and doctor included, the register, reply folders, IR form folder
  and drawings folder are opened for reading only: never written, renamed, locked for writing or
  given a new file. The register is parsed only from a local copy, so the agent never holds it open
  while DC saves.
- **AG-41** Every file-system call goes through `fsguard`, which refuses create, write, rename and
  delete outside the write roots: `paths.work_folder`, `paths.shadow_output_folder`,
  `paths.log_folder`, the agent root's `state\` and `agent.lock`, and `paths.ir_delivery_folder`
  only while AG-32 holds. Paths are resolved to full form and compared ignoring case first, so `..`
  or a second spelling cannot escape. A test fails if any other module calls a file-writing
  function.
- **AG-42** Tripwire test: point every read-only key and the delivery folder at temporary folders of
  sample files; run every job and command in shadow mode; assert every file's bytes, size and
  modified time and every folder listing are unchanged. Repeat in live mode for the read-only keys.

## 5. Crash recovery and idempotency

- **AG-44** The server holds the truth: request states, claims, leases, accepted fingerprints,
  stored hashes, catalogue version, reply results. Deleting the agent's `state\` and `work\` is
  always safe; it costs only re-hashing.
- **AG-45** Local state is one file, `state\state.json`: last accepted register fingerprint,
  drawings hash cache, last run id. Written atomically: write `state.json.tmp` in the same folder,
  flush, sync to disk, replace in one operation. Unreadable: rename it `state.json.bad-<time>`,
  start empty, warn. Observed (legacy): non-atomic state files whose write errors were swallowed.
- **AG-46** A claim carries a token and a lease end (the claim lease of
  [10](10-rules-ir-requests.md), 30 minutes, longer than the cycle budget). An expired lease returns
  the request to `queued`; the next claim gets a new token; a report with an old token is refused
  and logged, not retried. A reclaim returns the package orders stored at the first claim, so a
  rebuild after a crash matches the package already published (AG-38).
- **AG-47** Idempotency keys:

| Operation | Key | A repeat gives |
|---|---|---|
| Register import | `begin`: file SHA-256; `batch`: `import_id` + `batch_no` ([08](08-server-api.md)) | `begin`: `resume` or `duplicate`; `batch`: `duplicate` |
| Request report | request id + claim token | the same answer |
| File upload | SHA-256 | no change |
| Catalogue publish | catalogue version | `unchanged` |
| Package publish | folder name | `already_present` (AG-38) |
| Reply report | item + file hash + settings version | no change |
| Heartbeat | run id | no change |

## 6. Failures (AG-48)

Retries happen inside one run only where shown; otherwise the next cycle, 15 minutes later, is the
retry. Thresholds are server settings; page wording is in [20](20-admin-console.md).

| Condition | Behaviour | Retry | `SCR-admin-data-health` shows |
|---|---|---|---|
| Network drive unreachable | jobs needing it: `source_unreachable`; others run | next cycle | amber "not reachable since"; red after 2 hours |
| Register locked or changing | `register_busy` (BR-REG-02) | 3 tries 20 s apart | amber after 1 hour |
| Register header missing | `parse_failed` | next cycle | red, naming the header |
| Import held by the guard | `held` | none | red until `super_admin` decides |
| Any of the three above for long | claims stop once the last applied import is too old (BR-REQ-06) | automatic | requests show "Waiting for the office PC" |
| Backend unreachable or 5xx | `backend_unreachable`; nothing queued locally | 5, 15, 45 s per call | silence alarm (AG-31) |
| Sign-in refused | every job stops; exit 2 | none until doctor passes | silence alarm |
| Generator error or AG-35 failure | that request `failed` with its reason; others go on | none (deterministic); re-queue after the fix | red list of failed requests |
| Partial copy or blocked rename | `publish_retry` (AG-37) | next cycle, at most 3 | amber, then red |
| Name taken (AG-38) | part `failed` (`name_taken`) | none | red with folder name |
| PC clock wrong | IR dates come from the order; leases use server time | none | amber when offset is over 5 minutes |
| Disk below `limits.min_free_disk_mb` | make-irs and drawings-sync skipped | next cycle | amber with free space |
| Mode mismatch or guard fails | make-irs `safety_stop`; exit 4 | each cycle | red "Delivery stopped" with the reason |
| Unexpected crash | exit 5; health still reports | next cycle | red after two in a row |

## 7. Characterization tests of the wrapped generator (AD-08)

- **AG-50** They pin what the legacy generator does today, right or wrong, so any change is seen.
  Whether it is right is judged by the parallel run ([23](23-migration-cutover.md)).
- **AG-51** Samples, invented data only: one per IR type in the migrated list (villa 101); every
  floor rule and fixed level; a split type (one riser request, two packages); twins 101 and 102;
  mirrored villa 103 (base type's drawings); lettered villa 104A; resubmit of IR base 00001 Rev00 to
  Rev01; a type with no attachment steps and one with a missing drawings folder; a description long
  enough to shrink its font; characters illegal in Windows names; clock Thursday 2026-01-01 and
  Monday 2026-01-05 (pins whatever inspection date it prints today).
- **AG-52** Inputs: a synthetic template in `fixtures/` with every placeholder, tiny valid PDFs as a
  drawings tree, invented constants. Goldens are recorded once at wrap time. Compared exactly:
  folder name, sorted file list, the text of each `word/*.xml` part (zip timestamps ignored), each
  PDF's SHA-256, outcome class. A difference fails CI; new goldens need a decision record and Owner
  approval at a gate. A private test, skipped when `fixtures-private/` is absent, runs the samples
  on a copy of the real template and checks AG-35; it runs before every agent release.
- **AG-53** Isolation without editing its logic: (1) copied unchanged after a secrets scan; a test
  asserts its SHA-256 equals the value recorded at copy time; (2) before import, the adapter puts
  stand-in modules for the GUI toolkit in Python's module table, so no display is needed; (3) for
  each call the module's date source is swapped for a fixed-date stand-in set to the order's make
  date, then restored; (4) it never reads its own settings file, register or villa table: the
  adapter passes an in-memory configuration built only from the order (AD-15). If it cannot be
  driven so, stop and ask.

## 8. Doctor (AG-55)

`southmech-agent doctor` prints one line per check, PASS, WARN or FAIL, each FAIL with what to do;
exit 0 when nothing fails, else 2. In shadow mode it writes nothing anywhere except its log.
1. Python version and installed packages match the lock.
2. Settings parse; no unknown keys; required keys set; network keys in UNC form; write roots are
   local and not inside a read-only root.
3. Credential present; sign-in as `agent` works; the role is `agent`.
4. Backend reachable; version at or above the minimum; clock offset at most 5 minutes (else WARN).
5. Register reachable; a stable copy parses; header found; row count shown.
6. Reply folders, attachments folder and drawings folder listable; `paths.ir_template_file` present.
7. Write roots writable; free disk at or above the minimum.
8. Lock free (held by a run younger than 15 minutes: WARN).
9. Scheduled task present, enabled and configured as AG-22 (difference: WARN).
10. Log redaction self-test passes (AG-25).
11. Live only: `agent.live_enabled` on, AG-33 passes, and the delivery folder is writable, proven by
    creating and removing an empty `~southmech-tmp-doctor-<run id>` folder, the only write doctor
    ever makes. In shadow mode the same facts are shown as INFO.
