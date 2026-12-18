# 07 UI glitch guards and design baseline

Owns: M-GLITCH (items 1-16), M-DESIGN. Product values (colours, sizes, wording): [spec/21](../spec/21-design-system.md).

Why: these glitches are cheap to prevent and expensive to find later. Each has a guard built in from
the start and a named check that catches it. Items 12-16 matter most in an offline-first app.

## M-GLITCH Known glitch classes

Each item: symptom, guard (MUST be built in), and what catches it.

1. **Half-drawn content while scrolling.** Items show blank or half-styled, then pop in, because the
   start state of an entrance was applied a frame late.
   Guard: the start state (opacity, transform) is in the style sheet before the element is inserted,
   never set by script afterwards. Caught by: Auditor scrolls the `many` state at phone width.
2. **Page jumps on focus or route change.**
   Guard: programmatic focus uses `preventScroll`; a route change sets the scroll position once, on
   purpose; images and late content reserve their space. Caught by: e2e test that the scroll position
   is unchanged after focus; `not-settled` flag.
3. **One stray brace collapses a style sheet.**
   Guard: run the CSS check after every CSS edit, in the pre-commit hook and in CI
   ([M-LINT](08-code-and-repo-rules.md)). Caught by: the CSS check; `css-loss` flag.
4. **A shared style or script edited for one page breaks another.**
   Guard: shared files have one owning job ([M-PAR](01-orchestration.md#m-par-parallel-jobs));
   page-only styles are scoped to the page. Caught by: the sweep scope rule and old/new sheets.
5. **Console errors from content-security rules, missing files or a missing icon.**
   Guard: the content-security policy lives in one file; the build fails on a missing asset; a test
   checks that every icon name used exists. Caught by: `console` and `broken-media` flags.
6. **A sticky bar hides the focused element.**
   Guard: `scroll-padding` on the scroll container equals the sticky bars' heights.
   Caught by: Auditor tabs through the longest form at phone width.
7. **A toast covers the main action.**
   Guard: toasts sit in a region that never overlaps the view's main action or any control; at most
   3 at once. Caught by: `overlap` flag in the `overlays` state.
8. **Long names overflow or cause sideways scroll at phone width.**
   Guard: `min-width: 0` on grid and flex children; `overflow-wrap: anywhere` on user text; an
   ellipsis only where truncation is meant, with the full text reachable. Caught by: the `long`
   state; `sideways-scroll`, `off-screen`, `clipped-text` flags.
9. **Stale data resets a control in use, or two tabs overwrite each other.**
   Guard: every editable item has a revision; a write sends the revision it read and is refused on
   mismatch with a plain message; a background refresh never re-renders a control that has focus
   or unsent input. Caught by: concurrency tests
   ([M-TECH](05-testing.md#m-tech-test-design-techniques)); the Auditor's two-tab check.
10. **A sweep that never settles because of an autoplaying part.**
    Guard: no endless animation on static UI; spinners only while loading.
    Caught by: `not-settled` flag.
11. **Flags on things nobody can see.**
    Guard: the sweep skips hidden and zero-size elements; any flag left on an invisible element is
    explained, not "fixed" ([M-SWEEP](06-ui-verification.md#m-sweep-sweep-and-flags)).
    Caught by: self-check notes, Auditor review.
12. **Service-worker cache version drifts from the app version and serves stale files.**
    Guard: the cache name is generated at build time from the one app version ([M-VER](08-code-and-repo-rules.md));
    old caches are deleted on activation; only successful responses are cached; Settings shows the
    version. Caught by: a build test that cache name equals app version; an e2e test that a new
    build is shown after two reloads.
13. **One rejected offline item blocks every later one forever.**
    Guard: each outbox item is sent and settled on its own; a rejected item is marked failed with
    the server's reason, shown with retry and discard (AD-11), and the next item still goes; retries
    back off and stop after a set count. Caught by: an offline test with a rejected middle item.
14. **"Sent" shown before the server confirmed.**
    Guard: three wordings: "Waiting to send" (in the outbox), "Sent" only after the server's
    confirmation, "Not sent: <reason>". Caught by: an e2e test with a held server response.
15. **A status check that treats an empty value as a match.**
    Guard: statuses are a closed list compared by equality; an empty or unknown value is its own
    visible state; never a substring or "contains" test on codes. Caught by: unit tests with empty,
    unknown, lower-case and padded values.
16. **A text escape that misses one quote character inside an inline handler.**
    Guard: no inline event handlers and no HTML built from strings; user text goes through the
    framework's text binding; the content-security policy forbids inline script. Caught by: a lint
    rule banning raw HTML injection; an abuse test typing `'"<>&` into every text field.

## M-DESIGN Design baseline (method rules every screen meets)

Colour and theme:
1. Every colour token is defined in both themes; components use tokens, never raw colour values
   (lint check).
2. The theme is applied before first paint: one small head script, allowed by its hash in the
   content-security policy. No flash of the wrong theme.

Keyboard and structure:
3. A visible 3 px focus ring on every focusable element.
4. Every action can be done by keyboard. Escape closes overlays and returns focus to the opener.
5. Programmatic focus never scrolls the page (item 2).
6. Landmarks (header, navigation, main) and exactly one `h1` per view.
7. Toasts and status messages are announced through live regions.
8. Every input has a visible label tied to it.

Motion:
9. State changes take 120-280 ms and animate only transform and opacity.
10. No endless loops on static UI. The device's reduced-motion setting turns motion off.

Overlays:
11. At most 3 toasts; never over the view's main action or any control.
12. Inline confirms instead of modal dialogs wherever possible.

Wording:
13. Friendly, plain, short, sentence case. Buttons name the action ("Send request", not "OK").
14. Every empty state says what to do next and offers one primary action.
15. Every error says what happened and what to do now.
16. One status vocabulary everywhere, as defined in [spec/21](../spec/21-design-system.md).

Checked by: the sweep flags, the Auditor's checklist
([M-AUDIT](06-ui-verification.md#m-audit-fresh-audit)), component tests and lint.
