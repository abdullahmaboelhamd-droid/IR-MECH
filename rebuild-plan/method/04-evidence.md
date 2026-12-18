# 04 Evidence and status

Owns: M-EVID, M-EVFILE, M-REAL, M-STATUS.

Why: a note that says "it works" without saying how it was checked cannot be trusted. From now on
every claim says how it was proven, and the Owner can open the proof.

## M-EVID Evidence labels

Every claim in a job summary, report or message to the Owner carries exactly one label.

| Label | Meaning | What counts |
|---|---|---|
| PROVEN-LIVE | Seen working in the real running thing | UI: the running app in a real browser. Data, writes, server calls, commands: only a run against the real system (staging for writes until a gate allows production). |
| PROVEN-BY-TEST | Shown by tests, fakes or static checks | A test or check run on a named commit, with its result file. |
| NOT PROVEN | Not shown | Say so, and propose the proof: what to run, where, how long. |

Rules:
1. A demo run proves the UI only, never data, writes or server behaviour.
2. A job's own statement is not evidence. "Should work" and "probably" mean NOT PROVEN.
3. A claim resting on several facts takes the weakest label among them.
4. A label belongs to a commit. A later change to the same files means re-prove or downgrade.
5. Every open NOT PROVEN claim is listed in `STATUS.md` with its proposed proof and the gate that
   needs it. A gate does not pass while a claim it depends on is NOT PROVEN, unless the Owner
   accepts that claim explicitly in the gate decision.

Examples (invented):

| Claim | Label | Why |
|---|---|---|
| "History shows 30+ requests without sideways scroll" | PROVEN-LIVE | swept in a real browser on demo data |
| "A duplicate request for villa 101 is refused" | PROVEN-BY-TEST | domain test T-REQ-004 passed on commit `abc1234` |
| "The agent reads the real register" | NOT PROVEN | proof: shadow run on the office PC, 10 minutes |

## M-EVFILE Evidence files

1. Committed evidence lives in `docs/evidence/<WP>/`: Markdown result files and the contact sheets
   of the last sweep (demo data only).
2. Raw screenshots, logs and dumps live in `.local-evidence/<WP>/<run-id>/`, which is git-ignored.
3. Every evidence file starts with: the IDs it proves, date and time in UTC, commit, environment
   (`local`, `staging`, `production` read-only), the exact command or steps, the result, the job id.
4. Evidence is append-only: a re-run writes a new file (`-2`, `-3`); a result is never edited.
5. Committed evidence never contains real data on images, secrets, personal data or absolute paths
   ([M-SECRET](08-code-and-repo-rules.md)).

## M-REAL Real-data proof

Loop step 11. Runs only after the Owner approved the result on demo data.

1. Connect read-only, in the environment the WP file names, with an account or setting that cannot
   write. Use the same data contract as the demo fixture; demo mode stays available.
2. Check and write down, as text:
   - every view loads, with its load time;
   - per view, at least three shown values next to the same values read from the source (register
     import, Daily Report, database), with match or mismatch;
   - each server call used answers, with its status;
   - the browser console is clean.
3. Write the value pairs to `.local-evidence/<WP>/<run-id>/real-data-values.md` (never committed).
   In `docs/evidence/<WP>/real-data-proof.md` record per check only the record key (a villa
   number, IR base or difference id), the column name and match or mismatch, plus load times,
   statuses and counts: never amounts, names or comment text
   ([spec/22](../spec/22-test-catalogue.md) section 6). No screenshots of real data.
4. Re-sweep in demo mode ([06](06-ui-verification.md)): wiring real data can break demo states.
5. Writes are proven separately: first on staging; in production only after the gate that allows it.

Until this proof has run, every claim about real data, commands, the server or writes is NOT PROVEN.

## M-STATUS The status list

Every update to the Owner ends with ONE list of all tasks in pipeline order, one short line each,
starting with exactly one of these four marks:

| Mark | Meaning |
|---|---|
| ✅ | done |
| 🔄 | running now |
| ⏳ | starts after the named thing |
| ✋ | waiting on the Owner |

Rules:
1. Pipeline order: the steps of the current WP, then the next WPs up to the next gate.
2. Each line names the thing, not the activity: "History page: demo build", not "working on stuff".
3. A ⏳ line names what it waits for. A ✋ line says what the Owner must do, in his words.
4. The same list is kept in `STATUS.md` ([template](../templates/STATUS.md)).

Example (invented):

```
✅ WP-4.2 research and plan approved
🔄 WP-4.2 History page: build on demo data
⏳ WP-4.2 fresh audit - after the build
✋ WP-4.2 pick the empty-state wording (2 options sent)
⏳ WP-4.3 Code C page - after the WP-4.2 gate
```
