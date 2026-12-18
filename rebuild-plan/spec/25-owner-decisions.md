# Owner decisions

This is the only place where open Owner decisions are written in full. Other files cite them as
"OPEN (OD-nn)" and build the recommended option until the Owner answers. How to ask and record:
[method/03](../method/03-owner-decisions-and-gates.md).

Rules for the AI (M-ASK): ask in the Owner's chosen language, at most 4 per round, most important
first, always with the options below and the example. When answered, file a decision record
(M-DECLOG); a Builder job then adds `Answer: <option> - <date> - <link to the record>` under the
entry and, in the same change, updates every rule, matrix cell and test that cites the OD. Why:
an answer recorded in one place but not applied everywhere is the drift this plan exists to stop.

Suggested rounds: 1 (phase 0) OD-02, OD-01, OD-03, OD-04; 2 (phase 0) OD-09, OD-10, OD-11, OD-12;
3 (phase 0) OD-70; 4 (before phase 4) OD-05, OD-13, OD-14, OD-15; 5 (before phase 5) OD-06, OD-07,
OD-08. OD-71 is asked at the start of WP-6.4, OD-40 at the start of WP-6.7.

### OD-01 Which computer runs the PC agent in V1?
- Question: the PC agent needs a computer inside the office network that can open the network drive.
- Why: when it is off, no IR packages are made and the register is not refreshed (NFR-04 in
  [01](01-product-scope.md)). It must run every 15 minutes, even with nobody signed in to Windows.
- Options: **1 (recommended)** the Owner's office PC now; moving later is a reinstall plus
  settings, not a redesign. **2** a dedicated always-on office PC (IT approval, hardware).
  **3** a company server (IT approval).
- Example: PC on 07:00-19:00 on work days: a request at 18:30 is a package by 18:50; one at 21:00
  waits until morning. Also answer: does company IT allow a scheduled task while you are signed out?
- Blocks: SP-5 and phase 3.

### OD-02 Who approved copying company data to the app's private online storage?
- Question: V1 keeps a private online copy of register rows for the project zone (all
  disciplines), Daily Report civil status, page one of Code C replies and the approved drawings.
  Who in the company agreed?
- Why: these are company documents; the legacy copies part of them online already, V1 copies more.
  Without a clear yes the project can be stopped after the work is done.
- Options: **1 (recommended)** the Owner asks his line manager in writing with that list (the AI
  drafts the message), keeps the reply privately, and tells the AI the date; the plan records only
  the date and the approver's role. **2** copy only what the legacy copies (lose other-discipline
  prerequisites and reply pages on phones). **3** not yet: work continues on synthetic data only.
- Blocks: any real company data entering staging or production; must be answered before G3.

### OD-03 Stop producing the three daily PDF reports?
- Question: the office PC makes three PDFs a day (IR status, Code C items, open work) and an
  open-work Excel file. Stop them after cutover?
- Why: rebuilding them needs Excel automation on Windows, the most fragile part of the legacy; the
  app pages show the same, always current, with their age.
- Options: **1 (recommended)** yes: SCR-open-work, SCR-code-c and SCR-progress replace them; each
  PDF reader gets a `viewer` account. **2** keep one printable open-work page made by the app.
  **3** keep all three (adds a Windows report job to the PC agent).
- Example: a manager who printed the open-work PDF opens Open work on his phone or prints the page.
- Blocks: the retirement list in [23](23-migration-cutover.md); the scope of phase 3.

### OD-04 Self-service account requests on the sign-in screen?
- Question: may someone without an account ask for one from the sign-in screen?
- Why: a public form is an open door that needs abuse controls; for about 100 users the Owner
  creates an account in under a minute.
- Options: **1 (recommended)** no: `super_admin` creates accounts and hands over the temporary
  password in person. **2** yes: a form that only creates a pending request, rate-limited,
  approved or rejected by `super_admin`.
- Example: a new engineer joins; the Owner creates `eng.demo2` in SCR-admin-accounts.
- Blocks: SCR-sign-in (phase 4) and SCR-admin-accounts (phase 5); BR-ACC-02.

### OD-05 Interface language?
- Question: which language should the app's screens use? (The AI's messages to the Owner are a
  separate choice, asked at first contact.)
