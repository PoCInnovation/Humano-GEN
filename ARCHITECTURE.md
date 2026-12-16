# Humano-GEN architecture

**Goal:** one sentence in, a realistic animated human out (video, Blender file, GLB), driven by Claude with a regular Claude subscription.

**Principle:** Claude decides, the code builds. Claude never models a body and never writes a new Blender script for a new character. It fills in a short character spec, and a tested Python kit does the rest.

> **Status:** this is the design. None of the code described here exists yet. See [Not verified yet](#10-not-verified-yet) for the open assumptions.

## 1. Pipeline

```
"60-year-old woman, slim, grey hair, tired walk"
        |
        v
[1] Claude reads the library index and writes spec.json
        |
        v
[2] Python kit + Blender: body > rig > outfit > skin > hair > motion
        |
        v
[3] Automatic checks, no AI ---- failure ----> back to [1] with a short report
        |
        v
[4] One contact sheet: a single image with several views
        |
        v
[5] Claude looks at it and corrects the spec (3 attempts at most)
        |
        v
[6] Final render and export
```

Claude only takes part in steps 1 and 5. The other steps use no tokens.

## 2. The character spec

The spec is the only file Claude writes for a character.

```json
{
  "name": "martha",
  "body": { "sex": "female", "age": 60, "height_cm": 163, "weight": 0.3, "muscle": 0.3 },
  "face": { "preset": "oval_03", "adjust": { "nose_width": -0.2, "hollow_cheeks": 0.4 } },
  "skin": { "preset": "fair_aged_01", "redness": 0.3 },
  "eyes": "brown_01",
  "hair": { "preset": "bun_02", "color": "grey" },
  "outfit": ["long_dress_01", "flat_shoes_02"],
  "motion": { "preset": "tired_walk_01", "duration_s": 6 },
  "life": { "breathing": 0.5, "blinking": true, "gaze": "forward" },
  "render": { "preset": "soft_studio", "framing": "medium_shot" }
}
```

- A missing value falls back to a default.
- An unknown name fails immediately, with the closest matches, before Blender starts.
- Correcting a character means changing one line, not regenerating everything.

## 3. Repository layout

```
Humano-GEN/
  CLAUDE.md               short rules for the AI (section 6)
  humanogen/
    cli.py                commands: build, check, preview, render, index
    spec.py               reads and validates the spec
    blender/              code that runs inside Blender
      body.py             MPFB: body shape and face
      rig.py              skeleton and weights
      outfit.py           clothes and shoes
      skin.py             skin and eyes
      hair.py
      motion.py           motion capture transfer, foot contact, loops
      life.py             breathing, blinking, gaze
      scene.py            lights, cameras, render
    checks/               one file per check
  library/
    INDEX.md              one line per item, generated automatically
    faces/ skins/ hair/ outfits/ motions/ renders/
  characters/
    martha/               spec.json, sheet.png, report.json, martha.blend, .glb, .mp4
  benchmarks/             tokens, duration and attempts for each creation
```

Each module in `blender/` receives the spec and the scene, and does not depend on the others. If MPFB falls short, we replace `body.py` and adapt the rig and outfits, without touching the rest of the pipeline.

## 4. Technical choices

| Need | Choice | Why |
|---|---|---|
| Body and face | [MPFB 2](https://extensions.blender.org/add-ons/mpfb/) | Free, driven by parameters, rigs included |
| Building the library | [`mpfb-mcp`](https://github.com/makehumancommunity/mpfb-mcp) | Official connector: Claude explores MPFB without writing code |
| Producing a character | Our own `build` command | One call instead of dozens of tool calls |
| Rig | MPFB rig or Rigify | Rigify ships with Blender |
| Motion | BVH or FBX motion capture | Real actors' movement, importers ship with Blender |
| Previews | Workbench | About 0.03 s per view once warm (RTX 3080) |
| Final render | Cycles | Blender's realistic renderer |

**Blender restarts for every build.** On a Windows 11 machine with an RTX 3080 and Blender 5.1.2, building a very simple body and rendering 6 views took 2.8 s in total (16.7 s on the first launch). A permanent server would add complexity for little gain. Reconsider this if MPFB makes builds much slower.

**Two separate modes:**
- **Workshop**, rare and expensive in tokens: create and validate a library item.
- **Production**, frequent and cheap: assemble validated items from a spec.

## 5. Automatic checks

Each check passes or fails, and reports a measurement. The thresholds are starting points to tune.

| Check | Starting threshold |
|---|---|
| Detached parts or unexpected holes | 0 |
| Body vertices not bound to the rig | 0 |
| Missing textures | 0 |
| Body showing through clothes | under 0.5% of visible vertices |
| Feet below the floor | under 1 cm |
| Planted foot sliding | under 1 cm per step |
| Joints beyond human limits | 0 |
| Volume loss at elbows, shoulders, knees | under 15% |
| Animation loop seam | start-to-end gap under 1° per joint |

Claude only sees the contact sheet once every check passes. The sheet combines front, side, back, a face close-up and 4 moments of the motion in one image.

## 6. Token-saving rules (basis for `CLAUDE.md`)

1. Read `INDEX.md`, never the code of library items.
2. In production mode, write a spec, never a Blender script.
3. Never print raw Blender output: only the report, 10 lines at most.
4. One image per attempt, 3 attempts at most, then ask the user.
5. Correct the spec with small edits.
6. If an item is missing, use the closest one and say so. Do not create it during production.
7. Record the measurements for every creation.

## 7. Roadmap

Move to the next step only when the "done when" condition is met.

**Step 0: measure the baseline.** Ask Claude for 3 characters without any kit. Record tokens, duration and attempts, and keep the images.
*Done when:* the 3 baseline measurements are saved.

**Step 1: a still human.** Install MPFB and its asset pack. Write `spec.py`, `body.py`, `rig.py`, `outfit.py` and the contact sheet.
*Done when:* 3 specs produce 3 clearly different humans without new code.
*Decision:* if the faces are not good enough, change the body base now.

**Step 2: it walks.** Transfer one walk capture cleanly. Add the foot and joint checks.
*Done when:* the 3 humans walk in a loop and every check passes.

**Step 3: it looks real.** Skin, eyes, hair, lighting, breathing, blinking, Cycles render.
*Done when:* the team approves a medium-shot video. This is the longest and least certain step.

**Step 4: one sentence is enough.** Add a `/human` command to Claude Code that runs the whole pipeline.
*Done when:* 10 sentences give at least 8 usable characters without help, with 5 times fewer tokens than in step 0 (target to adjust).

**Step 5: grow the library.** More faces, outfits and motions. Try [Kimodo](https://github.com/nv-tlabs/kimodo) (NVIDIA), which generates motion from text.

**Step 6: other factories.** Keep the pipeline, checks and measurements, and swap the building modules: animals first, then furniture and objects.

## 8. Risks

| Risk | Response |
|---|---|
| Faces or hair not realistic enough | Judge it in step 1, replace `body.py` if needed |
| Clothes clipping through the body in motion | Hide covered skin, keep few outfits at first |
| Wrong operation order in MPFB, which gives no error | Always rig before clothes, with the order fixed in code |
| `mpfb-mcp` is still in early beta | Use it in the workshop only, never in production |
| Inaccurate motion transfer | Get one walk right before adding others |

## 9. Licences and Claude usage

- **This repository** is under Apache 2.0. MPFB and `mpfb-mcp` are under GPL 3.0: call them, but do not copy their source code here. Review what this implies before the first release.
- **Library items:** record the source and licence of each one. MPFB's core assets are announced as CC0, but extra packs and motions vary.
- **Motions:** avoid the Bandai Namco dataset, reported as non-commercial. The CMU dataset is reported as free for commercial use; confirm this on its official site.
- **Claude:** each user runs Claude Code with their own subscription. A hosted service that runs other people's requests on one subscription is [not allowed](https://code.claude.com/docs/en/legal-and-compliance) and needs the API.

## 10. Not verified yet

- MPFB and `mpfb-mcp` have not been installed or tested on Blender 5.1.2.
- The actual quality of MPFB skins, hair and clothes still has to be judged.
- Kimodo announces under 3 GB of GPU memory when its text encoder runs on the CPU. We have not tested it, and its authors developed it on Linux.
