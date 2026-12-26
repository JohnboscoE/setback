# Done criteria — Generator placement Lens

Written **before** any product code, per the Round 1–2 lesson that "done" has to be something you can check.
One LEAF scenario per criterion, named after it. A criterion with no scenario is not done.

## Standing rules for every scenario

1. **No scenario sets the state it asserts on.** Every state change is produced by SIK input (click-as-pinch) or by moving the unit / head pose. A scenario that calls a handler directly, or writes `violationActive` itself, proves nothing.
2. **Every scenario must have been seen to fail.** For each criterion below there is a named mutation — break it on purpose, confirm the scenario goes red, restore. A test that has never failed is not a test.
3. **Asserts are on world-space values, not pixels.** Radius in metres, bearing in degrees, level in dB.
4. Scenario logs are committed to `devpost/leaf-results-<date>.txt`. The log is the evidence; the README claim is not.

---

## C1 — An opening inside the envelope is marked on the opening itself

- **Input:** unit placed at pose A; one opening present at bearing 30°, distance 2.1 m from the unit, inside the ⟦VERIFY: envelope radius from Q6⟧ envelope.
- **Expected:** within 1 s, a marker exists and its transform is parented to the opening's surface — not to the camera, not to a screen-space panel.
- **Scenario:** `c1-opening-inside-envelope-marked`
- **Mutation:** parent the marker to the camera instead. Scenario must go red on the parent assertion.

## C2 — No opening inside the envelope produces no marker and no tone

- **Input:** unit placed at pose B; nearest opening outside the envelope radius.
- **Expected:** `violationActive == false`, zero markers, tone silent.
- **Scenario:** `c2-no-violation-silent`
- **Mutation:** invert the radius comparison. Scenario must go red.

## C3 — Moving the unit out of violation clears the state

- **Input:** start at pose A (violating), drive the unit to pose B (clear) through normal input.
- **Expected:** marker removed and tone stopped within 1 s of crossing the boundary; no stale marker left behind.
- **Scenario:** `c3-clears-on-move`
- **Mutation:** skip the teardown on state exit. Scenario must go red on the stale-marker assertion.

## C4 — The envelope renders at true world scale

- **Input:** envelope configured to ⟦VERIFY: radius from Q6⟧.
- **Expected:** measured world-space radius within ±5% of configured, in the environment chosen in Q3.
- **Scenario:** `c4-envelope-true-scale`
- **Mutation:** apply a 0.5 scale factor to the envelope root. Scenario must go red.
- **Note:** if Q3 shows true scale does not fit the preview environment, this criterion changes to "renders at labelled scale S, and the UI and video state S" — and the label becomes a freeze-check line.

## C5 — The tone carries the warning with no view at all

- **Input:** violated opening placed outside the field of view; then the same opening centred.
- **Expected:** a measured level difference between off-view and centred, with position and distance effects enabled. Record the actual figure — right-minus-left and off-view vs centred, in dB.
- **Scenario:** `c5-offview-tone-measured`
- **Mutation:** disable distance effects. Scenario must go red, and the measured delta must collapse.
- **Note:** the measured number goes in the README. It is the one piece of evidence a generic screening pass cannot manufacture.

## C6 — A downward glance finds the ground lines

- **Input:** head pose set to the demo's resting pose; unit in violation.
- **Expected:** ground lines intersect the lower region of the 32×37° field of view — the user does not have to turn their neck to find them.
- **Scenario:** `c6-ground-lines-in-glance`
- **Mutation:** shorten the lines so they terminate at the envelope edge only. Scenario must go red.

## C7 — The chevron points at the nearest violated opening

- **Input:** two openings in violation at different bearings.
- **Expected:** chevron bearing within ±10° of the nearer one; it re-points when the nearer one is cleared.
- **Scenario:** `c7-chevron-bearing`
- **Mutation:** point at the first opening found rather than the nearest. Scenario must go red with the two-opening input.

## C8 — The Lens never displays an affirmative safety state

- **Input:** every reachable state, including no-violation.
- **Expected:** no green zone, no "safe", no tick, no affirmative placement recommendation anywhere in the UI. Absence of violation is shown as absence, not as approval.
- **Scenario:** `c8-no-affirmative-safe-state`
- **Mutation:** add a green "safe to place" badge on the no-violation state. Scenario must go red.
- **Why:** see `harm-and-limits.md`. This is the criterion that exists because a wrong green badge can kill a family.

## C9 — The limits are stated before any placement UI

- **Input:** cold start.
- **Expected:** the Lens states it does not replace a CO alarm and does not measure CO, before the first placement interaction is reachable.
- **Scenario:** `c9-limits-shown-first`
- **Mutation:** move the notice behind the first interaction. Scenario must go red.

## C10 — Mocked inputs are labelled as mocked

- **Input:** the build as filmed, if Q1 resolves negative and openings are placed rather than detected.
- **Expected:** a visible "simulated opening" tag in the UI, and the same statement in code comments, README and video.
- **Scenario:** `c10-mock-labelled`
- **Mutation:** remove the tag. Scenario must go red.
- **Why:** SkyHangar declared its hard-coded snapshot openly and placed second. Undeclared mock data is the one unrecoverable submission error.

---

## Coverage statement (write this honestly, it goes in the README)

Not covered by automated tests — fill in as the build lands:

- Whether the tone is pleasant or alarming to a real person
- Real-size legibility on an actual SPECS display at arm's length
- Whether 20 ft "feels" right in a real compound, as opposed to a preview environment
- Anything requiring the camera: no real generator or opening was ever recognised; recognition is out of scope for the preview by the organisers' own guidance

Stating the uncovered set is what makes the covered set believable.