- Why: a second language doubles text checks and adds right-to-left checks on every screen.
- Options: **1 (recommended)** English as today, built with a string catalogue so Arabic can be
  added later (NFR-11). **2** English and Arabic at go-live, switch in Settings. **3** Arabic only.
- Example: with 1, a contractor name written in Arabic still shows correctly in an English screen.
- Blocks: the phase 4 design sweep scope.

### OD-06 Earned value: which activities count an IR with no reply yet?
- Question: today 10 of the 68 activities also count an IR that is sent but not answered, and
  neighbours differ (ground-floor water supply counts it, ground-floor drainage does not). On purpose?
- Why: it changes earned value and which villas count as done.
- Options: **1 (recommended)** keep today's per-activity settings at go-live, visible and editable
  in SCR-admin-ev-setup; review after parity is proven. **2** no activity counts it (A, B, C only).
  **3** every activity counts it.
- Example: villa 101, ground-floor water supply IR sent yesterday, no reply: 1 counts it, 2 does not.
- Blocks: earned-value rules and parity tests (phase 5).

### OD-07 Earned value: how are supply-only items with no IR earned?
- Question: some contract items are supply only (for example supply of plumbing fixtures); no IR
  proves them, so today they never earn anything.
- Why: they are a large share of the contract, so earned value looks far too low without them.
- Options: **1 (recommended)** `super_admin` enters the delivered quantity per period, shown as its
  own line. **2** earn supply together with the installation IR. **3** leave at zero, as today.
- Example: with 1, 40 WCs delivered in March earn 40 x the item rate in March.
- Blocks: the model in [14](14-rules-earned-value.md); phase 5.

### OD-08 Earned value: where do status quantities come from?
- Question: each contract item has a status quantity, typed by hand today, and the earned quantity
  never goes below it. Which document is it copied from, how often, and who enters it?
- Why: it is the floor under every earned-value figure; a wrong or old entry shows a wrong value.
- Options: **1 (recommended)** the monthly progress statement, entered in the first week of each
  month. **2** the consultant's certified quantities, entered when each certificate arrives.
  **3** Other: tell me the document and how often, in one line. With any option `super_admin`
  enters one period at a time in SCR-admin-ev-status, each period dated and audited.
- Example: with 1, the March statement is entered in the first week of April as period "March".
- Blocks: SCR-admin-ev-status; earned-value go-live (phase 5).

### OD-09 May a `manager` create requests and answer Code C?
- Question: should managers be able to write, or only read?
- Why: the legacy allows it; some teams prefer managers not to act for engineers.
- Options: **1 (recommended)** yes, as today. **2** no: managers read everything, write nothing.
- Example: the site manager covers for an absent engineer and sends the requests himself (1).
- Blocks: the matrix in [02](02-roles-permissions.md) and its RLS tests (phase 2).

### OD-10 Who sees earned value and contractor ranking?
- Question: who may see money figures and the ranking of contractors?
- Why: money figures and the ranking are commercial; access should match who needs them.
- Options: **1 (recommended)** `manager` and `super_admin`. **2** everyone signed in, as today.
  **3** `super_admin` only.
- Example: with 1, a viewer opening Progress sees villa progress only, no money and no ranking.
- Blocks: RLS for earned-value and ranking tables (phase 2).

### OD-11 Who may answer a Code C item assigned to one engineer?
- Question: when an item is assigned to one engineer, who may answer it?
- Why: a wrong answer makes the office PC prepare a resubmission nobody wanted.
- Options: **1 (recommended)** the assignee and any `manager` or `super_admin`. **2** only the
  assignee. **3** any engineer; the assignment is a hint.
- Example: villa 101 item assigned to engineer A; with 1, engineer B can read it but not answer.
- Blocks: RLS and SCR-code-c (phases 2 and 4).

