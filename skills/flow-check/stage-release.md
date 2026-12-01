# Stage: release — is it fit to ship

Read this together with `SKILL.md` and `stage-build.md`. `§n` is a section of SKILL.md; `step n` is a step of this file unless the build file is named.

The release stage is the build stage done across everything that is about to ship, plus gates that pass or fail. It answers one question: can this go out today. All three lenses always apply.

## Step 1. Scope and where to run it

- The core journeys are those of §8 step 3 (for one feature: its goals, §3). `all` checks every journey the §8 way. A named feature checks its own journeys plus every other journey its change can reach (shared navigation, a shared component, sign-in, billing): list those and say why each is in. Reading the diff to find them is operator setup (§4).
- Run it on what will ship: a production build served locally, or a preview / staging deployment. A dev server is not what users get; if it is all you have, G7 is "not measured". The safety boundary of §4 holds throughout: never production, never a real payment or a real message.
- Walk each core journey as `stage-build.md` says (all passes, all lenses). The gates are checked during those walks, not instead of them.

## Step 2. The gates

Each gate is **pass**, **fail**, **n/a: <reason>** or **not measured: <reason>**. A pass states what it covered and what it read, e.g. `0 console errors on 14 of 14 walked pages, read via <tool>`; covering only part of what the gate names is "not measured: n of m". A gate cannot be argued down: a failed gate is a finding (at least P2, and P1 when a user would notice it) and keeps the verdict from "Ship".

- **n/a** is for a gate that cannot apply to this product (one language only: G8; no sign-in: part of G11; nothing carried: G1; a desktop-only product, `stage-build.md` step 4.3: the phone width of G2 and G5). It counts as a pass.
- **not measured** is for a gate that applies but was not read. When it cannot be read in this environment at all (no production build for G7, no way to get a brand-new account for G2), the Incomplete verdict names it once and says what would make it measurable, and the closing question (§10) asks whether to accept the gap. If the user accepts, the verdict is judged on the other gates and the report keeps the line "accepted unmeasured: <gate>".
- A core journey stopped at a safety stop point (§4) is G2 "not measured: stopped at <control>", never a fail.

| # | Gate | Passes when |
|---|---|---|
| G1 | Earlier findings | every P0 and P1 carried from the design and build reports (§9) is resolved against its "Done when" |
| G2 | Journeys | every core journey reaches its end point on desktop and at phone width; first-run journeys with a brand-new account |
| G3 | Page errors | no error in the console on any walked page |
| G4 | Failed requests | no 5xx, and no 4xx the user did not cause, on any walked page |
| G5 | Layout | no sideways scroll, overlap or cut-off text at 390, 768, 1280 and 1440 px wide, on every page of the core journeys |
| G6 | Accessibility | an automated scan (axe-core, or the browser tool's own audit) reports no critical or serious issue on any walked page; the keyboard-only pass completes every core journey; focus is always visible |
| G7 | Speed | on each entry page and each key step, with the CPU slowed 4× and the network at Slow 4G (CDP `Emulation.setCPUThrottlingRate`, `Network.emulateNetworkConditions`), read in the page (PerformanceObserver: largest-contentful-paint, layout-shift, event): largest content within 2.5 s, layout shift at most 0.1, response to input within 200 ms. Numbers read without throttling are recorded as "unthrottled" and the gate is "not measured" |
| G8 | Languages | on the core journeys' pages at desktop width, in every language the product ships: all copy present, nothing left in the fallback language, nothing overflowing its box |
| G9 | Stress | the scenarios of step 3 end without lost input, a dead end, or an action done twice |
| G10 | Round trips | what the user creates shows up where they will look for it without a reload; an edit is still there after a reload; a delete removes it everywhere it was shown |
| G11 | Edges | a wrong URL gets a page that leads back; a signed-out visit to a signed-in page leads to sign-in and then back to that page; the browser's Back never loses work without warning |

Known noise (a browser extension's console line, an expected 401 from a sign-in probe) may be set aside only by naming each entry and its reason in the report. Without that, every console error counts.

G3, G4, G6 and G7 use your instruments (§4). When the browser tool cannot read the console, the network or timings, the gate is "not measured", never "pass".

## Step 3. Stress scenarios (G9)

Run each scenario once per distinct kind of form or flow on the core journeys (one sign-up form, one upload, one checkout), not once per journey. §4's safety boundary comes first: a control it says not to click is never clicked here either; that scenario is "not run: real-world effect". A scenario your tool cannot perform (throttling, going offline, zoom) is "not run: <reason>". G9 is judged on the scenarios run, names the ones not run, and is "not measured" if scenario 1, 2 or 12 was not run.

1. **Twice**: double-click every submit and save button that has no real-world effect. One result, not two.
2. **Interrupted**: half-way through a form or a multi-step flow, refresh; go back; close the tab and return. The work is still there, or the user was warned before losing it.
3. **Wrong turn**: click the wrong thing on purpose at each decision. Count the clicks to get back on track.
4. **Two tabs**: the same account in two tabs; change something in one, act on it in the other.
5. **Session ended**: only with a test account you can sign back into yourself, in a browser profile of your own. Sign out in one tab, act in the other. The user is told, signs in, and lands back where they were.
6. **Slow and offline**: throttle the connection, then cut it during a submit. A waiting state appears, the failure is reported, a retry works, nothing is sent twice.
7. **Awkward input**: a very long name, an apostrophe and accented letters, emoji, right-to-left text, pasted formatted text, leading and trailing spaces. Nothing is silently changed, cut or rejected without a reason.
8. **Awkward files** (where there are uploads): the wrong type, a very large file, a huge image, a phone photo format. The limit is stated before the upload, and the refusal says what to do.
9. **None, one, many**: zero items, one item, many. Use seeded data for "many", or at most 20 items you create. Empty states, sorting, search and paging hold.
10. **Returning**: do the core journey a second time with the same account. It is faster, and it is clear what was made the first time.
11. **Zoomed**: browser zoom at 200 %. Everything is still reachable.
12. **No way back**: every delete, send, publish and pay says exactly what will happen, and offers a confirmation or an undo (stop at the confirmation, §4).

A scenario that does not apply to this product is listed with the reason.

## Step 4. The report (release)

Folder `…-<topic>-release` (§7). For `all`, the §8 format; for one feature, the §7 format with the build file's sections. Put this at the top:

```
## Verdict: Ship | Ship after fixes | Do not ship | Incomplete

## Gates
| # | Gate | Result | Coverage and evidence |

## Must fix before shipping
(every P0, every P1, every failed gate: ID, problem, fix, Done when)
```

Then the carried findings (§9), `## Stress scenarios` (one row per scenario: what you did, what happened, result), then the journeys.

The verdict is the first of these that applies:
1. **Do not ship**: any P0, a core journey that cannot be finished (a stop at a safety stop point is not that), or a P1 whose fix changes the flow.
2. **Incomplete**: a gate is "not measured", a pass was not walked, or the walk fails `stage-build.md` step 1. Say what is missing to finish the check.
3. **Ship after fixes**: P1s whose fixes do not change the flow, or failed gates. P2 and P3 findings never hold a release. List them; a release recheck accepts them (§9).
4. **Ship**: every gate passes (n/a counts as a pass), no P0 or P1.

The chat summary (§7) leads with the verdict and the failed or unmeasured gates, one line each.
