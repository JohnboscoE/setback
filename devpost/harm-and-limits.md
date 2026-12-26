# Harm and limits — Setback

Worked through before architecture, because the answers constrain the product and not just the code.

## 1. Who is harmed by a wrong output, and how badly?

**Worst realistic case, in one sentence:** the Lens shows no violation, the user sets the generator there, and a household dies overnight from an opening the Lens never detected.

That is the most severe failure mode of anything in this hackathon's gallery, and it is asymmetric:

- A **false negative** — a missed opening, an unscanned wall, a mesh gap — can kill.
- A **false positive** — warning about an opening that is fine — is merely annoying.

So the Lens is deliberately biased toward over-warning, and **it must never affirm safety.** It reports violations it has found; it does not report that a spot is safe, because it cannot know that. Unscanned area is shown as unscanned, not as clear.

## 2. Whose consent do you need, and is it load-bearing?

None. The Lens names no real person, business or facility. Not load-bearing.

Constraint on the write-up: the published incidents used as evidence (Ogale/Eleme, Port Harcourt, the Nsukka lodge) are cited **by place and date only**. Victims' names appear in the source reporting and do not appear in this project, in the README, or in the video.

## 3. What must never be fabricated, and what is the honest fallback?

Never fabricated:

- the clearance distance (comes from the CPSC source retrieved in Q6, with its wording and retrieval date)
- the incident details
- the measured dB figure in C5
- the detection claim — if Q1 resolves negative, the Lens places mocked openings and says so, in the code, the UI, the README **and** the video

Fallback when a figure does not yet exist: a `⟦VERIFY⟧` slot, added to the freeze-check grep the same day it is written. Never a plausible number.

## 4. What is the product not allowed to do, and does it say so?

The Lens does **not**:

- measure carbon monoxide
- replace or substitute for a CO alarm
- certify that a placement is safe
- model wind, enclosure volume, engine condition or exhaust chemistry

It checks **geometry only** — where this machine sits relative to the building and the openings it has found, and whether the exhaust direction you set points toward that building. It uses 20 ft (6.1 m), the distance CPSC, NFPA and CDC publish. NIST advises 25 ft (7.6 m). Geometry is necessary and not sufficient: the same spot can be lethal with the wind the other way or the engine running rich.

This paragraph appears in the same words in the README, on the Lens's first screen (criterion C9) and in the Devpost submission text. Not paraphrased in each — the same words.

## 5. Who is the user, and what do they already know?

**One sentence:** someone about to set down or move a petrol generator at a home or small business during a power outage.

What they already know: that generator fumes are dangerous. Nobody in the source incidents was unaware of that.

What they do not know, and what the Lens exists for: that "outside, with ventilation" is not outside enough. CPSC's own guidance says never in homes, garages, crawlspaces, sheds **or similar areas, even with ventilation** — which is a statement about people reasoning correctly about airflow and still getting the geometry wrong. A passageway, a corridor, a parlour, a garage with the door open: all the same error.

This assumption goes on the first screen of the README.

## Consequences for the build

These are product decisions, not implementation details:

1. **No green zone. No "safe arc." No affirmative placement recommendation.** The earlier sketch had a safe arc on the ground; it is cut. → criterion C8.
   **Clarified 26 Dec 2026 (this previously contradicted `AGENTS.md`):** the 20 ft boundary **is always drawn**, as a thin measured line. A line showing where 20 feet falls is a *measurement*, not an approval, and drawing it only on violation would turn the Lens into an alarm rather than an instrument. What is never drawn is any fill, shading, colour or label on the clear side of that line. Violations are marked on top of the boundary, never by its presence or absence.
2. **Unscanned is visible.** Where the mesh has not resolved a surface, that region reads as unknown rather than as clear.
3. **The alarm line is first, not last.** The CO-alarm statement precedes the first placement interaction. → criterion C9.
4. **Mock labelling is a submission requirement, not a courtesy.** → criterion C10.
5. **The pitch is about a misjudgement, not about ignorance.** "People who knew it was dangerous still chose a corridor" is the honest problem statement and the stronger one.
