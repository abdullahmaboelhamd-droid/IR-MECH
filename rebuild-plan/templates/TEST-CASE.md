# T-[AREA]-[nnn]: [what it proves, one line]

<!-- One test case. Catalogue format and AREA codes: spec/22-test-catalogue.md. Designed from the
requirement, never from the code (M-TEST in method/05). Committed cases use invented data only. -->

Proves: [BR-... / AC-... / SEC-... / AG-...]
Technique: [equivalence classes | boundary values | decision table | state transition |
permission matrix | negative and abuse | idempotency and retry | offline and reconnect |
concurrency] (M-TECH)
Level: [domain unit | component | integration | end-to-end | PC agent | characterization |
parity] (M-LEVELS)
Environment: [local | staging] - never production
Automated in: [file path and test name | manual: the reason]

## Preconditions

[The starting state: who is signed in, which records exist, which settings apply.]

## Data

[Fixture file and the records used, e.g. `fixtures/requests/duplicates.json`: villa 101, drainage
riser, ground floor.]

## Steps

1. [One action per step.]
2. [...]

## Expected result

[What the requirement says must happen: exact values, messages, states.]

## Negative side

[The denied, empty or invalid variant, unless it has its own test case: give that ID.]

## Run history

| Date (UTC) | Commit | Environment | Result | Evidence |
|---|---|---|---|---|
| [date] | [abc1234] | [local] | [pass / fail] | [path] |
