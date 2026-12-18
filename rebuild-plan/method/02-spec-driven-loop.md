# 02 The spec-driven loop

Owns: M-LOOP, M-PLAN, M-DONE, M-SHORT.

Why: the legacy was built by editing the live app until it looked right. Nothing recorded what it
had to do, so nothing can prove it still does. This loop makes every change start from a written
requirement and end with evidence a stranger can check.

## M-LOOP The 12 steps

Every work package (WP) runs these steps in order. Skips are a closed list: the variants of
[work/00](../work/00-index.md) section 3 and [M-SHORT](#m-short-short-path-for-text-only-changes),
each written "n/a: <reason>" in `jobs.md`. Steps 5, 8, 11 and 12 are skipped only that way. Any
other skip needs a decision record, listed in `present.md` and in the gate report under "What is
still open". Files are in `docs/work/<WP>/` unless a path is given
([where things live](../AGENTS.md#where-things-live)).

**1 Research** (Scouts, read-only, [M-RESEARCH](01-orchestration.md#m-research-large-research))
- In: the WP file, the spec files it links, legacy evidence.
- Do: find what exists, what the spec requires, what is unclear.
- Out: `research.md`: facts (each with its source), assumptions (each marked as such), every state
  the thing must show, open questions with who owns each (Owner or AI).
- Exit: every acceptance ID of the WP maps to facts or to an open question.

**2 Restate** (Orchestrator)
- In: `research.md`.
- Do: tell the Owner, in his language and plain words, what will be built and how it will be used.
  Mark every derived value (paths, names, ports, routes, branch) "derived - say if you want otherwise".
- Out: `restated.md`, the restatement exactly as sent; the step-4 job copies it into `plan.md`
  section "Restated".
- Exit: sent together with the step-3 questions; every override he gives is a decision record.

**3 Decisions first** (Orchestrator; Scouts for samples)
- In: the open questions.
- Do: derive what can be derived; ask the Owner the rest by [M-ASK](03-owner-decisions-and-gates.md#m-ask-asking);
  look questions use samples ([M-LOOK](03-owner-decisions-and-gates.md#m-look-look-decisions)).
- Out: `questions-<n>.md` per round, every question exactly as sent with its options (until he
  answers, `STATUS.md` says "awaiting answers to questions-<n>.md"); `docs/decisions/DEC-nnn-*.md`;
  the DECIDED items, handed to the step-4 job.
- Exit: no open question blocks the plan.

**4 Plan and Owner approval** (a Scout job drafts it; the Orchestrator checks and presents it)
- In: research, decisions.
- Do: write `plan.md` with every part of [M-PLAN](#m-plan-what-planmd-contains); summarise it for the Owner.
- Out: `plan.md`; a decision record "plan approved".
- Exit: the Owner approved the plan. Plan approval is not merge approval
  ([M-GATE](03-owner-decisions-and-gates.md#m-gate-gates)).

**5 Tests first** (Tester, [05](05-testing.md))
- In: `plan.md`, the spec, the acceptance IDs.
- Do: write tests from the requirements, not from code, on the WP branch.
- Out: tests; `docs/evidence/<WP>/tests-first.md` mapping each acceptance ID to test IDs and their
  first result.
- Exit: every acceptance ID has a test, and each new test fails for the expected reason
  (characterization tests pass by design).

**6 Build** (Builders, one brief each, [M-PAR](01-orchestration.md#m-par-parallel-jobs))
- In: the brief with the DECIDED block.
- Do: anything that shows data is built first in demo mode ([M-DEMO](06-ui-verification.md#m-demo-demo-mode));
  continue the existing design system; run lint, type, format and CSS checks after every edit;
  one purpose per commit ([M-COMMIT](08-code-and-repo-rules.md)).
- Out: commits on the branch; `build-notes.md` listing every deviation from the plan with its label.
- Exit: the step-5 tests pass and every check is clean.

**7 Builder self-check** (the Builder, at most 2 passes,
[M-SELFCHECK](06-ui-verification.md#m-selfcheck-builder-self-check))
- Out: `self-check.md`: majors fixed, minors listed with a one-line reason each.
- Exit: no known major, or 2 passes used.

**8 Fresh audit** (a new Auditor, [M-AUDIT](06-ui-verification.md#m-audit-fresh-audit))
- Out: `audit-1.md` with findings and a verdict.
- Exit: the report exists and every finding has evidence.

**9 Fix** (Fixer and a fresh Auditor, at most 2 rounds,
[M-FIX2](06-ui-verification.md#m-fix2-fix-rounds))
- Out: `brief-fix-1.md` (findings to fix; refuted ones dropped with reasons), the re-sweep,
  `audit-2.md`; for round 2 `brief-fix-2.md` and `audit-3.md`.
- Exit: no open major, or 2 rounds done and the remainder goes to the Owner.

**10 Present** (Orchestrator, [M-PRESENT](03-owner-decisions-and-gates.md#m-present-presenting))
- Out: `present.md` (what was sent) and the message to the Owner.
- Exit: the Owner approved the result on demo data, or named changes. A named change is a new
  decision record and goes back to step 6 with a new brief; it is not a fix round.

**11 Real data, read-only** (Tester, [M-REAL](04-evidence.md#m-real-real-data-proof))
- Out: `docs/evidence/<WP>/real-data-proof.md`.
- Exit: every check recorded with its result. Until then, every claim about real data, commands,
  the server or writes is NOT PROVEN.

**12 Gate** (Orchestrator, [M-GATE](03-owner-decisions-and-gates.md#m-gate-gates))
- Out: `gate-report.md` from [GATE-REPORT](../templates/GATE-REPORT.md); for the last WP of a phase
  also `docs/status/G<n>-report.md`.
- Exit: the Owner's explicit approval recorded as a decision record; then the branch and `ledger`
  are merged by runbook ([M-RUNBOOK](01-orchestration.md#m-runbook-merges-deploys-and-guided-operations)).

## M-PLAN What plan.md contains

1. **Restated**: the step-2 text.
2. **Views and states**: every route (`SCR-...`) and, per view, every state it must show. This list
   IS the verification matrix of [06](06-ui-verification.md#m-ui-the-verification-matrix).
3. **Components**: reused from the design system ([spec/21](../spec/21-design-system.md)); new ones
   with a reason.
4. **Data contracts**: tables, `API-...` operations, the shape of each payload.
5. **Demo fixture**: file path under `fixtures/demo/` and which record serves which state.
6. **Files and owners**: every file to change and the job that owns it (disjoint for parallel jobs).
7. **Acceptance checks**: the BR, AC, SEC and AG IDs of the WP, each with its test ID.
8. **Risks**: each with how it is reduced or detected.
9. **Estimate**: AI time and Owner time, each marked measured or guess
   ([M-EST](03-owner-decisions-and-gates.md#m-est-estimates)).
10. **DECIDED block**: copied unchanged into every brief ([M-BRIEF](01-orchestration.md#m-brief-briefs)).
11. **Jobs**: the workflow, as in [M-JOBS](01-orchestration.md#m-jobs-workflows).

If the plan does not fit in 200 lines, move parts 2 and 7 to `plan-matrix.md`. If that still does
not fit, the WP is too big: propose a split to the Owner before building.

## M-DONE Definition of done for a work package

A WP is done only when all of these hold:

1. Every acceptance ID has a passing test (PROVEN-BY-TEST), and every claim about real data, the
   server or writes has a PROVEN-LIVE record.
2. The last sweep has no open major; every minor is listed with a reason.
3. The last audit has no open major, or the Owner accepted the listed remainder.
4. CI is green and the secrets scan is clean ([M-SECRET](08-code-and-repo-rules.md)).
5. Docs and spec changes are in the same branch ([M-DOCSYNC](08-code-and-repo-rules.md)).
6. `STATUS.md` is updated and every server the AI started is stopped.
7. The Owner's gate approval is recorded and the branch is merged.
8. Every Markdown file the WP created or changed has at most 200 lines
   ([M-200](08-code-and-repo-rules.md)).

Variants. **Before the private repository exists** (phase 0): items 4, 5 and 7 become: the WP's
files are in the private workspace, a secrets scan of them is clean, and the gate decision record
exists; WP-1.2 commits them later. **Spikes**: item 7 applies to the result file only; the spike
code is never merged ([work/phase-1](../work/phase-1-foundations.md)).

## M-SHORT Short path for text-only changes

A change that touches only Markdown wording (no code, tests, configuration or data) runs steps 4,
6, 8 and 12 in short form: a one-paragraph plan, the edit, a fresh read-only review, and approval.
Anything else runs the full loop.