### OD-12 What makes a request a duplicate, and for how long?
- Question: when is a new request the same as one already made?
- Why: duplicates waste DC's time; blocking too much stops real work.
- Options: **1 (recommended)** same villa + IR type + floor with an active request (`queued` or
  `claimed`) or a non-rejected IR in the register, no time limit, checked per villa (a twin
  pair's IR covers both). **2** as 1, only within a number of days. **3** active requests only.
- Example: villa 101, drainage riser, ground floor; the register has IR 00001 Rev00 with code C:
  duplicate - answer it in Code C instead.
- Blocks: the duplicate rule in [10](10-rules-ir-requests.md) (phase 2).

### OD-13 Theme?
- Question: light screens, dark screens, or follow the phone?
- Why: small; both themes are tested anyway (M-UI).
- Options: **1 (recommended)** follow the phone, with a remembered toggle in Settings. **2** light
  only. **3** dark only.
- Example: phone in dark mode at night: app dark; switched to light, it stays light next time.
- Blocks: nothing before phase 4.

### OD-14 How long is the parallel run before cutover?
- Question: how long do old and new run side by side before the old is switched off?
- Why: it proves the new system gives the same answers; too short hides rare cases, too long
  doubles the users' work.
- Options: **1 (recommended)** two weeks with zero unexplained differences; an unexplained
  difference is fixed and the two weeks restart. **2** one week. **3** four weeks.
- Example: day 9, a difference explained as a legacy defect: the count continues.
- Blocks: [23](23-migration-cutover.md) and G6.

### OD-15 How long are request history and notifications kept?
- Question: how long do we keep them?
- Why: the free database is small (NFR-08) and we keep only what is needed (NFR-12).
- Options: **1 (recommended)** requests forever; notifications 90 days. **2** everything forever.
  **3** requests 3 years; notifications 30 days.
- Example: with 1, a January notification is gone in May; its request is still in History.
- Blocks: nothing before cutover; the default is built as a setting (`notifications.keep_days`)
  used by the retention job in [08](08-server-api.md).

## Further decisions (OD-16 and later)

ID ranges by topic: OD-16..19 product (unused); OD-20..24 register, requests, Code C,
notifications; OD-30..34 open work, earned value, progress; OD-40..44 PC agent and migration;
OD-50..54 screens; OD-60..64 data and security; OD-70..74 work plan. A new question found during
the work takes the next free ID of its topic. Same format as above, in ID order.

### OD-40 What happens to the old public repository after retirement?
- Question: the legacy web app and its history live in a public repository. Once the legacy is
  retired ([23](23-migration-cutover.md) section 5), what happens to it?
- Why: after retirement nobody needs the old app online; the living plan is already in the private
  repository (AD-01), so nothing is lost.
- Options: **1 (recommended)** make it private and archive it: the old web app stops and its code
  and history stop being public. **2** keep it public, replace its contents with a one-page notice
  pointing to the new app, then archive it. **3** delete it.
- Example: with 1, the old app address stops working; users use only the installed new app.
- Blocks: AG-72 step 6 in [23](23-migration-cutover.md); WP-6.7; G6 close-out.

### OD-70 May the AI prove safe publishing (SP-5) in a test folder on the real share?
- Question: may SP-5 use an empty test folder on the delivery folder's share, outside company folders?
- Why: DC must never see a half-copied or replaced package, and only the real share proves this;
  without it the proof waits until cutover day, where a failure delays the switch.
- Options: **1 (recommended)** yes: the Owner creates one empty test folder there; the AI writes
  only test files in it; the Owner deletes it after SP-5. **2** no: prove it on a local disk now,
  and on the share only at cutover with the doctor's live check (AG-55 item 11).
- Example: two dummy packages both named `test-101` are published there; the second must fail and
  leave the first untouched.
- Blocks: SP-5 (WP-1.9); asked in WP-0.4 round 3.

### OD-71 How does the old app stop taking new entries on cutover day?
- Question: how does the old app stop accepting new requests and Code C answers at
  [23](23-migration-cutover.md) section 4 step 5?
- Why: an entry made in the old app after the switch might be made into a package by nobody, or twice.
- Options: **1 (recommended)** a small, reversible change to the old server script refuses new
  requests and Code C answers with "The IR app has moved: use the new app", while reading still
  works. The AI prepares and tests it on a local copy first; the Owner deploys it with guided
  clicks; it is undone by redeploying the previous version. **2** announcement only: users are
  told, and anything entered anyway is re-entered by hand. **3** switch off the old server's
  deployment: simplest, but the old app then shows errors and reading stops too.
- Example: at 13:00 on cutover day an engineer sends a drainage riser request for villa 101 in the
  old app: with 1 he sees the message and opens the new app; with 2 it may never be made.
- Blocks: WP-6.4 (prepared and tested); WP-6.6 cutover.
