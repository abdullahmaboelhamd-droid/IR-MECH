# 03 Owner decisions, gates and presenting

Owns: M-TALK, M-ASK, M-LOOK, M-DECLOG, M-GATE, M-PRESENT, M-HANDOVER, M-EST.

Why: the Owner is an engineer, not a programmer. A question he cannot answer gets a guess, and a
guess nobody wrote down becomes a defect months later. So decisions are researched, offered as
choices, and recorded; and nothing irreversible happens without his explicit approval.

## M-TALK Talking to the Owner

- Write in the language he chose at first contact (Arabic or English). Files stay in English; IDs,
  file names and commands are never translated.
- Short sentences, no jargon. A necessary technical word gets a one-line explanation the first time
  it appears in a message.
- Anything he must do is click-by-click: one action per numbered step, what he should see after it,
  and what to send back. Commands come one per line, ready to copy, written for his computer's shell
  (derive it), each followed by what he should see.
- Never ask him to paste a password, key or token into the chat; tell him exactly where to put it
  ([M-SECRET](08-code-and-repo-rules.md)).
- Apart from the guided account and secret steps, he never edits a file, database, sheet or app
  setting by hand (AD-15 in [spec/03](../spec/03-architecture.md)).
- Every message ends with the status list ([M-STATUS](04-evidence.md#m-status-the-status-list)).

## M-ASK Asking

1. Research before questions. Never ask what research can answer.
2. Ask only what the Owner owns: business rules, priorities, the look, who may do what, risks he
   accepts. Technical choices are made by the AI with a decision record and shown, not asked.
3. Never ask for a value that can be derived: paths, names, ports, routes, viewports, branch names.
   Derive it, show it marked "derived - say if you want otherwise", let him override.
4. Most important first; at most 4 questions per round.
5. Always multiple choice. The researched recommendation is first and labelled "(Recommended)".
   Each option has a one-line description that carries the fact that decides it.
6. Give one concrete example per question, in his terms (a villa, an IR, a screen).
7. Never end with an open question such as "anything else?". If a free answer is needed, it is the
   last option: "Other: tell me in one line".
8. A proposal with structural choices inside it (a page split into tabs, a new status, two screens
   merged) gets one question per choice: what it is, where it came from (spec ID, legacy, or the
   AI's idea), and the alternative.
9. Show cheap things before expensive ones: a still or sample before a built page.

Example (invented):

```
Question 1 of 2 - How should the History page group requests?
A. By day (Recommended) - engineers look up "what did I send on Monday".
B. By villa - quicker for one villa, but a busy day is spread over many groups.
C. Other: tell me in one line.
Example: villa 101, drainage riser, sent Monday - under A it appears in "Mon 14 Dec".
```

## M-LOOK Look decisions

- Offer side-by-side samples with the same realistic demo content in every option, each in light
  and dark, at desktop (1440x900) and phone (390x844) size.
- Samples are versioned folders of images (and the sample page, if one was built):
  `docs/work/<WP>/samples/<view>-v1`, `-v2`, `-v3`. Never overwrite a version the Owner has seen;
  a change makes a new version.
- The approved version is named in the DECIDED block ([M-BRIEF](01-orchestration.md#m-brief-briefs)).

## M-DECLOG Decision records

1. Every decision, the Owner's or the AI's, gets `docs/decisions/DEC-nnn-<slug>.md` from
   [DECISION-RECORD](../templates/DECISION-RECORD.md): question, options, pick, who decided, why.
2. "Who decided" is exactly one of:
   - `owner`: the Owner picked an option;
   - `recommended`: the Owner told the AI to take its recommendation;
   - `derived`: the AI derived it from facts, showed it, and the Owner did not override it.
3. A record that answers an open question `OD-nn` says so; a Builder job then marks that question
   answered in [spec/25](../spec/25-owner-decisions.md) with a link to the record.
4. Records are never edited after the decision. A changed mind is a new record that supersedes it.

## M-GATE Gates

- Plan approval is not merge approval. Commits happen only on work branches.
- Nothing merges to `main`, deploys to production, is published, or is written to an outside system
  without the Owner's explicit approval at a gate, based on a report he can understand.
- Two kinds: a **WP gate** ends every work package (approves merging it); a **phase gate** `G0`..`G6`
  ends a phase ([work/00](../work/00-index.md)) and approves what the phase unlocks, such as live
  mode. One extra: the **deploy gate** inside WP-6.4, at the end of loop step 10, approves the
  first production deploy before any production command
  ([work/phase-6](../work/phase-6-cutover.md)).
- The report uses [GATE-REPORT](../templates/GATE-REPORT.md). It ends with one multiple-choice
  question: approve (recommended only when nothing major is open), approve except listed items, or
  not yet.
- Approval is a reply that picks an approve option. Silence, praise or an unrelated "ok" is not
  approval: ask the gate question again once, unchanged.
- The approval is recorded as a decision record before anything is merged.

## M-PRESENT Presenting

1. Open every image yourself first. Never send a picture you have not looked at.
2. Send, in this order:
   - the contact sheets and the key old/new pairs ([06](06-ui-verification.md));
   - the one command that opens the result in demo mode, and the address to open;
   - each claim with its label ([M-EVID](04-evidence.md#m-evid-evidence-labels));
   - the decisions register of this WP: each record as "question -> pick (who decided)";
   - the minors and anything still open, each with its cost and a worth-fixing recommendation;
   - the estimate given and the real time ([M-EST](#m-est-estimates));
   - the status list.

## M-HANDOVER Hand-over

At the end of a work package and of every session:
1. List the changed files and where the diff is (branch name and the command to see it).
2. List what is still open, each with its next step.
3. Stop every local server the AI started: by pid, then check the port is free
   ([M-SERVERS](08-code-and-repo-rules.md)).
4. Update `STATUS.md` ([template](../templates/STATUS.md)).

## M-EST Estimates

1. Before each WP, and before any step expected to take over 30 minutes or any of the Owner's time,
   give an estimate: AI time and Owner time, separately.
2. Mark each number `measured` (from a recorded earlier run) or `guess`.
3. After the step, record the real time next to the estimate in `STATUS.md`. From then on, use the
   measured time instead of the guess for similar steps.
4. When a step runs 50% over its estimate, tell the Owner and give a new estimate before continuing.
