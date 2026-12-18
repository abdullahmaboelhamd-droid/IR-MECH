# STATUS: the ledger

<!-- Copy to docs/status/STATUS.md on the `ledger` branch (before the private repository exists:
status/STATUS.md in the private workspace; AGENTS.md "Where things live"). Only the Orchestrator
edits it (M-CTX in method/01). Replace every [bracket] with the value it describes. Keep it under
200 lines: move old "Last session" entries to docs/status/history-<n>.md. -->

Updated: [date and time in UTC]
Owner's language: [Arabic | English]
Private workspace: [its full path]
Private repository: [its local folder, or "not created yet"]; ledger folder: [its path, or "none yet"]

## Phase and work package

- Phase: [0-6 and its name]. Last approved gate: [G<n>, date, DEC-nnn | none yet]
- Current WP: [WP-x.y title] - loop step [1-12 and its name] - branch [wp/x.y-slug | none]
- Builder passes used: [n]/2; fix rounds used: [n]/2; last job id: [id, see jobs.md]
- Next WP: [WP-x.y], waiting for [the named thing]

Paused WPs (work/00 section 2):

| WP | Loop step | Waiting for | Branch |
|---|---|---|---|
| [WP-x.y] | [1-12] | [paused: <what>] | [wp/x.y-slug] |

## Status list

[The M-STATUS list (method/04): every task in pipeline order, one short line each, starting with
✅ done, 🔄 running now, ⏳ starts after the named thing, or ✋ waiting on the Owner.]

## Open decisions

| ID | Question, short | Waiting on | Needed by |
|---|---|---|---|
| [OD-nn, or "new"] | [one line] | [Owner, or the job researching it] | [loop step or gate] |

## Open NOT PROVEN claims

| Claim | Proposed proof | Needed by |
|---|---|---|
| [one line] | [what to run, where, how long] | [gate] |

## Estimates and real times (M-EST)

| WP / step | AI estimate | Owner estimate | Measured or guess | Real AI | Real Owner |
|---|---|---|---|---|---|
| [WP-x.y step 6] | [h] | [h] | [measured, guess] | [h, or blank until done] | [h] |

## Running servers (M-SERVERS)

| pid | port | command | started by | why kept |
|---|---|---|---|---|
| [number] | [number] | [one line] | [job id] | [e.g. Owner's demo try-out] |

[Must be empty at the end of every session.]

## Last session

[At most 10 lines: what was done; what was decided (DEC ids); what failed and why.]

## Next step

[One line: the exact next action and who does it, e.g. "awaiting answers to questions-2.md".]
