# 09 Instruction cleanup

Owns: M-CLEAN. Runs in Phase 0 ([work/phase-0](../work/phase-0-safety-setup.md)); approved at gate G0.

Why: the AI and the legacy package carry instructions written without engineering discipline.
Some are wrong and some contradict this plan. Left in place, they keep steering the AI by habit.
This procedure finds every one, decides each, and records why.

## Outputs

All in `docs/work/<WP>/` ([where things live](../AGENTS.md#where-things-live)):
- `instructions-inventory.md` (continue in `-2.md` past 200 lines);
- `conflict-log.md`: every case where an old instruction lost;
- `cleanup-report.md`: the plain-language summary for the Owner, attached to the G0 report;
- `superseded-list.md`: one row per retired item: `IN-nn`, role and path, replacing rule ID, and
  "header applied" or "retired in place" with the reason and the WP that will apply it later.

## M-CLEAN Procedure

**1. Inventory** (Scouts, read-only, one per source group)

| Group | What to look for |
|---|---|
| a. The AI tool's own instructions | user-, project- and folder-level rule files, memory files, saved prompts, settings the tool loads by itself. Find where the tool keeps them in its current documentation ([M-DOC](08-code-and-repo-rules.md)); list every one present on this computer. |
| b. Legacy notes | READMEs, "start here" notes, "do not delete" notes, release notes, QA and audit notes in the legacy package |
| c. Rule-like comments | comments in legacy code saying "always", "never", "must", "do not", "only on this computer" |
| d. The scheduled task | schedule, Windows user, working folder, arguments, run conditions it assumes |
| e. The public repository | README, comments in the app page, automation files |
| f. The Owner's habits | prompts or notes he pastes to the AI. Ask once: "A. Yes, I will show you where (Recommended: 2 minutes, and no old prompt can override the plan) B. No, I keep none" |

Each row of the inventory:
- `IN-nn`;
- source: its role and its path inside its folder; never a secret value (write "contains a secret: yes");
- read by: AI, human, or a program (name the program);
- instructs: one paraphrased line;
- conflicts with: the M-, AD-, SEC- or BR- IDs it contradicts, or "none".

**2. Decide** each row: keep, rewrite or retire, with a one-line reason and the replacing rule ID.
- keep: consistent with the plan and still useful (example: a note listing the company folders,
  which becomes evidence for [spec/16](../spec/16-pc-agent.md));
- rewrite: right intent, wrong form (example: an AI rule file that should point to `AGENTS.md`);
- retire: wrong, obsolete, or replaced by a plan rule.

**3. Log conflicts.** Every row where the old instruction loses goes to `conflict-log.md`: `IN-nn`,
the old instruction (paraphrased), the rule that wins, what changes in practice, date
([M-PREC](../AGENTS.md#m-prec-precedence)).

**4. Present** (G0). `cleanup-report.md` in plain words: counts found, kept, rewritten, retired; the
five changes that matter most, in the Owner's terms; which files will be edited and how; that
nothing is deleted. Approval is a multiple-choice gate question ([M-GATE](03-owner-decisions-and-gates.md#m-gate-gates)).

**5. Apply** (a Builder job, only after G0 approval)
1. Before editing any file, copy it to `.local-evidence/<WP>/backup/` (git-ignored: a copy may hold
   a secret).
2. A retired note gets the SUPERSEDED header below as its first lines (the only legacy edit
   allowed, [M-NEVER](../AGENTS.md#m-never-the-never-list) item 1), but only if no program reads
   that file: search the legacy code for its name first. If a program reads it, do not edit it;
   record "retired in place, not edited". Either way, add its row to `superseded-list.md`.
3. A rewritten project- or folder-level AI instruction file of the SouthMech folders becomes a
   short pointer: "Follow `AGENTS.md` of the SouthMech rebuild plan (<plan path>). Older
   instructions in this file were retired on <date>; see the conflict log." Kept items stay below
   the pointer. If the file sits inside the public repository, do not edit it there
   ([M-PUBLIC](08-code-and-repo-rules.md)): record it; M-PREC applies. User-level (global) AI rule
   and memory files serve all his projects: never turn them into a pointer. A conflicting
   user-level item is logged and put to the Owner: "A. Remove that line (Recommended) B. Keep it;
   the plan wins anyway (M-PREC)".
4. Legacy code, including its comments, is never edited: those rows are retired in the inventory only.
5. The scheduled task is not changed here; its retirement belongs to cutover
   ([spec/23](../spec/23-migration-cutover.md)).
6. Nothing is deleted without the Owner's explicit approval of that specific file.

**6. Verify** (a fresh Auditor): every row has a decision and a reason; every retired row is in
`superseded-list.md`; every edited file shows the header or pointer; no cleanup file contains a
secret value; a repeat of the step-1 search finds nothing new.

**7. Later finds.** An old instruction found after G0 goes through steps 1-6 alone and is appended
to the inventory and the conflict log.

## The SUPERSEDED header (exact text)

```
SUPERSEDED - do not follow this file.
Replaced by the SouthMech rebuild plan, rule <rule ID> in <plan file path>.
Kept for history only. Retired on <YYYY-MM-DD> with the Owner's approval at <gate or WP>.
```

## Old habits and their replacements

Name these habits when you meet them, and apply the replacement instead.

| Old habit | Replacement | Rule |
|---|---|---|
| Editing the live single-file app directly | spec, tests first, a work branch, a gate | M-LOOP, M-BRANCH, M-GATE |
| No tests | tests designed from requirements, before the build | M-TEST |
| The same rule coded in several programs that disagree | one implementation in `packages/domain` | AD-03, M-CONFIG |
| Credentials handled by hand | secrets only in secret stores | M-SECRET |
| Testing against the live system; warnings like "never run this on a second computer" | environments, shadow mode, dry run | AD-13, AD-07, M-DRYRUN |
| Version numbers bumped by hand in several places | one source of version truth | M-VER |
| AI-written notes treated as the specification | legacy behaviour is evidence; confirmed business rules are the spec | M-EVID, [BR format](../spec/00-index.md) |
| Long unstructured notes | small files with requirement IDs | M-200 |
| The main session doing everything | an orchestrator with one-job sub-agents | M-ORCH |
| "It works" with no proof | every claim labelled with its evidence | M-EVID |
| Runs that end "with errors" and nobody notices | errors surfaced, bounded retries, a visible heartbeat | M-ERR, [spec/17](../spec/17-pc-agent-safety.md) |
| Lists and paths typed into code | configuration edited in the admin console | M-CONFIG, AD-15 |
