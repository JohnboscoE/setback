# Done criteria — Setback

Written **before** any product code, per the Round 1–2 lesson that "done" has to be something you can check.
One LEAF scenario per criterion, named after it. A criterion with no scenario is not done.

## Standing rules for every scenario

1. **No scenario sets the state it asserts on.** Every state change is produced by SIK input (click-as-pinch) or by moving the unit / head pose. A scenario that calls a handler directly, or writes `violationActive` itself, proves nothing.
2. **Every scenario must have been seen to fail.** For each criterion below there is a named mutation — break it on purpose, confirm the scenario goes red, restore. A test that has never failed is not a test.
3. **Asserts are on world-space values, not pixels.** Radius in metres, bearing in degrees, level in dB.
4. Scenario logs are committed to `devpost/leaf-results-<date>.txt`. The log is the evidence; the README claim is not.

---

## C1 — An opening inside the envelope is marked on the opening itself

- **Input:** unit placed at pose A; one opening present at bearing 30°, 2.1 m from the unit — inside the 6.1 m (20 ft) envelope.
- **Rule (Q6, decided 26 Dec 2026):** a violation is any building surface within 6.1 m of the unit. An opening is part of the building, so an opening inside the envelope is always a violation, and is additionally marked as the acute hazard. A wall with no opening is covered by C11.
- **Expected:** within 1 s, a marker exists and its transform is parented to the opening's surface — not to the camera, not to a screen-space panel.
- **Scenario:** `c1-opening-inside-envelope-marked`
- **Mutation:** parent the marker to the camera instead. Scenario must go red on the parent assertion.

## C2 — No building surface inside the envelope produces no marker and no tone

- **Input:** unit placed at pose B; nearest building surface, not only the nearest opening, outside the envelope radius; exhaust pointing away from the building.
- **Expected:** `violationActive == false`, zero markers, tone silent.
- **Scenario:** `c2-no-violation-silent`
- **Mutation:** invert the radius comparison. Scenario must go red.

## C3 — Moving the unit out of violation clears the state

- **Input:** start at pose A (violating), drive the unit to pose B (clear) through normal input.
- **Expected:** marker removed and tone stopped within 1 s of crossing the boundary; no stale marker left behind.
- **Scenario:** `c3-clears-on-move`
- **Mutation:** skip the teardown on state exit. Scenario must go red on the stale-marker assertion.

## C4 — The envelope renders at true world scale

- **Input:** envelope configured to 6.1 m (20 ft), per Q6.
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
- **Expected:** the Lens states it does not replace a CO alarm, does not measure CO, and uses 20 ft while NIST advises 25 ft, before the first placement interaction is reachable.
- **Scenario:** `c9-limits-shown-first`
- **Mutation:** move the notice behind the first interaction. Scenario must go red.

## C10 — Mocked inputs are labelled as mocked

- **Input:** the build as filmed, if Q1 resolves negative and openings are placed rather than detected.
- **Expected:** a visible "simulated opening" tag in the UI, and the same statement in code comments, README and video.
- **Scenario:** `c10-mock-labelled`
- **Mutation:** remove the tag. Scenario must go red.
- **Why:** SkyHangar declared its hard-coded snapshot openly and placed second. Undeclared mock data is the one unrecoverable submission error.

## C11 — A blank wall inside the envelope is a violation

- **Input:** unit placed 2.1 m from a wall with no opening inside the envelope.
- **Expected:** `violationActive == true` within 1 s, the nearest part of the wall is marked, the tone comes from that point, and no opening marker exists.
- **Scenario:** `c11-blank-wall-violates`
- **Mutation:** measure to openings only. Scenario must go red.
- **Why:** CPSC and NFPA measure to the building. Checking openings alone would stay silent here.

## C12 — An exhaust that points toward the building is flagged

- **Input:** unit at pose B, outside the envelope; turn it through normal input until the exhaust points at the building, then turn it away.
- **Expected:** the exhaust line is flagged within 1 s of the angle to the nearest building surface reaching 90° or less, and the flag clears within 1 s of turning away. Turned away, it shows nothing affirmative (C8 still holds).
- **Scenario:** `c12-exhaust-toward-building`
- **Mutation:** ignore the heading and always treat the exhaust as pointing away. Scenario must go red.
- **Note:** the user sets the exhaust direction; the Lens does not detect it, and the UI says so.

---

## Coverage statement (write this honestly, it goes in the README)

Not covered by automated tests — fill in as the build lands:

- Whether the tone is pleasant or alarming to a real person
- Real-size legibility on an actual SPECS display at arm's length
- Whether the user set the exhaust direction to match the real machine
- Whether 20 ft "feels" right in a real compound, as opposed to a preview environment
- Anything requiring the camera: no real generator or opening was ever recognised; recognition is out of scope for the preview by the organisers' own guidance

Stating the uncovered set is what makes the covered set believable.
