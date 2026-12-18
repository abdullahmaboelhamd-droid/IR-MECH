# 01 Orchestration: the main session only orchestrates

Owns: M-ORCH, M-CTX, M-JOBS, M-PAR, M-BRIEF, M-RESEARCH, M-RUNBOOK. Terms: [glossary](../spec/00-index.md).
Paths: `docs/...` as defined in [where things live](../AGENTS.md#where-things-live).

Why: a session that researches, builds and tests at once fills its memory with raw output, forgets
decisions made an hour earlier and grades its own work. Splitting the jobs keeps the main session
clear and makes every result checkable by someone who did not produce it.

## M-ORCH What the Orchestrator does

The Orchestrator is the AI's main session. It MUST do only these things:

1. Restate each work package (WP) to the Owner in plain words ([loop step 2](02-spec-driven-loop.md)).
2. Ask the Owner the decisions he owns ([M-ASK](03-owner-decisions-and-gates.md#m-ask-asking)).
3. Write briefs, start sub-agent jobs, collect their summaries.
4. Triage what comes back: accept, send back with a corrected brief, or drop with a written reason.
5. Verify evidence by opening it (a screenshot, a contact sheet, a test result), never by trusting
   a summary.
6. Present results and run gates ([03](03-owner-decisions-and-gates.md)).
7. Keep the ledger `docs/status/STATUS.md` and the decision records.

Research, building, testing, sweeping and auditing MUST run in sub-agents, one job each; merges,
deploys and guided operations run by runbook ([M-RUNBOOK](#m-runbook-merges-deploys-and-guided-operations)).
The Builder of a change is never its Auditor.

## M-CTX What the Orchestrator may touch

| It MAY create and edit | It MUST NOT create or edit |
|---|---|
| `docs/status/STATUS.md` (the ledger) | product code, tests, fixtures, migrations, CI files |
| `docs/decisions/DEC-nnn-<slug>.md` | `spec/`, `method/`, `work/*.md`, `plan.md` (a sub-agent job does it) |
| `docs/work/<WP>/`: `restated.md`, `questions-<n>.md`, `brief-*.md`, `jobs.md`, `runbook-<n>.md` | evidence files (only the job that made them) |
| `docs/work/<WP>/present.md`, `gate-report.md`, `docs/status/G<n>-report.md` | anything in a legacy folder or a company source |

Reading rules:
- It reads the summaries jobs return (at most 30 lines each) and opens specific evidence files.
- It MUST NOT read raw dumps: whole logs, full test output, whole legacy files, diffs over about
  200 lines. If it needs one fact from a big file, it briefs a Scout with one question.
- When its context is getting full, it updates `STATUS.md`, tells the Owner, and continues in a new
  session ([M-SESSION](../AGENTS.md#m-session-session-protocol)). Memory lives in files, not in chat.

## Roles (one job per sub-agent)

| Role | Job | Writes | Never |
|---|---|---|---|
| Scout | Answers one research question, or drafts one named document (`plan.md`, a spec change, a phase-0 document); read-only elsewhere | the result file or the documents its brief names, in `docs/work/<WP>/` | edits code, runs legacy programs |
| Builder | Implements one brief, or runs one runbook part ([M-RUNBOOK](#m-runbook-merges-deploys-and-guided-operations)) | only the files its brief allows | audits its own work; merges or deploys outside a runbook |
| Tester | Writes tests from the spec before the build; runs suites | tests, synthetic fixtures, test evidence | edits product code to make a test pass |
| Auditor | Fresh, read-only check of a result ([M-AUDIT](06-ui-verification.md#m-audit-fresh-audit)) | its audit report only | edits anything, reuses the Builder's server |
| Fixer | Fixes the listed findings only | files named in its fix brief | fixes unlisted things, "improves" code |

Every job stops the local servers it started before it returns, unless its brief says to keep one for
the Owner's try-out; then it reports pid and port ([M-SERVERS](08-code-and-repo-rules.md)).

## M-JOBS Workflows

1. For each loop step that needs sub-agents, the Orchestrator writes the job list in
   `docs/work/<WP>/jobs.md`: job id, role, brief file, depends on, files allowed, status.
2. It runs the list with the AI tool's sub-agent or workflow feature. Read that feature's current
   documentation first ([M-DOC](08-code-and-repo-rules.md)).
3. If the tool has no sub-agents, each job is a fresh session. The Orchestrator asks the Owner, one
   numbered step per message, to open a new session of his AI tool in the same folder and paste
   this line, with `docs/...` written as the real path: `Read docs/work/<WP>/brief-<job>.md and do
   exactly that; write the summary it asks for to docs/work/<WP>/result-<job>.md, then tell me
   "done: return to the main session".` When he says done, it reads only that result file.
4. After each job it records the outcome in `jobs.md`: accepted, returned (why), or dropped (why).

## M-PAR Parallel jobs

- Read-only jobs (Scouts, Auditors) MAY run in parallel freely.
- Builders run in parallel only when their "files allowed to change" lists are disjoint.
- A shared file has one owning job at a time; the others wait. Shared files: design tokens and
  shared styles, shared components, the route table, package manifests and lock files, migration
  numbering, CI files, `packages/domain` exports. Why: two builders on one file silently overwrite
  each other, and a shared style changed for one page breaks another.

## M-BRIEF Briefs

Sub-agents cannot ask questions. Whatever they would have to ask MUST be answered in the brief.

1. Use [WORK-BRIEF](../templates/WORK-BRIEF.md); at most 100 lines; link spec sections, do not paste.
2. It starts with the DECIDED block from the WP's `plan.md`:
   - settled look: the approved sample version (for example `samples/home-v3`);
   - views and the states each must show;
   - data contract: the fixture file and the `API-...` operations used;
   - delivery form: files allowed, branch, commit rule;
   - key wording: the exact strings for titles, buttons, empty states and errors.
3. If something is still undecided, decide it before starting the job (derive it with a decision
   record, or ask the Owner). Never leave a sub-agent to guess.
4. It ends with this exact sentence: "If you must deviate, say exactly what and why, labelled
   PROVEN-LIVE / PROVEN-BY-TEST / NOT PROVEN."
5. It asks for a summary of at most 30 lines: done; files changed; checks run with results;
   deviations with labels; open items; evidence paths; servers still running (should be none).

Triage of a returned job:
1. Read the summary. A claim without an evidence path is NOT PROVEN ([M-EVID](04-evidence.md)).
2. Open the evidence of every claim a gate will depend on.
3. A job that changed files outside its allowed list is rejected: a new Builder job reverts those
   changes and the brief is corrected. The Orchestrator does not repair code itself.

## M-RESEARCH Large research

Use this when a question has several parts or the sources are too large for one careful reader.

1. Split the question; one Scout per part, in parallel. Each returns facts (each with its source
   file and section) and assumptions, in separate lists.
2. One Decider (a Scout job with a deciding brief) reads only the Scout results and writes one
   recommendation with its options.
3. One Critic (a fresh Scout job) checks each claim of the Decider against the source files and
   marks it confirmed, wrong or unverifiable.
4. The Orchestrator uses confirmed claims; wrong ones are dropped; unverifiable ones become
   NOT PROVEN items or questions for the Owner.

Example (invented): "Which register columns do the open-work rules need?" goes to three Scouts
(register format, rule code, Daily Report reader), then one Decider, then one Critic.

## M-RUNBOOK Merges, deploys and guided operations

Covers every command that acts outside the working tree: merging a pull request, applying
migrations or deploying functions ([spec/03](../spec/03-architecture.md), SP-6), installing or
updating the PC agent ([AG-27](../spec/16-pc-agent.md)), account steps with commands
([spec/04](../spec/04-environments-accounts.md) sections 2 and 4), cutover steps. Why: these
cannot be undone by a new commit, and done ad hoc they end up typed by the main session.

1. The Orchestrator writes `docs/work/<WP>/runbook-<n>.md`: numbered steps, each a command block or
   an Owner action, each with its expected result. A merge or a production step enters a runbook
   only after the decision record of the gate that allows it exists
   ([M-GATE](03-owner-decisions-and-gates.md#m-gate-gates)).
2. A Builder job with a runbook brief runs the command blocks exactly, up to the next Owner action,
   and records commands and outputs in `docs/evidence/<WP>/runbook-<n>-result.md` (`-2`, `-3` on
   re-runs; no secret values, [M-SECRET](08-code-and-repo-rules.md)).
3. The Orchestrator relays each Owner action, one step per message
   ([M-TALK](03-owner-decisions-and-gates.md#m-talk-talking-to-the-owner)). Interactive commands (a
   sign-in, a hidden password prompt) are Owner actions: he runs them in his own terminal. It checks
   his reply against the expected result, then starts the next Builder job.
4. A result other than the expected one (a merge conflict, a failed deploy, an unknown prompt)
   stops the runbook: a Builder brief resolves it, or the Owner decides if it is his. No command is
   improvised.
5. A merge into `main` also merges `ledger` ([AGENTS.md](../AGENTS.md#where-things-live)); the
   Orchestrator records the merge commit in `STATUS.md`. Staging always comes before production
   ([M-MIGR](08-code-and-repo-rules.md)).
