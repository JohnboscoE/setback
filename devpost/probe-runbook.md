# Probe runbook: Q1–Q5 and Q7

Everything to do on the day a machine that can run Lens Studio is available. The questions and why they matter are in [day1-probe.md](day1-probe.md).

**Status of the scripts:** written against Snap's published API reference, type-checked, and run in a simulated street on 26 Dec 2026. They have **not** been run in Lens Studio. If one fails there, trust Lens Studio and fix the script.

## Order

| Step | Answers | If time runs out |
|---|---|---|
| [Before the day](#before-the-day) | – | – |
| [1. Install and open the preview](#1-install-and-open-the-preview) | Q7, first half | Nothing else can start without it |
| [2. Walk the rooms](#2-walk-the-rooms) | Q1, Q2, Q3 | Must do: these unlock the build |
| [3. One LEAF test, seen to fail](#3-one-leaf-test-seen-to-fail) | Q5 | Must do: this unlocks the build |
| [4. Measure the tone](#4-measure-the-tone) | Q4 | Can wait |
| [5. Record for 20 minutes](#5-record-for-20-minutes) | Q7, second half | Can wait, but do it before booking a recording day |
| [6. Pack up](#6-pack-up) | – | Always do |

## Rules for the day

- **Save the project outside this repo**, for example in `Documents/setback-probe`. Lens Studio [writes its own `AGENTS.md` and `CLAUDE.md`](https://docs.lensstudio.com/build-with-ai/clad/guides/custom-prompt-for-mcp) into the project folder, and this repo already has an `AGENTS.md`.
- **Nothing here is product code.** Delete the probe project once the answers are in.
- **Nothing is drawn from World Tracking Planes** (rule 7 in `AGENTS.md`). The room script only reads their labels.
- **An error or an empty log is not a "no".** Each step says what counts as an answer.
- Menu names can differ slightly between versions. Use the search box in the + menus.

## Before the day

None of this needs Lens Studio.

- [ ] Create a SPECS account and check you can sign in. Snap's [setup page](https://docs.lensstudio.com/get-started/set-up/set-up-lens-studio-for-specs) covers it.
- [ ] Line up a machine with 64-bit Windows 11 or macOS 12+, 8 GB RAM, and Intel HD Graphics 5000, GeForce GTX 760, Radeon HD 5570 or better.
- [ ] Download [Lens Studio 5.25.2](https://ar.snap.com/download/v5-25-2). Not 5.26: projects can't be moved back down.
- [ ] Copy the [scripts](#scripts) out of this file into a folder you can carry.
- [ ] Run `python levels.py make`. It writes `probe-tone.wav` and `stereo-check.wav`.
- [ ] Get [OBS](https://obsproject.com) for the machine, and [ffmpeg](https://ffmpeg.org/download.html) for your own PC.

**If the machine is rented and used over remote desktop,** it may have no sound output. Do step 4 on a borrowed machine if so.

## 1. Install and open the preview

1. Install 5.25.2 and sign in.
2. On the Home screen, set **I'm Building For** to **SPECS**, then open **Base Template**.
3. **File > Save As**, outside this repo.
4. In the Preview toolbar, open the glasses icon and choose **SPECS 27**.
5. Open the environment menu and choose **Sunlit Outdoor** under **Interactive Previews**.
6. Walk with WASD, look by dragging with the right mouse button, and click in place of a pinch.

**Stop here if** it won't install, sign in or show the room. Try [5.23.2](https://ar.snap.com/download/v5-23-2) with a new project. If that fails too, the answer to Q7 is no for this machine.

On 5.23.2, change `InteractionKit.lspkg` to `SpectaclesInteractionKit.lspkg` in `ProbeTap.ts`.

**Write down:** exact version, operating system, sign-in worked or not.

## 2. Walk the rooms

One script answers Q1, Q2 and Q3 at the same time.

### Set up

1. Asset Browser: **+ > World Mesh**.
2. Scene Hierarchy: **+ > World Mesh**. Give it a plain visible material, not an occluder, so you can see the mesh.
3. Import `ProbeRoom.ts` (Asset Browser: **+ > Import Asset**) and drag it onto the **Camera** object, which must also have Device Tracking set to World.
4. Set the script's **World Mesh** to the object from step 2, and **Ring Material** to any unlit material.
5. Open the Logger and search for `PROBE`.

### In each room

Start with **Sunlit Outdoor**. [Another project's capture](https://github.com/iAnmolAgarwal/tether) of it shows a building front with a double door and tall windows, which is what this Lens needs.

1. Select **Reset**, then walk slowly along the walls and look at every window and door. The mesh starts empty and grows as you look around.
2. Wait for `below me: Floor`. That line proves labels are working.
3. Stand about 2 m from each window and door you can see, and wait for two more log lines (one scan every 5 seconds).
4. Find one spot with an opening inside the ring, and one spot with every wall outside it. Take spot B's distance from `level rays: nearest`, and spot A's from a `PROBE FOUND` line, or from the ring if nothing is labelled. The ring's radius is 20 ft, and it follows you.
5. Take a screenshot at each spot and fill in the row.

| Room | Openings you can see | Do they show as gaps or shapes in the mesh? | Mesh labels logged | Plane labels logged | Nearest opening at spot A (m) | Nearest surface at spot B (cm) |
|---|---|---|---|---|---|---|
| Sunlit Outdoor | | | | | | |
| Evening Outdoor | | | | | | |
| Sunlit Room | | | | | | |
| Evening Room | | | | | | |
| Colorful Home | | | | | | |
| Plane | | | | | | |

### What the log means for Q1

| Log | Answer |
|---|---|
| `PROBE FOUND mesh Window` or `mesh Door`, at the position of a real opening | **Yes, in the preview.** See the limit below. |
| Only `plane Window` or `plane Door` | **No for World Mesh.** Labels exist, but only on planes, which rule 7 excludes. John decides whether reading labels without drawing planes is acceptable. |
| `below me: Floor`, openings clearly visible, and no window or door label in any room | **No.** Openings are placed by hand and labelled as simulated. |
| `THE FLOOR HAS NO LABEL` or `NO FLOOR HIT` | **Not an answer.** Keep walking, then check the setup. |

A label only counts if it sits on a real opening. Walk to the logged position and look.

Also check that the building front logs `mesh Wall`. The 20 ft test measures to the building, so it still works if Q1 is no, but it has to tell a wall from the ground and other objects.

**The limit:** Snap's [World Mesh page](https://docs.lensstudio.com/develop/capabilities/ar/world/world-mesh-and-depth-texture) ties window and door labels to devices with LiDAR, but also says "In Lens Studio, classification data is always provided." So a yes in the preview is not a yes on the glasses, and any "detects real openings" claim has to say "in the Lens Studio preview".

### What the log means for Q3

- **It fits** if some room has both spots: an opening within 609.6 cm at spot A, and nothing within 609.6 cm at spot B. C1 to C3 need both. C11 also needs a stretch of wall with no opening within 609.6 cm.
- **It doesn't fit** if every room is smaller than that. The video then has to show a labelled scaled view, or a different room.
- **`hit nothing` means unknown, not clear.** On SPECS the mesh comes from depth [about 0.5 m to 5 m away](https://docs.lensstudio.com/develop/foundation/physics/physics-component), which is less than the 6.1 m radius. The Lens can't see the whole envelope from one standing point, so look at walls from closer before trusting spot B.

### If no room has usable openings

1. Try **+ Import Scene From Lens Folder** in the environment menu. [GalleryGhost](https://github.com/blushingchives/galleryghost) used it with a folder containing `scene.scn`. Snap's docs don't describe it.
2. Otherwise build a wall with openings at real size in **Plane**, and label it as simulated everywhere (rule 5).

## 3. One LEAF test, seen to fail

### Set up

1. Turn off the ProbeRoom script.
2. Asset Library: search for **Leaf**, install 4.0.0 or later, and select **Trust and Load**.
3. Add a box about 100 cm in front of the camera and name it `ProbeButton`. Give it a **Physics Collider** that fits the box, an **Interactable**, and `ProbeTap.ts`.
4. Add a Text object (Scene Hierarchy: **+ > Text**), name it `ProbeLabel`, and type `Waiting` in it. Set it as the **Label** on ProbeTap.
5. Import `ProbeTapScenario.ts` and `LeafIndex.ts` into the same folder. Put `LeafIndex.ts` on an empty object. Don't add the scenario to the scene.
6. Keep exactly one InteractionKit prefab. The Base Template already has it.

Click the box once by hand. The text should change to `Tapped`. If it doesn't, fix that first.

### Run it four times

For each run: **Reset**, then in the LEAF panel **New Session**, **+**, choose `q5-tap`, run. Search the Logger for `q5-tap`.

| Run | Change first | Must show |
|---|---|---|
| 1 | Nothing | `PASSED: q5-tap` |
| 2 | In `ProbeTapScenario.ts`, change the last `"Tapped"` to `"Not tapped"` | `FAILED: q5-tap` |
| 3 | Undo that. In `ProbeTap.ts`, delete the line that sets `"Tapped"` | `FAILED: q5-tap` |
| 4 | Undo that | `PASSED: q5-tap` |

Run 2 is what Q5 asks for. Run 3 matters more: it shows LEAF notices a broken button, not just a broken test.

**The answer is yes** only with pass, fail, fail, pass. With anything else, no criterion can be called machine-checked yet.

## 4. Measure the tone

### Set up

1. Turn off ProbeRoom. Import `probe-tone.wav`.
2. Add an empty object with an **Audio** component. Set its Audio Track to `probe-tone`, and add `ProbeTone.ts` with **Camera** set to the Camera object.
3. Give the Camera object an **Audio Listener**. There must be exactly one in the scene.
4. Check the preview isn't muted.
5. Set up OBS to record the computer's sound. On macOS 13+, OBS 30 or later has a [macOS Audio Capture source](https://obsproject.com/kb/macos-desktop-audio-capture-guide). Don't rely on the preview's own recorder: [one SPECS project](https://github.com/StephenSook/case-light) notes that it may not capture Lens audio.

### Prove the recorder first

A recorder that mixes left and right would look exactly like "spatial audio does nothing".

1. Record `stereo-check.wav` playing in any media player.
2. Convert it: `ffmpeg -i check.mkv -vn -ac 2 -c:a pcm_s16le check.wav`
3. Run `python levels.py check check.wav`. Carry on only if it says `OK`.

### Record and measure

1. Start OBS, then **Reset** the preview. Don't touch the camera.
2. Wait for `PROBE TONE 10/10` in the Logger, then 5 more seconds, and stop.
3. Convert the recording the same way, then run `python levels.py measure tone.wav`.

The script plays the tone in front, right, behind and left at 3 m, then in front at 6 m. It does that once with the position and distance effects on, and once with them off for comparison.

| Result with effects on | Answer to Q4 |
|---|---|
| Right and left differ, **and** the total is higher off-view than in front | **Yes.** Record the figures. |
| Right and left differ, but the total stays about the same | **Direction only.** The Lens has to raise the volume itself when the opening is off-view, or C5 can't be met. |
| Same numbers as with effects off | **No, not in the preview.** The tone can't be claimed as a directional warning. |
| `DON'T USE THESE` | **Not an answer.** Record again. |

- **Check the "behind" row.** If it matches "front", the sound alone can't tell the user the opening is behind them.
- **No sound at all at 3 m?** The maximum distance [defaults to 100 cm](https://docs.lensstudio.com/api/lens-scripting/DistanceEffect), and beyond it nothing is heard. The script sets 1500. The real Lens must set it too.
- **"Earshot's published method"** in Q4: no published copy was found on 26 Dec 2026, so this method stands in for it.

## 5. Record for 20 minutes

1. Turn off the other probe scripts. Add a Text object as a child of the Camera, about 150 cm in front, and set it as the **Readout** on `ProbeFps.ts`.
2. Make the Preview panel the size you want in the video. Close the Inspector and Logger tabs.
3. Record the panel in OBS at the resolution you'll use for the demo.
4. Walk around Sunlit Outdoor for 20 minutes.

| Minute | Average fps | Worst frame (ms) | Fans or heat |
|---|---|---|---|
| 1 | | | |
| 10 | | | |
| 20 | | | |

Then watch the recording back. **It's usable** if you'd be happy with that footage in the demo. If the frame rate drops over the 20 minutes, plan to film in short takes.

This says nothing about heat or speed on the glasses.

## 6. Pack up

- [ ] Copy the Logger text for each step, the screenshots, `tone.wav` and the `levels.py` output to your own PC. **Open them there** before you leave the machine.
- [ ] Remove names, emails and folder paths from the logs. This repo is public.
- [ ] Put them in `devpost/probe/`. Keep the 20-minute video out of the repo.
- [ ] Don't commit the Lens Studio project. Its `.mcp.json` can hold an access token.
- [ ] Sign out of Lens Studio and OBS. Delete a rented machine, because most keep billing until deleted.
- [ ] Fill in the answers below, paste them into `day1-probe.md`, and commit the same day from your own PC.

## Answers to paste

Replace every `___`. Leave a question open rather than guess.

- **Q1:** ___ (yes, in the preview / no / planes only). Lens Studio ___, room ___. Labels logged at real openings: ___. Not tested on glasses.
- **Q2:** ___ (yes / no). Best room: ___, with ___ windows and ___ doors visible in the mesh.
- **Q3:** ___ (yes / no). In ___, nearest opening ___ m at spot A and nearest surface ___ cm at spot B. The video shows ___ (true scale / a labelled scaled view).
- **Q4:** ___ (yes / direction only / no). Effects on: right minus left ___ dB on the right and ___ dB on the left; off-view minus front ___ dB. Effects off: ___ dB and ___ dB.
- **Q5:** ___ (yes / no). Runs 1 to 4: ___, ___, ___, ___. LEAF version ___.
- **Q7:** ___ (yes / no). Version ___ on ___. ___ fps at minute 1 and ___ at minute 20, recording at ___.

These need John's decision if they come up: planes-only labels (Q1), a scaled view (Q3), and a tone that needs its own volume rise (Q4).

## Scripts

Seven files. Each box opens to the full text.

<details>
<summary><code>ProbeRoom.ts</code>: Q1, Q2, Q3</summary>

```ts
// THROWAWAY PROBE for Q1, Q2 and Q3. Not product code. Goes on the Camera object.
// Every 5 seconds it fires rays from the camera and logs what they hit.
const RING_CM = 609.6 // 20 ft, from Q6
const REACH_CM = 3000
const RING_STEPS = 128
const LABELS = ["None", "Wall", "Floor", "Ceiling", "Table", "Seat", "Window", "Door"]

function labelOf(kind: any, value: number): string {
  return LABELS.find((name) => kind[name] === value) ?? "unknown " + value
}

@component
export class ProbeRoom extends BaseScriptComponent {
  @input worldMesh: RenderMeshVisual
  @input ringMaterial: Material

  private provider: WorldRenderObjectProvider
  private ring: SceneObject
  private wait = 0
  private scans = 0
  private seen: Record<string, number> = {}
  private printed: Record<string, number> = {}

  onAwake() {
    const tracking = this.getSceneObject().getComponent("Component.DeviceTracking") as DeviceTracking
    const options = tracking.worldOptions
    options.enableWorldMeshesTracking = true
    options.enableWorldMeshesClassificationTracking = true
    // Off by default. Without it every mesh label can read None, which looks like a "no".
    this.provider = this.worldMesh.mesh.control as WorldRenderObjectProvider
    this.provider.meshClassificationFormat = MeshClassificationFormat.PerVertexFast
    try {
      options.nativePlaneTrackingType = NativePlaneTrackingType.Both
      options.enablePlaneClassification = true
    } catch (e) {
      print("PROBE planes unavailable: " + e)
    }
    this.ring = this.buildRing()
    this.createEvent("UpdateEvent").bind(() => {
      this.wait += getDeltaTime()
      if (this.wait < 5) return
      this.wait = 0
      this.scan()
    })
  }

  private scan() {
    this.scans++
    this.printed = {}
    const eye = this.getTransform().getWorldPosition()
    const faces = this.provider.faceCount
    const floor = WorldRaycast.raycastWorldMesh(eye, eye.add(new vec3(0, -REACH_CM, 0)))[0]
    if (!floor) {
      print(`PROBE ${this.scans} | faces ${faces} | NO FLOOR HIT, nothing counted. Walk and look down.`)
      return
    }
    this.ring.getTransform().setWorldPosition(floor.position)
    this.ring.enabled = true

    let nearest = REACH_CM
    let within = 0
    let beyond = 0
    let unknown = 0
    for (let pitch = -30; pitch <= 30; pitch += 10) {
      for (let yaw = 0; yaw < 360; yaw += 6) {
        const p = (pitch * Math.PI) / 180
        const y = (yaw * Math.PI) / 180
        const way = new vec3(Math.cos(p) * Math.sin(y), Math.sin(p), -Math.cos(p) * Math.cos(y))
        const end = eye.add(way.uniformScale(REACH_CM))
        const hit = WorldRaycast.raycastWorldMesh(eye, end)[0]
        if (hit) this.count("mesh", labelOf(TrackedMeshFaceClassification, hit.classification), hit.position, eye)
        this.countPlane(eye, end)
        if (pitch !== 0) continue
        if (!hit) {
          unknown++
          continue
        }
        const distance = hit.position.distance(eye)
        nearest = Math.min(nearest, distance)
        if (distance <= RING_CM) within++
        else beyond++
      }
    }
    const floorLabel = labelOf(TrackedMeshFaceClassification, floor.classification)
    print(`PROBE ${this.scans} | faces ${faces} | below me: ${floorLabel}, ${floor.position.distance(eye).toFixed(0)} cm`)
    if (floorLabel === "None") print(`PROBE ${this.scans} | THE FLOOR HAS NO LABEL: don't record a "no" for windows and doors`)
    print(`PROBE ${this.scans} | level rays: nearest ${nearest.toFixed(0)} cm, ${within} within 20 ft, ${beyond} beyond, ${unknown} hit nothing`)
    print(`PROBE ${this.scans} | ray hits so far: ${JSON.stringify(this.seen)}`)
  }

  private countPlane(eye: vec3, end: vec3) {
    try {
      const hit = WorldRaycast.raycastPlanes(eye, end)[0]
      if (hit) this.count("plane", labelOf(TrackedPlaneClassification, hit.plane.classification), hit.position, eye)
    } catch (e) {
      this.seen["plane errors"] = (this.seen["plane errors"] ?? 0) + 1
    }
  }

  private count(source: string, label: string, at: vec3, eye: vec3) {
    const key = source + " " + label
    this.seen[key] = (this.seen[key] ?? 0) + 1
    if (label !== "Window" && label !== "Door") return
    this.printed[key] = (this.printed[key] ?? 0) + 1
    if (this.printed[key] <= 5) {
      print(`PROBE FOUND ${key} at x ${at.x.toFixed(0)}, y ${at.y.toFixed(0)}, z ${at.z.toFixed(0)}, ${(at.distance(eye) / 100).toFixed(1)} m away`)
    }
  }

  private buildRing(): SceneObject {
    const builder = new MeshBuilder([
      { name: "position", components: 3 },
      { name: "normal", components: 3 },
      { name: "texture0", components: 2 },
    ])
    builder.topology = MeshTopology.Triangles
    builder.indexType = MeshIndexType.UInt16
    for (let i = 0; i <= RING_STEPS; i++) {
      const a = (i / RING_STEPS) * 2 * Math.PI
      const x = Math.sin(a) * RING_CM
      const z = Math.cos(a) * RING_CM
      builder.appendVerticesInterleaved([x, 0, z, 0, 1, 0, 0, 0, x, 15, z, 0, 1, 0, 0, 1])
    }
    for (let i = 0; i < RING_STEPS * 2; i += 2) {
      builder.appendIndices([i, i + 1, i + 2, i + 2, i + 1, i + 3, i, i + 2, i + 1, i + 2, i + 3, i + 1])
    }
    builder.updateMesh()
    const ring = global.scene.createSceneObject("ProbeRing20ft")
    const visual = ring.createComponent("Component.RenderMeshVisual") as RenderMeshVisual
    visual.mesh = builder.getMesh()
    visual.mainMaterial = this.ringMaterial
    ring.enabled = false
    return ring
  }
}
```

</details>

<details>
<summary><code>ProbeTap.ts</code>: Q5, the button</summary>

```ts
// THROWAWAY PROBE for Q5. Not product code. Goes on the box named ProbeButton.
import { Interactable } from "InteractionKit.lspkg/Components/Interaction/Interactable/Interactable"

@component
export class ProbeTap extends BaseScriptComponent {
  @input label: Text

  onAwake() {
    this.createEvent("OnStartEvent").bind(() => {
      const button = this.getSceneObject().getComponent(Interactable.getTypeName()) as Interactable
      button.onTriggerEnd.add(() => {
        this.label.text = "Tapped"
      })
    })
  }
}
```

</details>

<details>
<summary><code>ProbeTapScenario.ts</code>: Q5, the test</summary>

```ts
// THROWAWAY PROBE for Q5. Not product code. Do not add this one to the scene: LEAF creates it.
import { Scenario } from "Leaf.lspkg/Scenarios/scenario/Scenario"
import { DefaultLeafInteractor } from "Leaf.lspkg/Interactors/interactor/DefaultLeafInteractor"
import { findInteractableByName } from "Leaf.lspkg/Interactors/InteractableUtils"
import { findSceneObjectByName, sleep } from "Leaf.lspkg/Utils/common/Utils"
import { expect } from "Leaf.lspkg/Utils/common/Expect"

@component
export class ProbeTapScenario extends Scenario {
  async run(): Promise<void> {
    const label = findSceneObjectByName("ProbeLabel").getComponent("Text") as Text
    expect(label.text).toBe("Waiting")
    await new DefaultLeafInteractor().trigger(findInteractableByName("ProbeButton"))
    await sleep(500)
    expect(label.text).toBe("Tapped")
  }
}
```

</details>

<details>
<summary><code>LeafIndex.ts</code>: Q5, the list LEAF reads</summary>

```ts
// THROWAWAY PROBE for Q5. Not product code. Goes on an empty object named LeafIndex.
import { scenariosIndex } from "Leaf.lspkg/Scenarios/decorator/ScenarioIndexDecorator"
import { ScenarioMetadata } from "Leaf.lspkg/Scenarios/scenario/ScenarioMetadata"
import { ProbeTapScenario } from "./ProbeTapScenario"

@component
export class LeafIndex extends BaseScriptComponent {
  @scenariosIndex
  static scenariosIndex: ScenarioMetadata[] = [{ id: "q5-tap", typename: ProbeTapScenario.getTypeName() }]
}
```

</details>

<details>
<summary><code>ProbeTone.ts</code>: Q4, plays the tone</summary>

```ts
// THROWAWAY PROBE for Q4. Not product code. Goes on an object with an Audio component.
// Plays 10 steps, 4 s of tone and 1 s of silence each: 5 with the effects on, then the same 5 with them off.
const PLACES: [string, number, number][] = [
  ["front", 0, 300],
  ["right", 90, 300],
  ["behind", 180, 300],
  ["left", 270, 300],
  ["front far", 0, 600],
]

@component
export class ProbeTone extends BaseScriptComponent {
  @input camera: SceneObject

  private audio: AudioComponent
  private clock = -3 // three seconds of silence first
  private step = -1

  onAwake() {
    this.createEvent("OnStartEvent").bind(() => {
      this.audio = this.getSceneObject().getComponent("Component.AudioComponent") as AudioComponent
      this.audio.spatialAudio.enabled = true
      this.audio.spatialAudio.distanceEffect.minDistance = 100
      this.audio.spatialAudio.distanceEffect.maxDistance = 1500 // the default is 100 cm: silence at 3 m
      this.audio.volume = 0
      this.audio.play(-1)
      this.createEvent("UpdateEvent").bind(() => this.tick())
    })
  }

  private tick() {
    this.clock += getDeltaTime()
    const step = Math.floor(this.clock / 5)
    if (this.clock < 0 || step >= PLACES.length * 2) {
      this.audio.volume = 0
      return
    }
    if (step !== this.step) this.place(step)
    this.audio.volume = this.clock - step * 5 < 4 ? 1 : 0
  }

  private place(step: number) {
    this.step = step
    const effects = step < PLACES.length
    const [name, bearing, cm] = PLACES[step % PLACES.length]
    this.audio.spatialAudio.positionEffect.enabled = effects
    this.audio.spatialAudio.distanceEffect.enabled = effects
    const head = this.camera.getTransform()
    const a = (bearing * Math.PI) / 180
    const way = head.back.uniformScale(Math.cos(a)).add(head.right.uniformScale(Math.sin(a)))
    this.getTransform().setWorldPosition(head.getWorldPosition().add(way.uniformScale(cm)))
    print(`PROBE TONE ${step + 1}/10 ${name}, ${cm} cm, effects ${effects ? "on" : "off"}`)
  }
}
```

</details>

<details>
<summary><code>levels.py</code>: Q4, measures the recording</summary>

```python
"""Sound levels for Q4. Needs only Python 3.

  python levels.py make             writes probe-tone.wav and stereo-check.wav
  python levels.py check REC.wav    does the recorder keep left and right apart?
  python levels.py measure REC.wav  level of every ProbeTone step, in dB
"""
import array
import math
import sys
import wave

RATE = 48000
PLACES = ["front", "right", "behind", "left", "front far"]


def write(path, channels, seconds, sample):
    data = array.array("h")
    for n in range(int(RATE * seconds)):
        data.extend(int(32767 * v) for v in sample(n / RATE))
    with wave.open(path, "wb") as f:
        f.setnchannels(channels)
        f.setsampwidth(2)
        f.setframerate(RATE)
        f.writeframes(data.tobytes())
    print("wrote", path)


def tone(t):
    return sum(0.2 * math.sin(2 * math.pi * hz * t) for hz in (500, 1000, 2000, 4000))


def read(path):
    with wave.open(path, "rb") as f:
        if f.getnchannels() != 2 or f.getsampwidth() != 2:
            sys.exit("Need a 16-bit stereo WAV. Convert it with the ffmpeg line in the runbook.")
        data = array.array("h", f.readframes(f.getnframes()))
        return data[0::2], data[1::2], f.getframerate()


def rms(samples):
    return math.sqrt(sum(s * s for s in samples) / len(samples)) / 32768 if len(samples) else 0.0


def db(level):
    return 20 * math.log10(max(level, 1e-6))


def blocks(left, right, size):
    return [(rms(left[i:i + size]), rms(right[i:i + size])) for i in range(0, len(left) - size, size)]


def check(path):
    left, right, rate = read(path)
    levels = blocks(left, right, rate // 10)
    loud = max(max(pair) for pair in levels)
    gaps = [db(l) - db(r) for l, r in levels if max(l, r) > loud / 10]
    print(f"most to the left: {max(gaps):.0f} dB   most to the right: {-min(gaps):.0f} dB")
    if max(gaps) > 20 and -min(gaps) > 20:
        print("OK: the recorder keeps left and right apart.")
    else:
        print("NOT OK: left and right are being mixed. Fix the recorder before measuring.")


def measure(path):
    left, right, rate = read(path)
    size = rate // 20
    levels = [math.hypot(l, r) for l, r in blocks(left, right, size)]
    start = next((i for i, v in enumerate(levels) if v > max(levels) / 100), 0) * size
    trusted = True
    same = []
    for group, effects in enumerate(("on", "off")):
        print(f"\neffects {effects:<9} left dB  right dB  right-left  total vs front")
        for i, name in enumerate(PLACES):
            at = start + (group * len(PLACES) + i) * 5 * rate
            a, b = at + rate // 2, at + rate * 7 // 2
            l, r = rms(left[a:b]), rms(right[a:b])
            quiet = math.hypot(rms(left[at + rate * 17 // 4:at + rate * 19 // 4]), rms(right[at + rate * 17 // 4:at + rate * 19 // 4]))
            total = math.hypot(l, r)
            trusted = trusted and b <= len(left) and total > 10 * quiet
            front = total if i == 0 else front
            if effects == "on" and name in ("right", "left"):
                same.append(abs(db(l) - db(r)) < 1)
            print(f"{name:<16} {db(l):8.1f}  {db(r):8.1f}  {db(r) - db(l):10.1f}  {db(total) - db(front):14.1f}")
    if all(same):
        print("\nRight and left came out the same. Run 'check' on this recorder before you believe it.")
    if not trusted:
        print("\nDON'T USE THESE: the tone and silence are not where they should be. Record again.")


if __name__ == "__main__":
    command = sys.argv[1:2]
    if command == ["make"]:
        write("probe-tone.wav", 1, 10, lambda t: (tone(t),))
        write("stereo-check.wav", 2, 5, lambda t: (tone(t) if t < 2 else 0, tone(t) if t >= 3 else 0))
    elif command == ["check"] and len(sys.argv) == 3:
        check(sys.argv[2])
    elif command == ["measure"] and len(sys.argv) == 3:
        measure(sys.argv[2])
    else:
        sys.exit(__doc__)
```

</details>

<details>
<summary><code>ProbeFps.ts</code>: Q7, frame rate</summary>

```ts
// THROWAWAY PROBE for Q7. Not product code. Shows the frame rate on a Text object every 10 seconds.
@component
export class ProbeFps extends BaseScriptComponent {
  @input readout: Text

  private frames = 0
  private seconds = 0
  private worst = 0

  onAwake() {
    this.createEvent("UpdateEvent").bind(() => {
      const dt = getDeltaTime()
      this.frames++
      this.seconds += dt
      this.worst = Math.max(this.worst, dt)
      if (this.seconds < 10) return
      const line = `${(this.frames / this.seconds).toFixed(0)} fps, worst frame ${(this.worst * 1000).toFixed(0)} ms`
      this.readout.text = line
      print("PROBE FPS " + line)
      this.frames = 0
      this.seconds = 0
      this.worst = 0
    })
  }
}
```

</details>
