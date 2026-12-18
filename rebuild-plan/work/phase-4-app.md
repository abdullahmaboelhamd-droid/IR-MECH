# Phase 4: app screens, from demo data to real data to writes

Gate G4 ([00-index](00-index.md)). Screens: [spec/18](../spec/18-screens-field.md),
[spec/19](../spec/19-screens-insight.md); design: [spec/21](../spec/21-design-system.md); method:
[06](../method/06-ui-verification.md) and [07](../method/07-ui-glitch-guards.md). Nothing is
deployed to production in this phase; previews use staging (AD-13).

Why demo first: a screen checked only on today's data breaks on the first empty list, long name
or lost connection. Every state is built and seen on invented data before real data is wired.

## Screen-group pattern (every screen WP of phases 4 and 5)

1. Steps 1-4: research, restate, decisions (look questions with samples,
   [M-LOOK](../method/03-owner-decisions-and-gates.md#m-look-look-decisions)), and `plan.md` listing
   every state of every screen of the WP.
2. Step 5: component and end-to-end tests written from the screens' AC IDs.
3. Step 6: build on the demo fixture `fixtures/demo/`, every state reachable by `?demo=<state>`
   ([M-DEMO](../method/06-ui-verification.md#m-demo-demo-mode)); write actions talk to a fake server.
4. Steps 7-9: Builder sweep over the full matrix (at most 2 passes), fresh audit, at most 2 fix
   rounds.
5. Step 10: present on demo data; the Owner approves the look and the flow.
6. Step 11: real data read-only on staging with its live proof
   ([M-REAL](../method/04-evidence.md#m-real-real-data-proof)); needs G3.
7. Writes proof (M-REAL item 5): each write action on staging by a test account of every allowed
   role, the row read back; each denied role refused; one action sent offline, then online.
8. Step 12: WP gate.

"Every AC of a screen" means its own `AC-<screen>-nn` plus every AC-common-nn of
[spec/18](../spec/18-screens-field.md) as it applies to that screen.

Evidence for every screen WP ("as the pattern"), in `docs/evidence/<WP>/`: the last sweep and its
contact sheets (demo data; PROVEN-LIVE for the UI), test reports (PROVEN-BY-TEST),
`real-data-proof.md` and the writes proof (PROVEN-LIVE on staging), one exploratory session
([M-EXPLORE](../method/05-testing.md#m-explore-exploratory-session-before-each-gate)).

## WP-4.1 Design system and the sweep tool
- **Goal:** The tokens, components and wording of spec/21 exist in a gallery on demo data, and the
  sweep tool raises every flag of method/06.
- **Depends on:** G3; steps 1-10 MAY start after G2 ([00-index](00-index.md) section 2).
- **Read first:** [spec/21](../spec/21-design-system.md); [method/06](../method/06-ui-verification.md);
  [method/07](../method/07-ui-glitch-guards.md); AD-02.
- **Deliverables:** `apps/web` (React, strict TypeScript, Vite); tokens in both themes (teal brand,
  orange accent, contrast measured); core components; the string catalogue; a gallery route with
  every component state; demo mode; the sweep tool and contact-sheet maker; legacy capture from a
  local copy with outside requests blocked; lint rules (raw colours, raw HTML, empty catch).
- **Acceptance:** DS-01..18 of spec/21 (DS-19, DS-20 in WP-4.9); M-DESIGN 1-16; M-GLITCH guards
  3, 5, 10, 16; NFR-06 on the gallery; NFR-11; SEC-16; one planted defect per sweep flag is caught.
- **Evidence:** gallery sheets (PROVEN-LIVE for the UI); planted-defect results (PROVEN-BY-TEST).
- **Owner:** round-4 decisions (OD-05, OD-13, OD-14, OD-15); pick a look from 2 or 3 samples.
- **Stop if:** a brand colour fails contrast in one theme unless its hue changes (show him options);
  a flag cannot be measured reliably ([M-FLAKY](../method/05-testing.md#m-flaky-no-hidden-flakiness)).

## WP-4.2 App shell, sign-in and offline outbox
- **Goal:** People sign in, change the first password, move around the app, and keep working
  offline with a visible outbox.
- **Depends on:** WP-4.1; WP-2.2.
- **Read first:** SCR-sign-in, SCR-outbox, SCR-settings in [spec/18](../spec/18-screens-field.md);
  AD-11; NFR-03; [spec/07](../spec/07-security.md) section 3.
- **Deliverables:** the shell and navigation; SCR-sign-in with the forced password change;
  SCR-outbox; SCR-settings (push comes in WP-4.8); service worker and cache; the outbox.
- **Acceptance:** every AC of these screens; AC-common-01..11 on the shell; BR-ACC-03; SEC-01,
  SEC-05, SEC-08, SEC-14, SEC-19; NFR-03; M-GLITCH 12-14 (three actions offline, the middle one
  refused, the third still sent).
- **Evidence:** as the pattern; the staging response headers (PROVEN-LIVE).
- **Owner:** sign in on his phone from a staging preview with a test account; try the outbox.
- **Stop if:** an app update can lose outbox entries (NFR-03).

## WP-4.3 Requests: home, new IR, history
- **Goal:** An engineer sends IR requests in under a minute, also offline, and follows them.
- **Depends on:** WP-4.2; WP-2.5. Step 11 needs G3.
- **Read first:** SCR-home, SCR-new-ir, SCR-history in [spec/18](../spec/18-screens-field.md);
  [spec/10](../spec/10-rules-ir-requests.md).
- **Deliverables:** the three screens; writes through API-submit-ir-requests and
  API-cancel-ir-request.
- **Acceptance:** every AC of the three screens; BR-REQ-01..04 and BR-REQ-07 as seen by the user;
  SC-03 in shadow (a phone request is a verified package in the shadow folder within 20 minutes).
- **Evidence:** as the pattern; the SC-03 timing (PROVEN-LIVE on staging, shadow).
- **Owner:** try a request on his phone, online and offline. About 15 minutes.
- **Stop if:** a send can create two requests for one client UUID.

## WP-4.4 Code C
- **Goal:** Engineers see Code C items and answer them; managers assign them.
- **Depends on:** WP-4.2; WP-2.6. Step 11 needs G3.
- **Read first:** SCR-code-c in [spec/18](../spec/18-screens-field.md); [spec/11](../spec/11-rules-code-c.md).
- **Deliverables:** SCR-code-c; writes through API-answer-code-c, API-type-code-c-comment,
  API-assign-code-c.
- **Acceptance:** every AC of SCR-code-c; BR-CC-03, BR-CC-04, BR-CC-06, BR-CC-07, BR-CC-09..11;
  two users answering one item: one wins, the other sees why.
- **Evidence:** as the pattern.
- **Owner:** answer one demo item each way. About 10 minutes.
- **Stop if:** a combined view can show a better state than its worst part (BR-CC-06).

## WP-4.5 Site insight: map, villa, open work, project
- **Goal:** Anyone signed in sees, per villa and per work, what is done, open, sent and waiting.
- **Depends on:** WP-4.2; WP-2.8, WP-2.11. Step 11 needs G3.
- **Read first:** SCR-map, SCR-villa, SCR-open-work, SCR-project-info in
  [spec/19](../spec/19-screens-insight.md); [spec/13](../spec/13-rules-open-work.md).
- **Deliverables:** the four screens, read-only.
- **Acceptance:** every AC of the four screens; BR-OW-10, BR-OW-11; NFR-02 (map at 30 frames per
  second or more with every villa drawn); NFR-05 freshness labels.
- **Evidence:** as the pattern; the map frame-rate measurement (PROVEN-LIVE).
- **Owner:** compare five villas he knows with the legacy app. About 15 minutes.
- **Stop if:** a figure on screen is computed in the browser instead of read from a snapshot (AD-03).

## WP-4.6 Progress, earned value and contractors
- **Goal:** Managers see progress, earned value and the contractor ranking; others see only what
  OD-10 allows.
- **Depends on:** WP-4.2; WP-2.9, WP-2.10. Step 11 needs G3.
- **Read first:** SCR-progress, SCR-earned-value, SCR-contractors in [spec/19](../spec/19-screens-insight.md);
  [spec/14](../spec/14-rules-earned-value.md), [spec/15](../spec/15-rules-progress.md).
- **Deliverables:** the three screens, read-only, with drill-down.
- **Acceptance:** every AC of the three screens; BR-EV-10, BR-EV-11 (display); BR-PRG-07,
  BR-PRG-08 (a `viewer` gets no money and no ranking from the server); SEC-17 for any export.
- **Evidence:** as the pattern.
- **Owner:** nothing beyond the step-10 approval; the figures are checked in WP-5.7.
- **Stop if:** any amount reaches a role OD-10 excludes.

## WP-4.7 Drawings and news
- **Goal:** Drawings open on the phone, also offline once opened; news is read in the app.
- **Depends on:** WP-4.2; WP-3.7. Step 11 needs G3.
- **Read first:** SCR-drawings, SCR-news in [spec/19](../spec/19-screens-insight.md); AD-12; SEC-18.
- **Deliverables:** the two screens; download on open, hash check, offline keep.
- **Acceptance:** every AC of the two screens; AD-12; SEC-18; NFR-03 (a drawing opened before
  opens offline); NFR-08 (no "download all").
- **Evidence:** as the pattern.
- **Owner:** open one drawing on his phone, then again in airplane mode.
- **Stop if:** a signed link is logged or stored.

## WP-4.8 Notifications on real phones
- **Goal:** Notifications appear in the app list and as pushes on a real iPhone and Android phone.
- **Depends on:** WP-4.2; WP-2.7. Step 11 needs G3.
- **Read first:** SCR-notifications, SCR-settings in [spec/18](../spec/18-screens-field.md);
  [spec/12](../spec/12-rules-notifications.md); the SP-3 result.
- **Deliverables:** SCR-notifications; the push switch in SCR-settings.
- **Acceptance:** every AC of SCR-notifications and the push part of SCR-settings; BR-NOT-04,
  BR-NOT-06, BR-NOT-09; SEC-22; SC-04 on staging (PROVEN-LIVE when a real new Code C arrives
  during the shadow run; until then PROVEN-BY-TEST with a synthetic import).
- **Evidence:** as the pattern; arrival times on both phones (PROVEN-LIVE).
- **Owner:** install the staging app on both phones, turn notifications on, report what arrives.
- **Stop if:** a push payload holds more than SEC-22 allows.

## WP-4.9 Install, update, devices and performance
- **Goal:** The app installs, updates without losing data, and meets the device, speed,
  accessibility and load requirements.
- **Depends on:** WP-4.3..4.8.
- **Read first:** DS-19, DS-20 in [spec/21](../spec/21-design-system.md); NFR-01, NFR-02, NFR-03,
  NFR-06, NFR-07 in [spec/01](../spec/01-product-scope.md); M-VER.
- **Deliverables:** the install and update flow; CI performance budgets; an accessibility check
  per route and state; a load test on staging with synthetic data.
- **Acceptance:** DS-19, DS-20; NFR-01 (one real iPhone, one real Android phone); NFR-02; NFR-06
  (zero serious or critical); NFR-07; M-GLITCH 12 (a new build shows after Reload, the outbox kept).
- **Evidence:** device check list, budget and load reports (PROVEN-LIVE on staging).
- **Owner:** install the app on both phones from the browser; update once when told.
- **Stop if:** a budget is missed by more than 20% (bring options before cutting features).
