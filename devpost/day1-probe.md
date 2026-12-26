# Day-1 probe — Setback (Learn AR with SPECS, Round 3)

Every unknown that would change the design, settled **before** product code.
Write each answer back into `devpost/design-brief.md` the day it is resolved.

Target: all of Q1–Q7 answered in one session. No product code until Q1, Q2, Q3 and Q5 have answers. Step-by-step instructions are in [probe-runbook.md](probe-runbook.md).

| # | Question | Why it matters | How to resolve | Changes | Answer |
|---|---|---|---|---|---|
| Q1 | Does a World Mesh hit test return the semantic types `window` and `door` on SPECS 27, in Interactive Preview, on Lens Studio 5.25.x? | This is the Innovation ceiling. If yes, the Lens detects real hazard geometry and no competitor in the gallery does. If no, openings are mocked anchors like everyone else's recognition mock. | Throwaway scene: Camera + Device Tracking (World) + World Mesh. Fire hit tests across every surface in the preview environment and log the returned type enum. Cross-check the SPECS 27 docs — the semantic-type list found so far is tied to LiDAR and Spectacles (2021), so it is **unconfirmed** for this device. | Whether openings are detected or placed; the "detects real openings" claim in README and video; the Innovation score | |
| Q2 | Do the Interactive Preview environments actually contain wall openings (window/door geometry) to detect or anchor to? | If the simulated room has no openings there is nothing to detect and nothing to film. The whole demo depends on this. | Open each preview environment in turn, make the World Mesh material visible instead of occluder, and inspect for wall apertures. | Which environment the demo is filmed in; whether a custom scene is needed | |
| Q3 | Does a ~6 m (20 ft) envelope fit inside the preview environment at true scale? | If the environment is a small room, a true-scale envelope will not fit, and the demo either lies about scale or shows a compressed view that must be labelled. | Place a 6 m radius ring at true world scale in the chosen environment and measure against the environment's extents. | Whether the video shows true scale or a labelled scaled view — this is a **claim in the video**, not a cosmetic choice | |
| Q4 | Can spatial audio produce a measurable off-view level difference, with position and distance effects explicitly enabled? | The no-view audio channel is the Footlight lesson and the answer to a 32×37° field of view. Position and distance effects **default to off** on Spectacles, so "spatial audio enabled" is not enough. | Enable position and distance effects. Record right-minus-left and off-view vs centred levels. Earshot's published method is the reference. | Whether the tone is a real feature or a cosmetic beep; supplies the measured dB figure for the README | |
| Q5 | Can LEAF drive a single SIK interactable in 5.25.x preview, end to end, and report a pass and a fail? | LEAF only tests interactions built on SIK interactables. If this does not work, nothing in the build is testable and the verification story collapses. | Build one SIK interactable + one LEAF scenario that asserts a true result, then deliberately invert the assertion and confirm it goes red. | Whether any done-criterion is machine-checkable; the whole verification section | |
| Q6 | Is "at least 20 feet away from the house" current CPSC guidance, and is there a separate published figure for distance from **windows, doors and vents**? | The envelope radius and the opening test must both trace to a named public source. No number goes in the code that was not retrieved. | Read the current CPSC generator-safety page and the CPSC report *Fatal Incidents Associated with Non-Fire Carbon Monoxide Poisoning from Engine-Driven Generators and Other Engine-Driven Tools 2011–2021*. Record the exact wording and the retrieval date. | The envelope radius; the opening-violation rule; the defensibility of every assertion in `done-criteria.md` | **Answered and decided 26 Dec 2026.** A violation is **any building surface within 20 ft (6.1 m)**. CPSC says at least 20 ft from homes and buildings. NFPA says at least 20 ft (7 m) from doors, windows and vent openings, measured from the generator to the building. CDC says 20 ft from doors, windows and vents. An opening is part of the building, so one rule covers all three. CPSC, NFPA and NIST also require the **exhaust to point away**, which is now in the design. **NIST advises 25 ft**, so 20 ft is never called the strictest figure. [Q6 detail](#q6-detail) |
| Q7 | Does Lens Studio 5.25.x install, sign in to the developer platform, and run Interactive Preview at a usable frame rate on this Windows 11 machine — with the Preview panel large enough to screen-record? | Decides whether the build is viable at all on this hardware, and whether to fall back to 5.23.2. A large Preview panel costs frames (SkyHangar's own note), and the demo is a screen recording of that panel. | Install 5.25.x. Open a SPECS Base Template. Run Interactive Preview at recording size with the Inspector and Logger tabs closed. Watch frame rate and thermals over ~20 minutes. | Version pin; whether long CLAD sessions are survivable; whether the demo is recorded in short takes | **Partly answered: use the Windows 11 machine.** 5.25.x requires Windows 11 or macOS 12+, and so does the 5.23.2 fallback. The PC this repo was set up on misses the Windows and graphics requirements. Sign-in, frame rate and recording size are untested. [Q7 detail](#q7-detail) |
| Q8 | Has anyone shipped a generator or CO-placement Lens since 23 Dec 2026 — including in Round 3, which opened 22 Dec? | Prior art moves. Round 3 is live now. | **Method changed 26 Dec 2026.** The Round 3 gallery is *not published* — the page reads "The hackathon managers haven't published this gallery yet" and shows 461 participants. Round 3 prior art is therefore invisible until after the deadline. The only live signal is the `lens-studio` and `spectacles` GitHub topics plus repo search. Re-check during the freeze check. | Whether to differentiate harder or pivot | Partial — gallery unavailable by design; GitHub showed no generator/CO Lens as of 26 Dec 2026. Closest neighbours, both earlier: SiteSight and Aftermath. [Q8 detail](#q8-detail) |

## Decided — exhaust direction is in (26 Dec 2026)

CPSC, NFPA and NIST state the rule as distance **plus** exhaust direction. CDC's page gives distance only.

This matters beyond compliance: a tape measure already gives you 20 feet. What a tape measure cannot give you is every opening's position relative to the exhaust heading at once. Exhaust direction is the part of this problem that is genuinely AR-shaped, and leaving it out makes the Lens a radius check.

Cost: one more input (unit heading), one more marked state, one more criterion (C12). The user sets the heading; the Lens does not detect it.

## Hard rules while probing

- **Do not upgrade to Lens Studio 5.26.0.** It shipped 22 Dec 2026 with Playground, Windows Spectacles Preview Simulator support via WSL, and Interactive Preview changes for SPECS projects. The event's guidance targets 5.25, with 5.23.2 as the documented fallback. A Lens Studio project cannot be downgraded — it will not open in an older version.
- **Use World Mesh, not World Tracking Planes.** Planes render incorrectly in Lens Studio Editor Interactive Preview. That bug would wreck the demo recording.
- Pinch gesture simulation was removed from Interactive Preview some versions ago; a mouse click stands in for a pinch. Design and film for click-as-pinch.
- Any figure needed before it has been retrieved goes in as a marked slot — `⟦VERIFY⟧` — never as a plausible number, and the marker goes on the freeze-check grep the same day it is written.

## Answers in detail

Checked 26 Dec 2026. Q1–Q5 are still open.

### Q6 detail

| Source | Measured from | Wording |
|---|---|---|
| [CPSC release, 9 Oct 2026](https://www.cpsc.gov/Newsroom/News-Releases/2027/Hurricane-Isaias-Warning-Protect-Your-Family-from-CO-Poisoning-and-Other-Post-Storm-Dangers) | Homes and buildings | "Operate generators outdoors only, at least 20 feet from homes and buildings, with exhaust directed away from windows, doors and vents." |
| [CPSC release, 30 Jan 2026](https://www.cpsc.gov/Newsroom/News-Releases/2026/Winter-Storms-Arent-Over-CPSC-Warns-of-Deadly-Carbon-Monoxide-Risks-and-Fires-During-Power-Outages) | The house | "Operate portable generators outside only, at least 20 feet away from the house." |
| [CPSC Carbon Monoxide Information Center](https://www.cpsc.gov/Safety-Education/Safety-Education-Centers/Carbon-Monoxide-Information-Center) | Homes | "Use generators outside only, at least 20 feet away from homes with exhaust facing away." |
| [CPSC Safety Alert 5123, 2017 revision](https://www.cpsc.gov/s3fs-public/Portable_Generator_Safety_Alert_2017_5123.pdf) | Doors, windows, vents | "Keep them at least 20 feet from doors, windows, and vents that could allow CO to come indoors." |
| [CDC, updated 26 Oct 2026](https://www.cdc.gov/carbon-monoxide/about/index.html) | Windows, doors, vents | "Only use generators outside, more than 20 feet away from any windows, doors, and vents." |
| [NFPA tip sheet, 2022](https://ksfm.ky.gov/Documents/PPCGeneratorSafetyTips.pdf) (copy hosted by Kentucky's fire marshal) | The building | "at least 20 feet (7 metres) from all doors, windows, and vent openings. Measure the 20-foot (7 metre) distance from the generator to the building." Also: "The exhaust must be directed away from the building." |
| [NIST, updated 28 May 2026](https://www.nist.gov/social-media/generator-safety) | The home | "Put generators at least 7.6 m (25 feet) from your home and point the exhaust away from any open windows, doors and vents to keep CO from getting in." |

- **Radius:** 20 ft, which is 6.096 m, written as 6.1 m. CPSC, NFPA and CDC all use 20 ft. NIST uses 25 ft.
- **Why the building and not only openings:** a generator against a blank wall, with every opening more than 20 ft away, would show no violation. CPSC and NFPA wording rules that spot out. Measuring to the building covers both rules, because an opening is part of the building.
- **Decided 26 Dec 2026:** a violation is any part of the building within 20 ft, and openings inside that distance are marked as the specific hazard. C1, C2 and C11 in `done-criteria.md` follow this.
- **20 ft is not a guarantee:** [NIST modelled one house in 2009](https://www.nist.gov/news-events/news/2009/10/safer-emergencies-give-your-power-generator-some-space) and found that 15 ft from open windows was not far enough. It put the distance needed at "perhaps as much as 25 feet", depending on the house, the weather and the unit. This supports never affirming a spot.
- **The CPSC fatality report gives no clearance distance.** Its newest edition, [2012–2022](https://www.cpsc.gov/content/Fatal-Incidents-Associated-with-Non-Fire-Carbon-Monoxide-Poisoning-from-Engine-Driven-Generators-and-Other-Engine-Driven-Tools-2012%E2%80%932022) (July 2023), counts 28 deaths in 17 incidents where the generator was outside the home: "Usually, this involved placing the generator near an open window or vent." In 2 of those incidents (3 deaths) it was outside the home but still inside a building. Cite this edition rather than 2011–2021.
- **The June 2025 federal report** that recommends 25 ft is about stationary generators, according to search results; the report itself was not read. Don't cite it for portable ones. NIST is the source for 25 ft.
- **Citation for `harm-and-limits.md`:** the "similar areas, even with ventilation" guidance comes from Safety Alert 5123.

### Q7 detail

- **Requirements:** the release pages for [5.25.1](https://ar.snap.com/download/v5-25-1), [5.25.0](https://ar.snap.com/download/v5-25-0) and the fallback [5.23.2](https://ar.snap.com/download/v5-23-2) list the same minimum: Windows 11 (64-bit) or macOS 12+, 8 GB RAM, and Intel HD Graphics 5000, GeForce 760, Radeon HD 5570 or better. Falling back to 5.23.2 does not help an unsupported machine.
- **Machine:** Windows 11, settled 26 Dec 2026. The points below are about a different PC.
- **PC this repo was set up on:** it misses both the Windows and the graphics requirement. Lens Studio has not been installed or tried on it.
- **Mac option:** 5.25 runs on Apple silicon and is the last release that runs on Intel Macs.
- **Still untested:** sign-in, Interactive Preview frame rate and recording size.

### Q8 detail

- **Checked:** the GitHub topics `lens-studio` and `spectacles`, the READMEs GitHub search returned for repos created since 20 Dec 2026 that mention this event, and web search. None of those READMEs mentions portable generators or carbon monoxide.
- **Not visible yet:** the [Round 3 gallery](https://learn-specs.devpost.com/project-gallery) is not published, so other entries can't be seen until the organisers open it. Entries with no public repo or no README would also be missed.

Near neighbours, all from before 23 Dec:

| Project | What it does | How Setback is meant to differ |
|---|---|---|
| [SiteSight](https://github.com/TUSHARARORATA/sitesight-specs) (this event, Round 2) | Guides a site worker through inspecting a portable diesel generator, part by part. Its README cites CPSC's count of generator CO deaths. | SiteSight checks the machine. Setback checks where it goes. |
| [Aftermath](https://github.com/vkend/aftermath) (Meta hackathon, Nov 2026) | A phone coach that measures generator-to-door distance from a photo, checks it against CDC and NIST guidance, and never calls anything safe. | Aftermath gives a distance to one door at a time. Setback draws the whole boundary at real size and marks the openings inside it. |
| [BlindZone](https://github.com/mridulbansal4/Blindzone) (SPECS Lens, Dec 2026) | Paints a forklift driver's blind area on the floor at real size and chimes when you walk into it. | A different hazard, but the same idea of a floor zone plus sound. |

**For the pitch:** don't claim the first generator Lens, the first generator-distance checker or the first hazard zone on a floor. Nothing found so far shows generator clearance at real size on site with the openings marked in place.
