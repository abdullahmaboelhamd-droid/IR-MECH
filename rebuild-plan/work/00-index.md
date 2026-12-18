# Work plan: phases, gates and the order of work packages

Owns: the gates G0..G6, their exit criteria, and the order of the work packages (WPs). Each phase
file lists its WPs; every WP runs the 12-step loop ([M-LOOP](../method/02-spec-driven-loop.md)).
How a session picks the next WP: [AGENTS.md](../AGENTS.md#choosing-the-next-work-package); this
file supplies the order it uses. Paths `docs/...`: [where things live](../AGENTS.md#where-things-live).
Test evidence per gate: [spec/22](../spec/22-test-catalogue.md) section 8.

Why: built in the wrong order, screens rest on rules nobody confirmed; approved without evidence,
a step is never checked again. The order and the gates prevent both.

## 1. Phases and gates

| Phase | File | WPs | Gate |
|---|---|---|---|
| 0 Safety, instruction cleanup, legacy inventory, decisions | [phase-0](phase-0-safety-setup.md) | WP-0.1..0.5 | G0 |
| 1 Accounts, private repository, environments, CI, spikes | [phase-1](phase-1-foundations.md) | WP-1.1..1.9 | G1 |
| 2 Schema, sign-in, access rules, domain rules | [phase-2](phase-2-data-rules.md) | WP-2.1..2.11 | G2 |
| 3 PC agent in shadow mode, imports, parity | [phase-3](phase-3-pc-agent.md) | WP-3.1..3.9 | G3 |
| 4 App screens: demo data, real data read-only, writes | [phase-4](phase-4-app.md) | WP-4.1..4.9 | G4 |
| 5 Admin console and earned-value rework | [phase-5](phase-5-admin-ev.md) | WP-5.1..5.10 | G5 |
| 6 Parallel run, cutover, retirement | [phase-6](phase-6-cutover.md) | WP-6.1..6.8 | G6 |

**Every phase gate needs all of these:**
1. Every WP of the phase is done
   ([M-DONE](../method/02-spec-driven-loop.md#m-done-definition-of-done-for-a-work-package),
   with its phase-0 variant), each with its WP gate approval. For G6: WP-6.1..6.5. For G0:
   WP-0.1, 0.3, 0.4, 0.5, and WP-0.2 through method/09 step 4; WP-0.2 steps 5-7 run after G0 and
   close with their own WP gate before WP-1.1 starts.
2. The test evidence that [spec/22](../spec/22-test-catalogue.md) section 8 names for this gate,
   each file opened by the Orchestrator.
3. A gate audit: a fresh Auditor ([M-AUDIT](../method/06-ui-verification.md#m-audit-fresh-audit))
   checks items 1-2 and the gate's own criteria below, and writes
   `docs/work/<last WP before the gate>/gate-audit.md` with the verdict `pass` or `fail`.
4. No open NOT PROVEN claim the gate depends on, unless the Owner accepts it by name in the gate
   decision ([M-EVID](../method/04-evidence.md#m-evid-evidence-labels) rule 5).
5. The legacy-untouched check of [phase-0](phase-0-safety-setup.md) repeated, with its results
   (until cutover).
6. The gate report `docs/status/G<n>-report.md` from [GATE-REPORT](../templates/GATE-REPORT.md),
   with the real times of the phase and the estimate of the next one
   ([M-EST](../method/03-owner-decisions-and-gates.md#m-est-estimates)).
7. The Owner's explicit approval, recorded as a decision record
   ([M-GATE](../method/03-owner-decisions-and-gates.md#m-gate-gates)).

**Gate criteria and what each gate unlocks:**

| Gate | Its own exit criteria | Unlocks |
|---|---|---|
| G0 | Public repository scan clean, or every finding decided by the Owner; legacy baseline recorded; cleanup decisions ready; every OD that blocks phases 0-2 answered or defaulted by him; every CONFIRM rule answered | Applying the cleanup (WP-0.2); phase 1 |
| G1 | Accounts A1-A4 pass their checks; private repository holds `docs/` with green CI; staging configured, production empty; six spike results, each `pass` or with its fallback decided | Phase 2; migrations and functions to staging |
| G2 | Every rule area built and tested on staging with synthetic data; recompute within limits or its AD-14 fallback decided; SEC-29 checklist for G2 all "yes"; SC-08 audit | Phase 3; the agent on the office PC in shadow mode against staging |
| G3 | Agent installed, every job in shadow, doctor PASS, heartbeat seen; OD-02 answered yes; parity set 1 with zero unexplained differences except earned value and ranking, which are logged for G5 | Real data read-only on staging for screens |
| G4 | Every field and insight screen through real-data proof and staging writes; real-phone checks; SEC-29 for G4; SC-08 audit | Phase 5 |
| G5 | Every admin page done; BR-EV-12 parity with no unexplained difference; the Owner's hand-checked examples; SC-05 session passed; first restore drill | Phase 6; WP-6.4's production deploy still waits for that WP's deploy gate (end of loop step 10) |
| G6 | Held before the switch: AG-68 exit rule met; acceptance script passed; rollback rehearsed; production warm-up green; SEC-29 for G6; SC-08 audit; the Owner approves the cutover date | WP-6.6 cutover, then WP-6.7 and WP-6.8, each closed by its WP gate |

## 2. Order and dependencies

```
Phase 0  WP-0.1 > 0.2 (steps 1-4) > 0.3 > 0.4 > 0.5 > G0 > WP-0.2 apply (method/09 steps 5-7)
Phase 1  WP-1.1 > 1.2 > 1.3 > 1.4 SP-6 > 1.5 SP-1 > 1.6 SP-2 > 1.7 SP-3 > 1.8 SP-4 > 1.9 SP-5 > G1
Phase 2  WP-2.1 > 2.2 > 2.3 > 2.4 > 2.5 > 2.6 > 2.7 > 2.8 > 2.9 > 2.10 > 2.11 > G2
Phase 3  WP-3.1 > 3.2 > 3.3 > 3.4 > 3.5 > 3.6 > 3.7 > 3.8 > 3.9 > G3
Phase 4  WP-4.1 > 4.2 > 4.3 .. 4.7 (any order) > 4.8 > 4.9 > G4
Phase 5  WP-5.1 > 5.2 > 5.3 .. 5.6 (any order) > 5.7 > 5.8 > 5.9 > 5.10 > G5
Phase 6  WP-6.1 > 6.2 (14 days or more; 6.3, 6.4, 6.5 run meanwhile) > G6 > 6.6 > 30 days > 6.7 > 6.8
```

1. Take WPs in this order. Each WP's "Depends on" field is the hard rule; the order is the default.
2. **Paused WP.** A WP waiting on the Owner or on elapsed time (a shadow run, the parallel run, a
   phone, an answer) is marked `paused: <what>` in `STATUS.md` with its loop step. Meanwhile the
   Orchestrator MAY start the next WP whose dependencies are met, and returns to the paused one as
   soon as it can continue. Only one WP is active at a time.
3. **Early starts across a gate (the only ones).** After G2, loop steps 1-10 of WP-4.1..4.9 on
   demo data, while phase 3 is paused. After G3, steps 1-10 of the phase 5 screen WPs on demo
   data, while phase 4 is paused. Round-4 and round-5 questions of [spec/25](../spec/25-owner-decisions.md)
   MAY be asked any time after G2.
4. **Never early:** a production deploy, live mode, real company data before OD-02, any write to
   a company source.

## 3. A WP entry and the loop

Every WP entry has exactly: Goal, Depends on, Read first, Deliverables, Acceptance, Evidence,
Owner, Stop if. A range such as "BR-REG-01..09" means every ID in it. The Acceptance list is the
minimum: research (step 1) adds every requirement the deliverables touch.

| Field | Used at loop step |
|---|---|
| Depends on | choosing the WP (section 2) |
| Goal, Read first | 1 Research: Scouts start from these links; 2 Restate |
| Owner | 2-4 (restate, decisions, plan approval), 10 Present, 12 Gate, and any guided task named |
| Deliverables | 4 Plan (files and owners), 6 Build |
| Acceptance | 5 Tests first (every ID gets a test), 7-9 checks, M-DONE |
| Evidence | 10 Present, 11 Real data, 12 Gate; the label named is the minimum required |
| Stop if | any step: stop the job, write why in `STATUS.md`, ask the Owner (M-ASK) |

Variants (skipped steps are written "n/a: <reason>" in `jobs.md`):
- **Document WP** (phase 0, WP-6.8): steps 5 and 11 n/a. In step 6 a Scout drafts each document;
  work beyond reading (a read-only tool chosen by decision record under M-DEP, copies, captures) is
  a Builder job whose brief says "no product code": it copies files only into `fixtures-private/`
  and `.local-evidence/` and writes only the files the WP lists. In step 8 a fresh Auditor checks
  them against the Acceptance.
- **Spike** (WP-1.4..1.9): throwaway code; the spike run against the real service is part of step
  6; step 8 audits the result file and its evidence; steps 7, 9 and 11 n/a. Rules:
  [phase-1](phase-1-foundations.md).
- **Screen WP** (phases 4 and 5): the screen-group pattern in [phase-4](phase-4-app.md).
- **Office-PC WP** (phases 3 and 6): step 11 runs on the PC named by OD-01, the Owner present for
  prompts and passwords.

## 4. When a WP turns out wrong (spec change procedure)

Triggers: a requirement cannot be built as written; two files contradict; an Examples row is
wrong; legacy evidence shows a rule was misread; a WP is too big for one plan (M-PLAN).

1. Stop the job that found it. Mark the WP `paused: spec change` in `STATUS.md`.
2. A Scout writes `docs/work/<WP>/spec-change-<n>.md`: what is wrong, the evidence, the proposed
   text, and every place citing the affected IDs (spec, work files, tests, fixtures, decision
   records), found by searching for each ID.
3. Classify. Technical: a decision record (`derived`). Business rule, scope, look or permission:
   an Owner question (M-ASK). A change to an AD: the Owner's approval in the next gate report,
   quoting the AD's reason.
4. After the decision, one Builder job edits spec, work files, tests and fixtures in the same
   branch (M-DOCSYNC). IDs are never renumbered: a dropped requirement keeps its ID with WITHDRAWN
   and a reason ([spec/00](../spec/00-index.md) section 3); a new WP takes the next free number of
   its phase and is added to section 2.
5. A fresh Auditor checks that every citation from step 2 is updated and nothing contradicts.
6. Resume at step 1 if the WP's scope changed, else where it stopped. Evidence on changed files is
   re-proven or downgraded (M-EVID rule 4).

Before the private repository exists, the plan is not edited (AGENTS.md): a change waits as a
decision record, and WP-1.2 applies each one in its own commit.
