# SouthMech rebuild plan

## What this folder is

A complete plan to rebuild the SouthMech app properly: one set of rules, real accounts and roles,
an admin console where you change settings yourself, and proof for every step. It is written for
your AI assistant. It tells the AI what to build, how to work, and how to prove each result. You do
not need to read the technical files.

## The first message to paste into your AI

1. Use your Windows PC: the office PC that will run the new office program, if you can.
2. Open your AI coding tool in the folder where this repository is downloaded (the folder that
   holds `rebuild-plan`).
3. Not downloaded yet? Open the tool in your Documents folder and ask it to download (clone) this
   repository from the address in your browser's address bar on the repository page. Then open
   the tool again in the new folder.
4. Paste this message:

```
Pull the latest main of this repository, then read rebuild-plan/AGENTS.md and rebuild-plan/README.md and follow them exactly: you are the orchestrator only, start at work package WP-0.1, and do not write any code yourself.
```

Paste the same message at the start of every later session. The AI finds where it stopped.
In the first session it asks which language you want for its messages: Arabic or English.

## What will happen, phase by phase

| Phase | What happens | What you do | Ends with |
|---|---|---|---|
| 0 | Safety first. The AI reviews the old notes and instructions, lists every old piece, and collects your decisions. | Answer multiple-choice questions. Approve the clean-up. | Gate G0 |
| 1 | A new private repository, the accounts, a test copy of the system, and small proofs of the risky ideas. | Create accounts while the AI guides each click. | Gate G1 |
| 2 | The database, sign-in, roles and all business rules, each with tests. | Confirm rules in plain words. | Gate G2 |
| 3 | The office-PC program runs in "shadow" mode: it reads, writes nothing to company files, and its results are compared with the old system. | Let it run on your office PC. Look at the comparison. | Gate G3 |
| 4 | The app screens: first with demo data, then real data read-only, then saving. | Try the screens on your phone and PC. Pick between looks. | Gate G4 |
| 5 | The admin console and the earned-value rework. | Answer the earned-value questions. Try the admin pages. | Gate G5 |
| 6 | Old and new run side by side, then the switch. | Approve the switch. | Gate G6 |

At each gate you get a short report: what was built, how to try it, what is proven and how, what is
still open, and what your approval means. Each phase starts with an estimate of the AI's time and
yours, and ends with the real times.

## What you will be asked to do

- **Answer decisions.** Always multiple choice, with the recommended option first and the reason in
  one line. You can always pick "Other" and write one line.
- **Create accounts.** The AI guides each click and tells you what you should see. Never paste a
  password, key or token into the chat: the AI tells you exactly where to put it instead.
- **Try things.** The AI gives you one command or one link that opens a demo.
- **Approve gates.** Reply with one of the offered options. Nothing else counts as approval.
- **Open a helper session**, only if your AI tool cannot start helpers by itself: the AI tells you
  how to open a new session in the same folder and which line to paste; come back when it says "done".

If a question is too technical, reply "I don't know": the AI must then research and recommend.
To stop at any time, write "stop": the AI saves where it is and stops everything it started.

## What will NOT happen without your approval

- Nothing is merged, published or put live.
- Nothing is written to the DC register, the Daily Report, the reply PDFs or the IR folders.
- No old file is deleted, and no old note is changed before gate G0.
- No paid service is added: everything runs on free plans.
- The switch from the old app does not happen.

## The current app keeps working

Until you approve the switch at gate G6, the current app, the hourly PC job and the app's Google
Sheet keep working exactly as today. The new office-PC program runs beside them in shadow mode and
writes nothing to company files.

## Reading map for the AI

1. [AGENTS.md](AGENTS.md): binding rules, session protocol, where things live. Read it first.
2. [method/](method/01-orchestration.md): how to work, files 01 to 09, indexed in AGENTS.md.
3. [work/00-index.md](work/00-index.md): phases, gates, work packages; then the current phase file.
4. [spec/00-index.md](spec/00-index.md): glossary, ID schemes, and the index of the product spec.
5. [templates/](templates/STATUS.md): the forms for status, briefs, gate reports, decisions, tests
   and bugs.
