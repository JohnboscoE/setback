# AGENTS.md — Setback, a generator placement Lens (SPECS)

Instructions for coding agents working on this repo. Read this file first, then `devpost/design-brief.md` (written by the `plan-lens` skill — the source of truth for design and decisions), then `devpost/harm-and-limits.md`, `devpost/done-criteria.md` and `devpost/day1-probe.md`.

If anything in this file conflicts with a suggestion you are about to make, this file wins. Ask John rather than deciding.

## What this project is

**Setback** is a Lens for Snap SPECS that checks **where a petrol generator is about to be placed** relative to the building beside it. It draws the 20 ft clearance envelope at real size on the ground and up the wall, marks any part of the building that falls inside it, with windows, doors and vents marked as the acute hazard, and flags an exhaust that points toward the building. It raises a tone as the building enters the envelope, so the warning survives a 32×37° field of view.

- Hackathon: **Learn AR with SPECS, Round 3** (Devpost × Snap)
- Deadline: **25 Jan 2027, 5:00 pm EST**. Target submission: **18 Jan 2027**, leaving a week of edit margin.
- Judged on **Design, Innovation/Idea, Presentation** only. There is no Technical Implementation criterion in this round. Engineering beyond "it works and the tests are honest" earns nothing.
- Judges do not clone or run the repo. The demo video is the only proof the Lens works. The repo is read, not executed.

## Current state

| Path | State |
|---|---|
| `AGENTS.md` | Done |
| `devpost/day1-probe.md` | Q6 answered, Q7 and Q8 partly answered, **Q1–Q5 open** |
| `devpost/probe-runbook.md` | Written. Scripts type-checked and simulated, **not yet run in Lens Studio** |
| `devpost/done-criteria.md` | Written, no scenarios implemented |
| `devpost/harm-and-limits.md` | Done |
| `devpost/design-brief.md` | Not started — `plan-lens` writes it |
| Lens Studio project | Not started |
| LEAF scenarios | Not started |
| Demo video | Not started |

## Environment

- **Windows 11**, Git Bash or WSL. This is settled — do not ask again. Confirm only that audio output works, since criterion C5 is a measured sound test and cannot be run on a machine with no sound device.
- **Lens Studio 5.25.x — pinned.** Do not upgrade. 5.26.0 shipped 22 Dec 2026 and changes Interactive Preview behaviour for SPECS projects. A Lens Studio project cannot be downgraded; a newer project will not open in an older version. Documented fallback if 5.25.x cannot sign in to the developer platform: **5.23.2**.
- Node.js and Git on PATH. Lens Studio MCP server connected. CLAD plugin installed. Skill pack: `npx skills add challengepost/learn-specs --all -y`.
- LEAF installs as a single `Leaf` package from the Asset Library.
- TypeScript. Spectacles Interaction Kit (SIK) and SPECS UI Kit for all interactive elements.
- Tests: LEAF scenarios run from the LEAF panel in Interactive Preview. Logs are written to `devpost/leaf-results-<date>.txt` and committed.
- No network calls at runtime. No API keys. No `.env`. If a design step seems to need a backend, stop and ask.

## Task order

No product code until **Q1, Q2, Q3 and Q5** of `devpost/day1-probe.md` have written answers.

1. **Run the day-1 probe.** Answer each question in the table, commit each answer the day it lands, and write it back into the design brief.
2. **Run `plan-lens`.** Feed it the decided build plus `harm-and-limits.md` and `done-criteria.md` so the brief it writes agrees with them. Commit `devpost/design-brief.md`.
3. **Scene and envelope.** World Mesh, Device Tracking (World), envelope at the radius resolved by Q6.
4. **Openings.** Detected via semantic hit test if Q1 resolved positive; otherwise placed and labelled as simulated.
5. **One criterion at a time**, in order C1, C2, C3, C11, C12, then C4 → C10. For each: implement, write its LEAF scenario, run the named mutation, confirm red, restore, commit.
6. **Audio.** Enable position and distance effects explicitly, then measure C5 and record the figure.
7. **Design pass** against the field-of-view constraints. Dated, and never cut — see below.
8. **Record the demo** against the working build, early enough to re-shoot.
9. **Package**: README, Devpost description, submission form answers.
10. **Freeze check** before the deadline, while a fix is still legal.

## Hard rules

