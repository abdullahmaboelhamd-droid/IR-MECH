# Brief [WP-x.y]-[job id]: [one-line goal]

<!-- Written by the Orchestrator (M-BRIEF in method/01). Saved as docs/work/<WP>/brief-<job id>.md.
At most 100 lines. Sub-agents cannot ask questions: fill every field, write "none" where empty. -->

Role: [Scout | Builder | Tester | Auditor | Fixer]
Branch and commit: [wp/x.y-slug at abc1234]
Estimate: [AI minutes; measured or guess]

## DECIDED

- Settled look: [the approved sample version, e.g. samples/history-v3; or "no screens"]
- Views and states: [SCR-... : the states it must show, copied from plan.md]
- Data contract: [fixture file; API-... operations; tables and fields]
- Delivery form: [files to produce; one purpose per commit; where evidence goes]
- Key wording: [exact strings for titles, buttons, empty states, errors]

## Goal

[1-3 sentences: what must be true when the job is done, with its acceptance IDs.]

## Inputs to read

[Links to the exact spec sections, plan.md, earlier findings. The job needs nothing else.]

## Files allowed to change

[Exact paths or globs. Everything else is read-only. For read-only jobs: "none".]

## Acceptance IDs

[Each BR-, AC-, SEC- or AG- ID with its test ID. For an Auditor: the checklist of M-AUDIT.]

## Evidence to return

[Each file to write under docs/evidence/<WP>/ and what it must show (M-EVFILE in method/04).]

## Forbidden

- Everything in the NEVER list of AGENTS.md.
- Changing any file not listed above; adding a dependency unless named here (M-DEP).
- [Job-specific limits, e.g. "do not touch shared styles", "do not reuse the Builder's server".]
- Returning with a server still running, unless this brief says to keep one (report pid and port).

## Return

A summary of at most 30 lines: done; files changed; checks run with results; deviations with
labels; open items; evidence paths; servers still running (should be none).

If you must deviate, say exactly what and why, labelled PROVEN-LIVE / PROVEN-BY-TEST / NOT PROVEN.