1. **Never invent a number.** No clearance distance, dB figure, measurement, incident detail or citation that has not been retrieved from a named source. Where a figure is needed before it exists, leave `⟦VERIFY⟧` plus the method for getting it, and add the marker to the freeze-checklist grep the same day. Never a plausible placeholder.
2. **The Lens never affirms safety.** No green zone, no "safe", no tick, no affirmative placement recommendation, in any state. Absence of a detected violation is shown as absence, never as approval. Unscanned surface reads as unknown, not clear. If a change you are about to make adds a reassuring state, do not make it — this rule exists because a wrong green badge can kill a household. See `harm-and-limits.md`.
   **The 20 ft boundary is always drawn**, as a thin measured line — it is a measurement, not an approval. Never fill, shade, colour or label the clear side of it. Violations are marked on top of the boundary, never signalled by whether the boundary appears.
   **Violation rule (Q6, decided 26 Dec 2026):** any building surface within 6.1 m (20 ft) of the unit. CPSC and NFPA both measure to the building. An opening is part of the building, so the opening distances from CPSC, NFPA and CDC are covered too. Openings inside the envelope are additionally marked as the acute hazard.
   **Exhaust direction (decided 26 Dec 2026):** the user sets which way the exhaust points; the Lens does not detect it. It is flagged when the angle between the exhaust heading and the direction to the nearest building surface is 90° or less, which is the plain meaning of "not pointed away". Do not add a narrower angle: no source gives one. An exhaust that points away gets no mark and no praise.
   **20 ft is not the strictest figure.** NIST advises 25 ft (7.6 m) from the home. Never call 20 ft the strictest or the safe distance; the limits line in C9 names both.
   **Expect most real compounds to fail this test everywhere.** That is a true result, not a bug, and the Lens must not soften it. But the demo environment chosen in Q2/Q3 must contain a placement that clears the boundary, or the video has nothing to show but red.
3. **No scenario sets the state it asserts on.** Every state change in a LEAF scenario comes from SIK input (click stands in for pinch in Interactive Preview) or from moving the unit or head pose. A scenario that calls a handler directly or writes `violationActive` itself proves nothing.
4. **Every scenario must have been seen to fail.** For each criterion, run its named mutation, confirm the scenario goes red, then restore. A test that has never failed is not a test. CLAD loops until tests pass, which means a suite it also wrote will converge on green — the mutation step is the only defence.
5. **Label anything mocked**, in code, UI, README and video, in the same words. Mocked camera recognition and placed openings are expected and allowed; undeclared mock data presented as live is the one unrecoverable submission error.
6. **No preachy copy.** This is an instrument, not a safety poster. No "always", "never", "remember to", no red-alert aesthetic, no siren. The tone rises because an opening entered the envelope; that is a reading, not an alarm. Beyond the required limits line in C9, the Lens contains no advice text.
7. **Use World Mesh, not World Tracking Planes.** Planes render incorrectly in Lens Studio Editor Interactive Preview and would wreck the demo recording.
8. **Keep the geometry pure.** Envelope and bearing maths live in their own module taking plain values, unit-tested independently of the scene.
9. **Don't overclaim.** Claim only what a committed LEAF log or a recorded preview session shows. "Verified in Lens Studio preview, not on device" is the honest formula; nothing implies hardware validation.
10. **Commit small and often.** Judges see the history, and this round scores only work done in the submission period (opened 22 Dec 2026). The planning docs were committed before the first line of Lens code — keep that ordering visible.
11. **Scope, deliberately ruled out:** CO concentration modelling, wind, enclosure volume, engine condition, any network call, any backend, any user accounts, multi-room mapping, publishing to a device.

## Cut order if behind

Cut in this order: **C7 chevron → C6 ground-line glance test → second opening support → C10 if nothing is mocked.**

**Never cut**, because the rubric is Design / Innovation / Presentation with no Technical Implementation:

- One real end-to-end path: place the unit, an opening violates, the marker and tone fire, moving clears it.
- The dated **design pass** against the field-of-view constraints. On a design-weighted rubric, cutting this costs more than cutting a feature.
- The **recorded demo** itself, with time left to re-shoot.
- `devpost/` planning docs in the repo root.
- The mutation runs on whichever criteria ship.

## Definition of done

- Fresh clone opens in Lens Studio 5.25.x and the Lens runs in Interactive Preview with no manual repair.
- The one real result exists: an opening inside the envelope is marked on its own surface, with a tone that is measurably stronger off-view than centred, and both clear when the unit moves out.
- Every shipped criterion has a LEAF scenario and a recorded mutation run, with logs committed.
- Demo video under 2 minutes, public on YouTube, showing the Lens working in the Lens Studio preview.
- README states: what it does, who it is for, what it does not do (same words as the Lens and the submission), what is mocked, what is not covered by automated tests.
- No `⟦VERIFY⟧` marker remains anywhere in the repo, README, submission text or video script.
- Repo public on GitHub, or private and shared with both Devpost reviewer addresses before the deadline.
